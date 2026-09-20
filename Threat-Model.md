# Threat Model

A summary of `THREAT_MODEL.md`, which is the canonical version. Read that file
before drawing conclusions from anything here.

## The adversary

**Root appears on both sides of this model, in two roles that must not be
conflated.**

### Trusted root — the operator

Loading `anticheat.ko`, running the daemon, and calling its ioctls all require
root/`CAP_SYS_ADMIN`. That's the prerequisite for running the tool at all, and
it is **assumed trusted throughout**. Nothing here defends against the machine's
own administrator; if the operator is the adversary, no client-side or
kernel-side tool can help.

### The attacker — a cheat author with ordinary user access to their own machine

This is the realistic adversary the project actually defends against: the same
starting privilege as any process the player can run.

Most detections don't check the *caller's* privilege at all — the ptrace kprobe,
syscall-table integrity check, and memory scans all run in-kernel regardless of
who's asking. So an attacker who escalates to root **userspace** privilege
(e.g. via `sudo`) *after* the module is loaded and protecting a process does not,
by itself, defeat those checks.

Two explicit exceptions: they can `SIGKILL` the daemon, and they can unload the
module if it isn't `lock`ed.

Loading their own kernel module is *within* the detection surface — module
enumeration exists precisely to catch a cheat's LKM running alongside
`anticheat.ko`. But a cheat module operating at full, undetectable kernel
privilege (a genuine rootkit) crosses into the next case.

### Out of scope: an attacker who already has kernel-privileged code execution

Via a sufficiently sophisticated kernel module, an unrelated kernel exploit, or
any other means. **No purely in-kernel detector can defend against an adversary
operating at its own privilege level or higher.** This is a fundamental limit,
not a gap specific to this project.

## Trust boundaries

| Component | Boundary |
|---|---|
| `anticheat.ko` | ring 0, trusted, **the actual root of trust**. If compromised or never loaded, nothing else holds. |
| The daemon | userspace, runs as root, self-protects its own pid, but is otherwise an ordinary process |
| The protected process | the thing being defended — untrusted from the module's point of view until the checks say otherwise |
| `ac_server.py` | **a separate trust domain regardless of where it's deployed.** It receives reports from daemons it does not control and treats every one as an unverified claim, never ground truth. |

"Separate trust domain" describes the *authorization* boundary, not a
requirement to run on different hardware. Localhost, LAN, and a genuinely
separate host are all equally supported deployments.

## Explicitly out of scope

Known, accepted gaps — not oversights. Each is documented where the relevant
code lives.

- **A kernel-privileged attacker.** As above.
- **A PID-reuse race in the ptrace/`process_vm` kprobes.** Both kprobes resolve
  the pid to a `task_struct`, decide protected-or-not, and release that
  reference *before* the real syscall body does its own separate lookup of the
  same pid. If the target exits and that exact pid is reused by a
  newly-registered protected process inside that window, the kprobe's verdict
  was correct when made but stale by the time the real lookup runs. The window
  is a syscall's worth of ordinary preemptible kernel C, not a scheduler-atomic
  instant — so not purely theoretical, but it requires winning a race far
  outside attacker control. Fixing it properly means binding the decision to the
  exact `task_struct` the syscall body resolves: a real architectural change,
  not attempted here.
- **DXVK/VKD3D-internal hooks and Vulkan loader dispatch-table hooks.**
  Render-hook detection verifies the *exported symbol's own bytes*; a hook inside
  a translation layer's code, or in the loader's internal dispatch table, is
  invisible to it.
- **`LD_PRELOAD` interposition and malicious Vulkan layers that never touch
  target bytes.** The `--check-preload`/`--check-vklayers`/
  `--check-implicit-layers` checks are heuristic signals for a human to
  correlate, not verdicts. A layer named to blend into the allowlist, or a
  preload library doing nothing detectably wrong, isn't flagged by name alone.
- **Within-core-kernel-text redirects.** The range check flags entries pointing
  outside `[_stext, _etext)` or into a module; a redirect from one core-kernel
  handler to another stays inside kernel text. The boot-time handler-address
  baseline (`AC_EV_SYSCALL_REDIRECT`) raises the bar — an in-text redirect
  installed *after* module load is caught on the next check — but does not close
  the gap against the out-of-scope adversary: an attacker with kernel-write
  privilege can patch the in-kernel baseline the same way it patches the table,
  and a redirect already present *before* the load-time snapshot is captured as
  the new "normal" and never flagged.
