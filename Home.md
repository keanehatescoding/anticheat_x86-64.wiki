# kernel-anticheat

A Linux **kernel-mode anticheat for x86-64**: a loadable kernel module (LKM)
that performs kernel-level integrity checks and enforces process protection,
plus a userspace daemon/CLI that talks to it over a small ioctl interface
(`/dev/anticheat`), plus an optional report-ingestion/ban-lookup server.

> **Purpose:** defensive security instrumentation. It detects tampering with
> the running kernel (syscall hooks, hidden modules) and with protected
> processes (RWX code caves, debugger attaches, runtime code patching).
> It is **not** designed to bypass any protection.

## Architecture

```
┌────────────────────────────┐        ┌──────────────────────────────┐
│  userspace                 │ ioctl  │  kernel                      │
│  anticheat daemon/CLI      │◄──────►│  anticheat.ko (LKM)          │
│  · status / protect / scan │        │  · syscall table discovery   │
│  · baselines (SHA-256)     │        │  · syscall integrity checks  │
│  · monitor loop (start)    │        │  · module enumeration        │
└──────────────┬─────────────┘        │  · protected process registry│
               │ HTTP (opt-in,        │  · ptrace denial (kprobe)    │
               │  AC_REPORT_URL)      │  · fork/exec/exit tracing    │
               ▼                      │  · VMA scan (RWX + anon-exec)│
┌────────────────────────────┐        │  · event ring buffer         │
│  server/ac_server.py       │        └──────────────────────────────┘
│  (optional, separate host) │
│  · report ingestion        │
│  · ban list (SQLite)       │
└────────────────────────────┘
```

Three components, three trust levels:

| Component | Runs as | Trust |
|---|---|---|
| `anticheat.ko` | ring 0 | the root of trust — if it's compromised, nothing else holds |
| `anticheat` daemon/CLI | root userspace | trusted operator tool; self-protects its own pid |
| `ac_server.py` | unprivileged service user | separate trust domain; treats every report as an unverified claim |

## Start here

- **New to the project?** → [Getting Started](Getting-Started)
- **Installing on a real machine?** → [Installation](Installation) (DKMS, Secure Boot, AUR/deb/rpm, SteamOS)
- **Looking up a command or flag?** → [CLI Reference](CLI-Reference) · [Configuration](Configuration)
- **Want to know what it actually detects?** → [Detections](Detections) · [Kernel Module](Kernel-Module)
- **Running it continuously?** → [Monitoring Daemon](Monitoring-Daemon)
- **Setting up the ban pipeline?** → [Report Server](Report-Server)
- **Writing code against it?** → [ioctl ABI](ioctl-ABI) · [Contributing](Contributing)
- **Something crashed?** → [Troubleshooting](Troubleshooting)

## Scope and status

- **x86-64 only.** The module hooks `__x64_sys_*`/`__ia32_sys_*` kprobe symbols
  by name; nothing here has been ported or tested on any other architecture.
  This is a stated scope boundary, not an unfiled bug.
- **Kernel 6.12 or newer.** The module uses `sized_strscpy`, the `_noprof`
  allocators, `for_class_mod_mem_type`, and maple-tree VMA iteration.
- **Heuristic, not provably secure.** An adversary who already has kernel-level
  code execution can defeat any in-band detector, this one included. Read the
  [Threat Model](Threat-Model) before drawing conclusions about what a clean
  scan proves.
- **Pre-1.0, no independent security audit** of the kernel module. See
  [Threat Model → what "production-ready" claims](Threat-Model#what-production-ready-claims-today).

## About this wiki

These pages are a navigable index and quick reference. The canonical, detailed
reasoning lives in the repo's own docs — `README.md`, `THREAT_MODEL.md`,
`TROUBLESHOOTING.md`, `CONTRIBUTING.md`, `SECURITY.md`, `RELEASING.md` — and
each page here links to the file it summarizes. When the two disagree, the
in-repo file wins.
