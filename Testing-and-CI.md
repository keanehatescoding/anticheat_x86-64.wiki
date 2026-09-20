# Testing & CI

Pick the tier that matches your change. Most changes need neither root nor a VM.

| Tier | Command | Root | Module | Proves |
|---|---|---|---|---|
| Mock suite | `make test-mock` | ❌ | ❌ | every CLI command end to end |
| Server | `./server/test_server.sh`, `python3 server/test_*_unit.py` | ❌ | ❌ | full ban-pipeline flow, rate limiter, retention, framing |
| Unit tests | `make baseline-test`, `pagination-test`, … | ❌ | ❌ | one isolated daemon behavior |
| Live helpers | `make priv-drop-test` etc. | ✅ | ✅ | one specific kernel-side behavior |
| Full E2E | `sudo ./test.sh` | ✅ | ✅ | the whole system |
| ioctl fuzz | `./test/ioctl_fuzz` | ✅ for the real run | ✅ | kernel survives malformed ioctl input |
| KASAN/lockdep | `./scripts/kasan_boot_test.sh` | — | builds its own VM | no KASAN reports, lockdep splats, oopses |

> **Run anything that loads the real module in a VM, not your main machine.** A
> bug in a loaded kernel module can panic or corrupt the host, not just crash a
> process.

## The userspace mock

`test/mock_anticheat.c` intercepts `open`/`ioctl`/`geteuid` via `LD_PRELOAD` and
implements the same ioctl ABI, so the entire CLI runs with no kernel module and
no root:

```sh
make test-mock
LD_PRELOAD=test/libmock_anticheat.so ./anticheat status
```

Covers status, protect/list/unprotect, VMA scan, SHA-256 baselines, syscall
integrity (clean **and** compromised), hidden-module detection, events,
lock/unlock, and the monitoring daemon including graceful SIGTERM shutdown.

State persists across CLI invocations in `$AC_MOCK_STATE`. `AC_MOCK_HOOKED=1`
simulates a hooked syscall table, `AC_MOCK_ATTACK=1` a ptrace attack, and the
mock always injects one `hidden_rootkit` module to exercise the hidden-module
path.

**The mock is a development tool only — it never loads code into the kernel.**

## Live test

```sh
sudo ./test.sh
```

Loads the module, protects a victim `sleep`, verifies fork inheritance, attempts
a `strace -p` attach (must be denied), runs scans and baselines, verifies
lock/unlock semantics, and exercises the render-hook check against all three
graphics APIs (one-shot *and* periodic paths), the mount-namespace resolution
through a real `unshare --mount`, the `LD_PRELOAD`/Vulkan-layer checks in both
negative and positive cases, the implicit-layer baseline-then-growth behavior
against a real user's real `$HOME` (via `$SUDO_USER`), and a real `ac_server.py`
instance receiving a report over real HTTP.

If a run ends in a crash or hang rather than a clean result, go to
[Troubleshooting](Troubleshooting) **before** loading it again.

## Purpose-built live helpers

Each proves one specific thing. All need root and the real module loaded; all
are run by `test.sh`. The comment above each target in the `Makefile` says what
it proves.

| Target | Proves |
|---|---|
| `priv-drop-test` | `ac_ioctl()` rechecks `CAP_SYS_ADMIN` — opens as root, drops privileges with the fd open, next ioctl gets `-EPERM` |
| `render-hook-test` | self-hooks a library/symbol pair in a throwaway process (default `vkQueuePresentKHR`/`libvulkan.so.1`; any other pair via `argv[1]`/`argv[2]`) and confirms the scan flags it |
| `mount-ns-test` | render-hook detection resolves the *target's* mount-namespace view of a path, not the host's |
| `anon-exec-test` | on `SIGUSR1`, maps one new anonymous executable page — exercises the `--jit` severity-downgrade path against a real, controllable growth event |
| `thread-exit-migration-test` | leader thread exits via `pthread_exit()` while a worker lives on; the registry entry migrates instead of dropping protection |
| `thread-spawn-after-protect-test` | a `pthread_create()` by an already-protected thread doesn't get its own registry slot (`CLONE_THREAD` dedup) |
| `process-vm-test` | `process_vm_readv`/`writev` against a protected victim are rewritten to `-ESRCH` and emit `AC_EV_PROCESS_VM`; with the kill policy on, the attacker is `SIGKILL`ed. Runs natively and via `int $0x80` compat numbers |
| `baseline-test` | a second `(inode, offset)` segment saved to the same path's baseline file doesn't clobber the first |
| `daemon-robustness-test` | daemon child-reaping and EINTR paths, with `libwaitpid_eintr_fault.so` injecting the fault |
| `ac-report-status-test`, `ac-report-url-test`, `pagination-test` | report status handling, `AC_REPORT_URL` parsing, event pagination |

