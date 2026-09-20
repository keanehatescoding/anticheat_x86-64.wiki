# Configuration

Everything tunable, in one place: kernel module parameters, daemon environment
variables, and server flags.

## Kernel module parameters

Set at `insmod`/`modprobe` time. Both are mode `0600` and **read-only at
runtime** — writing to `/sys/module/anticheat/parameters/` does not change
behavior mid-session.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `ac_policy` | bitmask | bit 0 on | bit 0 = `SIGKILL` ptrace/`process_vm` offenders |
| `ac_verbose` | bool | off | print extra diagnostics to the kernel log |

```sh
sudo insmod anticheat.ko ac_policy=0     # log-and-deny only, don't kill
```

Note the values you used if you ever file a crash report — they change which
code paths ran.

## Daemon environment variables

All `AC_*` overrides go through `secure_getenv()`, so a future setuid/file-caps
install would not trust environment inherited across a credential transition.
Variables passed through `sudo`/`sudo -E` *are* honored, deliberately: anyone
who can invoke the daemon through sudo is already the trusted operator.

### Reporting (opt-in — unset means no network activity at all)

| Variable | Meaning |
|---|---|
| `AC_REPORT_URL` | `host:port` for plain HTTP, or `unix:///path/to/socket` for an `AF_UNIX` transport |
| `AC_REPORT_KEY` | bearer token sent as `Authorization: Bearer` on `POST /report` |

Connect, send, and receive are each bounded to 3 s, so a hung or unreachable
server can't stall detection. DNS resolution via `getaddrinfo()` is *not*
timeout-bounded — use a literal IP if that matters for your deployment. See
[Report Server](Report-Server).

### Storage

| Variable | Default | Meaning |
|---|---|---|
| `AC_BASELINE_DIR` | `/var/lib/anticheat/baselines` | where memory-integrity baselines are stored |

### Periodic check intervals (seconds)

Each is parsed strictly — a malformed, zero, negative, or overflowing value
falls back to the default rather than silently misbehaving. These exist mainly
so `test.sh` can exercise a live kernel without real minute-long waits.

| Variable | Default | Check |
|---|---|---|
| `AC_SCAN_CHECK_INTERVAL` | 30 | VMA re-scan (RWX + anon-exec growth) |
| `AC_BASELINE_CHECK_INTERVAL` | 60 | re-hash protected executables vs saved baselines |
| `AC_RENDER_HOOK_CHECK_INTERVAL` | 30 | render-API present-call hook check |
| `AC_LD_PRELOAD_CHECK_INTERVAL` | 10 | `LD_PRELOAD` check (warns at most once per pid) |
| `AC_VK_LAYER_CHECK_INTERVAL` | 10 | Vulkan-layer env var check (warns at most once per pid) |
| `AC_IMPLICIT_LAYER_CHECK_INTERVAL` | 30 | implicit Vulkan-layer manifest check |

Syscall-table integrity (every 5 s) and module-visibility (every 10 s) are
**not** overridable. Full schedule: [Monitoring Daemon](Monitoring-Daemon#what-the-loop-does).

## Mock-only variables

Used by `test/mock_anticheat.c`, never by the real module. See
[Testing & CI](Testing-and-CI#the-userspace-mock).

| Variable | Meaning |
|---|---|
| `AC_MOCK_STATE` | file the mock persists state in across CLI invocations |
| `AC_MOCK_ROOT=1` | simulate privilege (needed before `ioctl_fuzz` against the mock) |
| `AC_MOCK_HOOKED=1` | simulate a hooked syscall table |
| `AC_MOCK_ATTACK=1` | simulate a ptrace attack |
| `IOCTL_FUZZ_SAFE_POINTERS_ONLY=1` | fuzz without wild pointers (required against the mock) |

## Server flags

`server/ac_server.py`, full list in [Report Server → flags](Report-Server#flags).
The two required ones:

| Flag | Env var |
|---|---|
| `--report-key` | `AC_SERVER_REPORT_KEY` |
| `--admin-key` | `AC_SERVER_ADMIN_KEY` |

Both are required at startup — the server refuses to run with no auth configured
rather than defaulting to open.

## Files and paths

| Path | What |
|---|---|
| `/dev/anticheat` | the ioctl device |
| `/var/log/anticheat.log` | daemon alert log (also syslog `LOG_AUTH`) |
| `/var/lib/anticheat/baselines/` | memory-integrity baselines |
| `/var/lib/anticheat/mok/` | DKMS Secure Boot signing key (created by `dkms-install.sh`) |
| `/etc/dkms/framework.conf.d/anticheat.conf` | points DKMS's signing at the MOK above |