- **`SIGKILL` of the daemon by a root-privileged attacker.** Self-protection
  only stops ptrace-based attacks. Nothing here hides or hardens the daemon
  process itself.
- **Anonymous-executable *content*.** `AC_EV_ANON_EXEC` flags presence, not
  content — it can't distinguish injected shellcode from a JIT engine's
  freshly-generated code. The baseline-delta design and the `--jit` allowlist
  reduce noise; they don't eliminate the ambiguity.
- **Report authenticity.** The server never auto-bans on a report alone.
- **A hypervisor deliberately configured to hide itself.** `vmcheck`'s CPUID bit
  and DMI strings are both attacker-controllable at the hypervisor-configuration
  level. Fundamental to the technique.

## Operating assumptions

- **x86-64 only.** Kprobe names, the CI matrix, and the kernel-fetch job all
  assume it. Porting is unscoped work, not a bug.
- **`CONFIG_KPROBES`/`CONFIG_KALLSYMS_ALL`** must be enabled. If a probe can't
  register, the module still loads and logs the limitation.
- **`kallsyms_lookup_name`/`module_mutex` are not exported** as of the 6.12
  floor, so syscall-table discovery and the module-list walk are hand
  implemented. The walk is *memory-safe*, not merely best-effort — RCU
  guarantees a `struct module *` handed out mid-walk stays live for the walk's
  duration. What remains racy by design is list membership and field content
  during the window: a torn logical snapshot, never a use-after-free. See
  [Kernel Module](Kernel-Module#2-module-enumeration).
- **Secure Boot enrollment is a manual, one-time, interactive step.** Nothing
  here can or should auto-approve a new trusted key.

## What "production-ready" claims today

Everything above is a *design* boundary. Separately, there are engineering gates
**not yet closed**, and the canonical doc does not paper over them:

- **The kernel module has had no independent security audit.** A memory-safety
  bug there is a ring-0 crash or exploit — materially worse than a userspace bug
  anywhere else here. CI runs `sparse` on every push (currently clean), which is
  real but narrow: it catches type/context/locking-annotation violations, not
  general logic bugs, use-after-free, or races.
- **KASAN/lockdep boot testing is recently added, not a long-proven baseline.**
  It runs nightly and on demand with a real module load and full-pointer fuzzing
  (see [Testing & CI](Testing-and-CI#kasan--lockdep-boot-testing)). Until it has
  run clean a meaningful number of times, treat it as new coverage, not the
  settled bar `sparse`'s clean run represents.

**Until those close, "production-ready" means:** safe to run in the deployment
this project has actually been built and tested against — a machine you control,
with the server on localhost or a trusted, isolated LAN, or behind the
documented TLS reverse proxy for anything else.

That LAN case is narrower than it sounds. `ac_server.service` runs without TLS,
so `Authorization: Bearer` keys go out in plaintext: fine on a network with no
untrusted parties able to observe traffic, **not** fine on a LAN an attacker or
another tenant can sniff or sit on-path of, where the reverse proxy is required,
not optional.

None of this is yet a claim that this is safe to distribute to end users'
machines you don't control, or to expose to the open internet without the
operator's own additional review.

## Unix-domain-socket transport

`AC_REPORT_URL=unix:///path/to/socket` paired with `ac_server.py --unix-socket
PATH` **extends the safely-supported deployment surface**. Daemon and server
co-located on one host is, in practice, the more likely deployment than the LAN
case, and this option removes the plaintext-credential exposure entirely — there
is no network segment for the bearer key to traverse.

This *changes* what the relevant trust boundary is, not just narrows it: for
this transport it's filesystem permissions on the socket path, not network
reachability. Details and the exact caveats: [Report Server](Report-Server#unix-domain-socket).

HTTPS with a pinned certificate — the right answer for a genuinely remote
deployment — remains a documented follow-up, not attempted. The Unix-socket
option does not address it.