## ioctl fuzzing

```sh
make ioctl-fuzz
./test/ioctl_fuzz [iterations-per-command] [seed]   # seed is always printed, for reproducing a run
```

Hammers every `AC_IOCTL_*` with malformed sizes, boundary values, and
null/unmapped/wild pointers — the actual surface any local process holding an
open fd can reach.

**Two very different runs, proving different things:**

### Against the mock — proves the harness, needs no root

```sh
LD_PRELOAD=test/libmock_anticheat.so AC_MOCK_ROOT=1 \
    IOCTL_FUZZ_SAFE_POINTERS_ONLY=1 ./test/ioctl_fuzz
```

`AC_MOCK_ROOT=1` is required or the mock's own capability check rejects every
call before fuzzing starts. `IOCTL_FUZZ_SAFE_POINTERS_ONLY=1` is required too:
the mock is plain userspace with none of the kernel's `copy_from_user()`/
`access_ok()` protecting it, so a wild pointer crashes *the mock*, not the module
under test.

CI runs exactly this on every push — **a dry run, not a kernel-robustness
check**.

### Against a real loaded module, as root — the run that matters

```sh
sudo insmod ./anticheat.ko
sudo ./test/ioctl_fuzz
```

**The harness's exit code is not the pass condition.** A crashed kernel doesn't
necessarily crash the calling process cleanly enough to be caught here. Watch
`dmesg` during and after the run for any oops, `WARNING`, or lockdep splat; a
clean exit *with no kernel-log findings* is the actual pass.

## KASAN + lockdep boot testing

```sh
./scripts/kasan_boot_test.sh
```

Builds a linux-6.12 kernel with `CONFIG_KASAN`/`CONFIG_LOCKDEP`/
`CONFIG_PROVE_LOCKING`, boots it in a VM via
[virtme-ng](https://github.com/arighi/virtme-ng), `insmod`s the real
`anticheat.ko`, runs the daemon CLI through a smoke sequence, then runs the real
ioctl fuzz harness (full pointer corruption, no safe-pointers-only) against the
real `/dev/anticheat`.

It captures the VM's console output — which includes the kernel's own
printk/dmesg stream — and fails if the in-VM script never reaches its completion
marker (something crashed or hung partway) **or** if the captured log shows a
KASAN report, lockdep splat, or any oops/warning/GPF. Same "watch the kernel
log, not the exit code" pass condition as the manual run, just automated and
instrumented.

Needs a Linux host (ideally with `/dev/kvm` — it falls back to much slower
QEMU/TCG software emulation without it), `virtme-ng` (`pipx install virtme-ng`,
or a venv — recent distros mark the system Python externally-managed),
`qemu-system-x86`, and the kernel build deps `bc flex bison libelf-dev
libssl-dev dwarves`.

**Nightly and on-demand, not per push**, deliberately: building a full
instrumented kernel and booting it takes minutes, and GitHub-hosted runners
don't officially or reliably offer `/dev/kvm` — a per-push gate on that would be
slow and flaky rather than a real quality bar.

## Continuous integration

### `ci.yml` — every push and PR

1. **Userspace.** `make ci` rebuilds the daemon and mock with
   `-Wall -Wextra -Werror` (zero warnings required) and runs the full mock
   suite. Separate steps then run the `ioctl_fuzz` dry run against the mock and
   `shellcheck` over the shell scripts.
2. **Kernel module.** Fetches a pinned linux-6.12 LTS tree, prepares it
   (`defconfig` + `scripts` + `modules_prepare`), and builds `anticheat.ko`.
   A prepared tree has no `Module.symvers`, so CI synthesizes one from the
   object's undefined symbols (`KBUILD_EXTRA_SYMBOLS`) to let modpost link —
   this is a **compile smoke test**; real load-time symbol resolution is only
   validated on a live kernel. The `.ko` is uploaded as a build artifact.
   The same job runs `sparse` (`make C=2`) over `anticheat_module.c` and fails
   on any finding. The first-ever run came back completely clean, so this holds
   a real, verified baseline rather than a hoped-for one.

Also checked per push: `scripts/check-aur-checksum.sh`, which tolerates the
`SKIP` checksum placeholder in the AUR `PKGBUILD` only while `v<pkgver>` is
untagged — so forgetting that release step turns `master` red rather than
shipping an unverified tarball quietly.

Run the same userspace checks locally with `make ci`.

### Nightly

| Workflow | Runs |
|---|---|
| `kasan-boot.yml` | `scripts/kasan_boot_test.sh` (also `workflow_dispatch`) |
| `stress.yml` | `server/stress_test.sh` |

A green per-push CI run does **not** cover module load-time behavior or
sustained load. For a security-relevant change, expect to wait for or manually
trigger one of the nightly jobs.

### `release.yml`

Triggered by a tag push. See [Releasing](Releasing).
