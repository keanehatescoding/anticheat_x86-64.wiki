# Security Policy

Summary of `SECURITY.md`, which is canonical.

## Why this gets special treatment

The kernel module runs in **ring 0**, so a bug here can have far more impact
than a typical userspace bug — up to and including local privilege escalation or
full system compromise. Kernel-module and ioctl-boundary issues are the
highest-priority class of report.

## Supported versions

Pre-1.0, under active development. **Only the latest commit on `master` is
supported** — please confirm an issue reproduces there before reporting.

## Reporting

**Do not open a public issue for a security vulnerability.**

Use GitHub's private vulnerability reporting:
[Report a vulnerability](https://github.com/keanehatescoding/anticheat_x86-64/security/advisories/new)

That opens a private advisory visible only to you and the maintainer until a fix
ships.

### What to include

- A clear description of the issue and its impact
- Affected component: kernel module (`anticheat.ko`), ioctl interface, userspace
  daemon/CLI, render-hook/ELF-parsing logic, or the optional report server
- Steps to reproduce, PoC code, or a crash/panic log
- Kernel version, distro, and architecture
- **Whether the bug is reachable without the module already protecting a
  process**

## Scope

**Treated as a security vulnerability:**

- Memory-safety bugs in the kernel module or its ioctl handlers — overflows,
  use-after-free, races, missing bounds/permission checks — especially anything
  reachable from an unprivileged, unprotected process
- A way for an unprivileged process to issue privileged ioctls without proper
  authorization
- Memory-safety issues in the daemon when parsing untrusted input: a monitored
  process's ELF file, `/proc/<pid>/mem`, ioctl-supplied data
- Vulnerabilities in the report server — injection, auth bypass, ban-list
  tampering
- Crashes or kernel panics triggerable by a process the module hasn't (yet)
  protected

**Not a security report — open a normal issue instead:**

- New detection-evasion techniques against the current heuristics. That's the
  expected, ongoing cat-and-mouse of anticheat software, not a vulnerability in
  the traditional sense — and the [Threat Model](Threat-Model) already states
  which checks are heuristics rather than verdicts.
- False positives / false negatives in detection

## Response

This is a solo/student project, not a company with an SLA. Expect a realistic
turnaround: acknowledgement within a few days, with updates as a fix is worked
on. Coordinated disclosure is appreciated — a reasonable window to ship a fix
before any public write-up.

## Safe harbor

Good-faith research under this policy — testing against your own systems,
avoiding privacy violations, data destruction, or disrupting others, and
reporting privately first — won't be met with legal action.

## Ethics

This is defensive security software. Use it only on systems you own or are
authorised to protect. It contains no code to bypass, disable, or defeat other
protections.
