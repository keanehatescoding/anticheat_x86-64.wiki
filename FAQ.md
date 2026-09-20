# FAQ

### Does this work on ARM64 / anything but x86-64?

No. The module hooks `__x64_sys_*`/`__ia32_sys_*` kprobe symbols by name, CI
only builds and tests against `ARCH=x86_64`, and nothing here has been ported or
tested elsewhere. This is a stated scope boundary, not an unfiled bug — porting
is unscoped work.

### What kernel version do I need?

**6.12 or newer**, plus `CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL`. The module
uses `sized_strscpy`, the `_noprof` allocators, `for_class_mod_mem_type`, and
maple-tree VMA iteration. `dkms.conf` enforces the floor so DKMS skips an older
kernel cleanly instead of failing with a raw compiler error.

### Can I try it without root or loading a kernel module?

Yes — `make test-mock`. `test/mock_anticheat.c` is an `LD_PRELOAD` stand-in
implementing the same ioctl ABI, so every CLI command runs end to end with
nothing loaded into the kernel. It's a development tool only.

### Will it survive a kernel upgrade?

Only via DKMS or a distro package. `make install` puts a static build in place
that does **not** survive the next kernel upgrade and won't load under Secure
Boot without a signature. See [Installation](Installation).

### Does it load itself at boot?

**No.** Nothing in this project autoloads the module — DKMS included.
`AUTOINSTALL="yes"` only rebuilds and installs it for each new kernel; loading
is a manual `modprobe` on every install and every subsequent kernel upgrade.

### `rmmod` says `EBUSY`. Now what?

The daemon is holding `/dev/anticheat` open, or the module is explicitly
`lock`ed. Run `sudo ./anticheat unlock` first. That works even if the process
that took the lock already crashed — `unlock` balances the global pin count
directly. See [Troubleshooting](Troubleshooting#unloading-cleanly).

### Why did `--check-preload` flag my game? Is it cheating?

Almost certainly not. MangoHud, gamemode, gamescope and plenty of other
legitimate tools use `LD_PRELOAD` and Vulkan layers routinely — MangoHud's
overlay *is* a Vulkan layer. Those checks are **heuristics, not verdicts**: they
log at `LOG_WARNING` and deliberately never feed the ban pipeline. See
[Detections](Detections#ld_preload-and-vulkan-layer-environment-variables).

### My JIT-heavy process keeps triggering anon-exec alerts.

Expected — the check flags *presence* of new anonymous executable mappings, not
their content, and it can't tell injected shellcode from V8/.NET/JVM generating
code. Mark the pid with `protect --pid N --jit`: growth is still logged, at
reduced severity, and isn't auto-reported. It's per-pid rather than by comm or
path on purpose, since either of those could be spoofed for immunity.

### Does a report automatically ban someone?

**No, and that's deliberate.** A report is a client-side daemon's unverified
claim about itself, running on the exact machine a cheat author controls — it
can be wrong, spoofed, or replayed. Reports accumulate for a human to review via
`GET /reports/<id>` before any `POST /ban`. See
[Report Server](Report-Server#reports-never-auto-ban).

### Is the report server safe to expose to the internet?

Not as shipped — there's **no TLS in `ac_server.py`**. Use it on localhost or a
trusted LAN, or put a TLS-terminating reverse proxy in front with
`--trust-proxy` plus a tight `--trusted-proxy-cidr`. If the daemon and server
are on the same host, the `--unix-socket` transport sidesteps the problem
entirely. See [Report Server](Report-Server#no-tls).

### Does the daemon phone home by default?

No. Reporting is opt-in via `AC_REPORT_URL`/`AC_REPORT_KEY`. Unset — the default
— there is **no network activity at all**.

### Can this stop a cheat that has its own kernel module?

It can *detect* an ordinary hidden LKM — module enumeration exists for exactly
that. It cannot defend against an adversary operating at full kernel privilege:
no purely in-kernel detector can. That's a fundamental limit, explicitly out of
scope. See [Threat Model](Threat-Model#the-adversary).

### Can it stop someone from just killing the daemon?

No. Self-protection only blocks ptrace-based attacks, via the same kprobe
everything else uses. A root-privileged attacker can `SIGKILL` the daemon, and
nothing in this design can prevent that without a much larger effort to hide or
harden the daemon process — which brings its own detection-evasion tradeoffs.

### Is it production-ready?

Depends what you mean. The kernel module has had **no independent security
audit**, and KASAN/lockdep boot testing is recent coverage rather than a
long-proven baseline. "Production-ready" here means safe in the deployment it
was built and tested against: a machine you control, server on localhost or a
trusted isolated LAN, or behind a TLS reverse proxy. It is **not** yet a claim
that it's safe to distribute to machines you don't control, or to expose to the
open internet. See
[Threat Model](Threat-Model#what-production-ready-claims-today).

### Is a clean scan proof that nothing is wrong?

No. Every check here is heuristic in the sense that matters: it detects the
*typical* hook points and raises the attacker's cost. It's defense in depth, not
a proof of integrity.

### Where do I report a security bug?

Privately, never as a public issue — see the [Security Policy](Security-Policy).
Detection-evasion techniques and false positives/negatives are normal issues,
not security reports.
