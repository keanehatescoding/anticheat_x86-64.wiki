# Monitoring Daemon

`anticheat start [--foreground]` — the long-running mode. Everything the CLI
does on demand, re-run on a schedule, plus continuous consumption of the
kernel's event ring.

## Startup

1. **Protects its own pid** (`AC_IOCTL_ADD_PROC` in `cmd_start`), so it can't
   simply be ptrace-attached or debugged away.
2. **Runs the VM/hypervisor check once** and logs the result. Not re-polled —
   whether the OS is virtualized can't change mid-session, unlike everything
   below.
3. Opens `/dev/anticheat` and holds it, which pins the module against `rmmod`
   for as long as the daemon lives.

> Self-protection only stops **ptrace-based** attacks, via the same kprobe
> everything else uses. It does not stop `SIGKILL` from a root-privileged
> attacker — nothing in this design can. See
> [Threat Model](Threat-Model#explicitly-out-of-scope).

## What the loop does

Each iteration blocks on `AC_IOCTL_GET_EVENTS` (bounded, interruptible), logs
whatever events came back, then runs any check whose interval has elapsed.

| Check | Interval | Override | Behavior |
|---|---|---|---|
| Syscall-table integrity | 5 s | — | full re-check (range + boot baseline) |
| Module visibility | 10 s | — | kernel walk vs `/proc/modules` |
| VMA scan (RWX + anon-exec) | 30 s | `AC_SCAN_CHECK_INTERVAL` | alerts on anon-exec **growth** after first observation |
| Baseline re-hash | 60 s | `AC_BASELINE_CHECK_INTERVAL` | only against baselines already saved with `--hash --save` |
| Render-hook check | 30 s | `AC_RENDER_HOOK_CHECK_INTERVAL` | all three present-call APIs, every protected pid |
| `LD_PRELOAD` | 10 s | `AC_LD_PRELOAD_CHECK_INTERVAL` | warns **at most once per pid** |
| Vulkan-layer env vars | 10 s | `AC_VK_LAYER_CHECK_INTERVAL` | warns **at most once per pid** |
| Implicit Vulkan layers | 30 s | `AC_IMPLICIT_LAYER_CHECK_INTERVAL` | re-scans every cycle; warns on **growth** only |

Three different quieting strategies, each chosen for what the underlying data
actually does:

- **Silent unless it finds something** (baseline, render-hook, anon-exec): a
  clean result every cycle for every protected pid would be log noise, not
  signal.
- **Once per pid** (`LD_PRELOAD`, Vulkan-layer env vars): `/proc/<pid>/environ`
  is fixed at `exec()` time, so re-warning about the same unchanging values
  forever is pure noise.
- **Baseline-then-growth** (anon-exec, implicit layers): whatever is already
  there when a pid is first observed becomes its baseline, silently; only a
  later increase is the signal.

**It never creates a baseline on its own.** A protected process with no saved
baseline is silently skipped, not auto-trusted. Only an operator running
`--hash --save` on a binary they verified clean creates one.

## Logging

Alerts go to **syslog (`LOG_AUTH`)** and **`/var/log/anticheat.log`**.

Severity is load-bearing, not cosmetic — the ban-pipeline auto-report hook in
`logmsg()` fires only at `LOG_ALERT`/`LOG_CRIT`:

| Severity | Events |
|---|---|
| `LOG_CRIT` | `AC_EV_SYSCALL_HOOK`, `AC_EV_SYSCALL_REDIRECT`, `AC_EV_FORK_DROPPED` |
| `LOG_ALERT` | `AC_EV_PTRACE`, `AC_EV_PROCESS_VM`, baseline tamper, render hook, anon-exec growth |
| `LOG_WARNING` | `LD_PRELOAD`, Vulkan layers, implicit layers, VM presence, anon-exec growth on a `--jit` pid |
| `LOG_INFO` | fork/exec/exit and other informational events |

So a heuristic hit stays visible to an operator reviewing logs without
accumulating as a report against a `client_id`. See
[Detections](Detections) for the full verdict-vs-signal table.

## Reporting to the ban pipeline

Entirely opt-in via two environment variables:

```sh
AC_REPORT_URL=host:port                 # or unix:///path/to/socket
AC_REPORT_KEY=<report-key>
```

Unset — the default — reporting is a **complete no-op with no network activity
at all**. When set, every `LOG_ALERT`/`LOG_CRIT` detection is also POSTed as
`{client_id, event_type, detail, ts}`. `client_id` is `/etc/machine-id`, falling
back to the hostname.

**A hung or unreachable server can't stall detection.** Connect, send, and
receive are each bounded to 3 s. `ac_connect_timeout()` does a non-blocking
connect + `poll()`, because `SO_SNDTIMEO`/`SO_RCVTIMEO` alone don't bound
`connect()` itself on Linux — a host that blackholes SYN packets rather than
refusing them would otherwise hang for the kernel's full TCP retry timeout. A
failed or partially-sent report only logs a local warning; it never blocks or
crashes the loop.

DNS resolution via `getaddrinfo()` is *not* timeout-bounded — configure
`AC_REPORT_URL` as a literal IP if that matters for your deployment.

See [Report Server](Report-Server) for the receiving end.

## Shutdown

`SIGTERM`/`SIGINT` interrupt the blocking event ioctl rather than being deferred
until it returns: the handlers are installed without `SA_RESTART`, the ioctl
returns `-EINTR`/`-ERESTARTSYS`, and the loop breaks straight to its stop check
instead of first burning the rest of the block window on periodic checks. Clean
shutdown is exercised by the mock suite.

---

Configuration reference: **[Configuration](Configuration)**.
Canonical source: `README.md` → "Userspace".
