# Troubleshooting

Crashes, panics, and safe recovery. Summary of `TROUBLESHOOTING.md`, which is
canonical. This does **not** cover normal usage — see [CLI Reference](CLI-Reference).

## Recognizing anticheat as the cause

Every kernel-log line this module emits is prefixed `anticheat:` (`pr_fmt` is
`KBUILD_MODNAME ": "`). After a crash, reboot and check:

```sh
journalctl -k -b -1 | grep -i anticheat   # previous boot's kernel log
dmesg | grep -i anticheat                 # only if the crash was this boot
```

A hard panic (not just an oops) means the *current* boot's `dmesg` has nothing
from before the crash — you need `journalctl -b -1` (requires
`Storage=persistent` in journald's config) or a real crash dump.

**Two different claims, keep them separate:**

- **Module implicated** — any frame in `anticheat_module.c` at all, or
  `anticheat` in the "Tainted:" line's loaded-module list right before the
  backtrace.
- **A kprobe path specifically implicated** — one of these function names:

| Symbol | Probe |
|---|---|
| `ac_ptrace_pre` | the `__x64_sys_ptrace`/`__ia32_sys_ptrace` kprobe |
| `ac_exit_pre` | the `do_exit` kprobe |
| `ac_exec_pre` | the `__x64_sys_execve`/`execveat` kprobes |
| `ac_clone_ret` | the `kernel_clone` kretprobe (fork/exec inheritance) |
| `ac_kill_worker` | the deferred `SIGKILL` of a ptrace offender, in the `anticheat` workqueue |

That workqueue is used for **nothing else** — the VMA scan and everything else
run synchronously in ioctl context — so a VMA-scan crash shows up as "module
implicated", never as one of these names.

## Immediate steps

1. **Don't reload it yet.** If it caused a real crash, reloading the same binary
   against the same kernel will very likely reproduce it.
2. **Capture everything before touching anything else**: the full
   `journalctl -k -b -1` output (or crash dump), `uname -r`, which install method
   was used (`make install`, DKMS, `install-deck`), and the exact CLI action in
   flight — check `/var/log/anticheat.log` for the last daemon-side line before
   the crash.
3. **Check `ac_policy`/`ac_verbose`.** Non-default values change which code paths
   ran.

## Keeping it from loading again

**Nothing in this project auto-loads the module on boot, DKMS included.**
`AUTOINSTALL="yes"` in `dkms.conf` only makes DKMS *rebuild and install* the
module for each new kernel; it does not `modprobe` it. There is no
`/etc/modules-load.d/` entry, no systemd unit for the module, and no
`modprobe_on_install` in DKMS's framework config.

So **if you never load it again, it never runs again.** Whatever
`insmod`/`modprobe` invocation loaded it the first time is the only thing that
can load it again.

Blacklist it anyway, as a hard stop against forgetting:

```sh
echo "blacklist anticheat" | sudo tee /etc/modprobe.d/blacklist-anticheat.conf
sudo depmod -a
```

This makes any future `modprobe anticheat` fail loudly. It has **no effect on
`insmod ./anticheat.ko`** run directly, which bypasses modprobe/depmod entirely
— the blacklist is a safety net for the documented loading path, not a guarantee
against every way to load a `.ko`.

To remove the DKMS registration entirely (which also stops
rebuild-on-kernel-upgrade):

```sh
sudo dkms remove -m anticheat -v 1.0.0 --all   # version from dkms.conf
```

## Getting a real crash dump

`dmesg`/`journalctl` only help if the machine survived long enough to flush
logs — a hard panic often doesn't.

If this is reproducible enough to debug properly, set up **kdump** *before*
reproducing it again (Debian/Ubuntu: `kdump-tools`; Fedora/RHEL: `kexec-tools`;
Arch: `linux-crashdump` + `crash`). That captures a real `vmcore`, loadable with
`crash` against the matching `vmlinux` + `Module.symvers`/`anticheat.ko`.

If kdump isn't set up, check **EFI pstore** first — a much lower bar, and often
has at least the panic backtrace:

```sh
ls /sys/fs/pstore/
cat /sys/fs/pstore/dmesg-efi-*
```

## Unloading cleanly

`ac_exit()` deregisters the misc device, unregisters every kprobe, clears the
protected-process table, and destroys the workqueue, in that order. This is
expected to be clean and is exercised by `test.sh`.

If `rmmod anticheat` fails:

- **`EBUSY`** — the daemon is holding `/dev/anticheat` open, or the module is
  explicitly `lock`ed. Run `sudo ./anticheat unlock` first. This is safe even if
  the locking process already crashed or was killed, since `unlock` balances the
  pin count directly rather than requiring the original process to release it.
  That's the documented panic-button recovery path.
- **Hangs, not `EBUSY`** — a kprobe unregister or the workqueue drain is stuck.
  **Not a known or expected failure mode.** Capture a stack trace of the `rmmod`
  process itself (`cat /proc/<pid>/stack`) in addition to `dmesg` before filing.

## kprobes and kernel live-patching

kprobe addresses are resolved **once**, against the currently running kernel's
symbols, at `insmod` time. There's no live re-resolution, and none is needed
normally — a kernel update takes effect on the next boot, by which point the
module is freshly loaded against the new kernel's symbols anyway.

**The one genuinely untested combination** is a live-patching mechanism
(`kpatch`, `livepatch`, `ksplice`) that redirects one of the exact functions this
module already hooks — `do_exit`, `kernel_clone`,
`__x64_sys_ptrace`/`__ia32_sys_ptrace`,
`__x64_sys_execve`/`__x64_sys_execveat` — out from under an already-loaded
kprobe. Nothing here has been verified against that either way.

If you use live-patching: reload `anticheat.ko` after applying a livepatch that
touches any of those functions, and if you hit a crash correlated with a
livepatch load, **say so explicitly when filing** — it narrows the search
enormously.

## Filing a bug report

Include at minimum:

- `uname -r` and distro
- Install method (`make install` / DKMS / `install-deck`)
- `ac_policy`/`ac_verbose` values if non-default
- The **full** `journalctl -k -b -1` (or crash-dump backtrace), not just the last
  few lines
- The last `anticheat`/daemon action in flight, from `/var/log/anticheat.log`
- Whether any kernel live-patching mechanism is in use

> **If it's a security vulnerability, do not open a public issue.** See the
> [Security Policy](Security-Policy).
