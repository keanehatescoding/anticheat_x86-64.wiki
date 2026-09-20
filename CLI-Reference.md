# CLI Reference

Every command talks to `/dev/anticheat`, which enforces `CAP_SYS_ADMIN` on
**every ioctl** — not just at `open()`. So all commands except `help` need root
in practice.

```
anticheat <command> [options]

  status                     kernel module status
  protect --pid N [--ns-of REFPID] [--jit] | --comm NAME [--jit]
  unprotect --pid N [--ns-of REFPID]
  list                       list protected processes
  scan --pid N [--ns-of REFPID] [--hash [--save|--check]] [--check-hooks]
           [--check-preload] [--check-vklayers] [--check-implicit-layers]
  syscalls                   verify syscall table integrity
  modules                    kernel module list + hidden module check
  vmcheck                    VM/hypervisor detection (heuristic)
  events [--watch]           dump security events
  lock | unlock              pin / unpin the kernel module
  start [--foreground]       run the monitoring daemon
```

## status

Module status: ioctl ABI version, discovered syscall table address, protected
process count, ring-buffer drops, lock state, hook count from the last syscall
check, and kill-work drops.

## protect / unprotect

```sh
anticheat protect --pid 1234
anticheat protect --comm mygame
anticheat protect --pid 1234 --jit
anticheat protect --pid 7 --ns-of 1234
anticheat unprotect --pid 1234
```

The registry stores `task_struct` references, not bare pid numbers, so it is
namespace-safe and immune to pid reuse. **Protection is inherited by forked
children** (tracked with a kretprobe on `kernel_clone`), and fork/exec
inheritance keys off thread-group membership, so a worker thread of a protected
process that calls `fork()`/`execve()` is covered too.

### `--jit`

Marks a pid as a known JIT-using binary. Anonymous-executable growth on it is
still logged, at `LOG_WARNING` instead of alert severity, and is **not**
auto-reported to the ban pipeline. It's deliberately per-pid, not by comm name
or path: either of those could be spoofed by a cheat process to gain immunity,
whereas `protect` itself already requires `CAP_SYS_ADMIN`. Forked children
inherit the flag along with protection itself.

### `--ns-of REFPID`

Resolves `N` inside the pid namespace that host-pid `REFPID` lives in, given any
other host-resolvable pid known to be in that same namespace.

You usually don't need this. `--pid N` resolves `N` as the daemon sees it
(normally the host/init namespace), which is already correct for the common
sandboxed/containerized game case — `/proc` viewed from an ancestor namespace
already shows host-visible pids for descendant tasks, and `--comm NAME` matches
on that view directly. **Prefer `--comm` when a comm name is available**; reach
for `--ns-of` only when a caller has a raw in-namespace pid number and no usable
comm.

## list

Lists protected pids with their comm and their current `jit_allowed` flag.

## scan

```sh
anticheat scan --pid N                          # VMA scan: RWX + anon-exec
anticheat scan --pid N --hash --save            # record memory-integrity baselines
anticheat scan --pid N --hash --check           # verify runtime memory vs baseline
anticheat scan --pid N --check-hooks            # Vulkan + GLX/OpenGL + EGL present-call hooks
anticheat scan --pid N --check-preload          # LD_PRELOAD (heuristic)
anticheat scan --pid N --check-vklayers         # Vulkan-layer env vars (heuristic)
anticheat scan --pid N --check-implicit-layers  # implicit Vulkan-layer manifests (heuristic)
```

What each of these actually detects, what it deliberately doesn't, and why the
heuristic ones are not verdicts: **[Detections](Detections)**.

Baselines live in `/var/lib/anticheat/baselines/` (override with
`AC_BASELINE_DIR`), one file per path, up to 256 segment records per file. See
[Detections → memory-integrity baselines](Detections#memory-integrity-baselines).

## syscalls

Verifies syscall-table integrity on demand: the range check (every entry inside
`[_stext, _etext)` and outside any module) plus the boot-time handler-address
baseline that catches an in-text redirect. See
[Kernel Module](Kernel-Module#1-syscall-table-discovery--integrity).

## modules

Walks the kernel-internal module list and compares it against `/proc/modules`,
detecting modules hidden from procfs.

## vmcheck

System-wide, one-shot VM/hypervisor detection via the CPUID hypervisor-present
bit and DMI/SMBIOS strings. Heuristic, and defeatable by a hypervisor configured
to hide both — see [Detections → VM/hypervisor detection](Detections#vmhypervisor-detection).

## events [--watch]

Dumps the kernel's security-event ring buffer. `--watch` streams. Event types
are listed in [ioctl ABI → event types](ioctl-ABI#event-types).

## lock / unlock

`lock` pins the module so `rmmod` fails with `EBUSY`; `unlock` releases it. The
pin is **global, not per-fd**, and intentionally survives the locking process
exiting or crashing — that's the point of the panic button. If the locking
daemon dies without unlocking, run `sudo anticheat unlock` from any privileged
shell to balance the count.

While the daemon holds `/dev/anticheat` open, the module is pinned anyway.

## start [--foreground]

Runs the monitoring daemon: event consumption plus every periodic check. It
protects its own pid on startup so it can't simply be ptrace-attached away.
Full behavior, schedule, and logging: **[Monitoring Daemon](Monitoring-Daemon)**.

---

Environment variables and module parameters: **[Configuration](Configuration)**.
