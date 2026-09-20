# Kernel Module

`src/anticheat_module.c` — the ring-0 component and the project's actual root of
trust. Exposes `/dev/anticheat` (misc device) and enforces `CAP_SYS_ADMIN` on
every ioctl.

## 1. Syscall table discovery + integrity

`kallsyms_lookup_name` hasn't been exported since 5.7, so the table is located
without it:

1. Resolve the `__x64_sys_read` / `__x64_sys_write` handler addresses with
   kprobes.
2. Scan the kernel image for the 8-byte slot equal to the read handler.
3. Cross-validate with the write handler.

Two independent integrity checks then run over it:

| Check | Catches | Event |
|---|---|---|
| **Range check** — every entry inside `[_stext, _etext)` and outside any loaded module | the classic rootkit hook redirecting a syscall into module/vmalloc memory | `AC_EV_SYSCALL_HOOK` |
| **Boot baseline** — every handler address snapshotted and SHA-256-checksummed once at module load, re-compared per slot on each check | an *in-text* redirect (e.g. `sys_read` → `sys_write`) that still passes the range check | `AC_EV_SYSCALL_REDIRECT` |

The baseline closes most of the in-text-redirect gap for a redirect installed
*after* the module loads. It does **not** close it against an attacker with
kernel-write privilege equal to the module's own — such an attacker can patch
`ac_syscall_baseline[]` the same way it patches the table — and a redirect
already present before the load-time snapshot is captured as normal and never
flagged. See [Threat Model](Threat-Model#explicitly-out-of-scope).

**KASLR and IBT.** Kernel addresses are randomized at boot, so the scan uses
live runtime addresses from the kprobe lookups — no hardcoded vmlinux offsets.
On x86-64 with IBT the kprobe reports the ftrace call site (4 bytes past the
`endbr64`) while the table stores the symbol start, so the module detects
`endbr64` (`f3 0f 1e fa`) and normalizes before scanning.

**Text bounds fallback.** `_stext`/`_etext` are section labels and not always
probe-able. If the lookups fail, the bounds are derived from the syscall table
entries themselves, falling back to a ±64 MB window around a known handler —
both cover all legitimate handlers.

## 2. Module enumeration

Walks the kernel-internal module list and hands it to the daemon, which compares
it against `/proc/modules` to detect modules hidden from procfs.

`module_mutex` is not exported, so the walk uses `rcu_read_lock()` +
`list_for_each_entry_rcu()` — the same protection the kernel's own
`is_module_address()`/`is_module_text_address()` use for this list. Module
unload does `list_del_rcu()` then `synchronize_rcu()` *before* freeing the
`struct module`, so a pointer handed out mid-walk is guaranteed live for the
walk's duration. **No use-after-free.**

What *is* racy by design: list membership and content during the walk. A
load/unload landing mid-walk can make one snapshot miss a module or catch one
mid-init/teardown, and a concurrent writer can change `mod->state`/`mod->mem[]`
between individual field reads — a torn logical snapshot, not unsafe memory.
Single pass, hard-capped at `AC_MAX_MODS` (1024) entries.

## 3. Protected process registry

Processes are registered by pid, but the registry stores **`task_struct`
references**, so it's namespace-safe and immune to pid reuse. Capacity is
`AC_MAX_PROCS` (64).

- **Fork inheritance** via a kretprobe on `kernel_clone`.
- **Thread-group keyed**, so a worker thread of a protected process is covered.
- **Thread-exit migration**: if the leader thread exits via `pthread_exit()`
  while a worker lives on, the registry entry migrates instead of dropping
  protection (`ac_replace_prot_task()`).
- **`CLONE_THREAD` dedup**: a `pthread_create()` by an already-protected thread
  doesn't get its own registry slot, which would otherwise exhaust the table.

## 4. ptrace and process_vm denial

A kprobe on `__x64_sys_ptrace` (and the ia32 entry) intercepts attach/debug
requests against protected processes. The **request argument is rewritten to an
invalid value**, so the syscall fails cleanly with `-EIO` and has *no side
effects* — the attach never happens.

`process_vm_readv`/`process_vm_writev` — the standard way to read or write
another process's memory without ever calling `ptrace(2)` — get the same
treatment via their own kprobes (native and ia32): the **pid argument** is
rewritten, so the syscall fails with `-ESRCH` before touching a single byte.

Per `ac_policy` bit 0 (default on) the offending process is also `SIGKILL`ed
from a private workqueue, which is safe from atomic kprobe context.

> **Implementation note.** The `__x64_sys_*`/`__ia32_sys_*` wrappers receive
> `struct pt_regs *` in `%rdi` and unpack arguments from that frame, so the
> kprobe reads and rewrites the value in the frame (`args->di`), not in the
> kprobe's own `regs` (which holds the frame pointer).

**Known gap:** a PID-reuse race. Both kprobes resolve the pid, decide
protected-or-not, and release the reference *before* the real syscall body does
its own lookup of the same pid. See
[Threat Model](Threat-Model#explicitly-out-of-scope).

## 5. Fork / exec / exit tracing

| Probe | Target | Purpose |
|---|---|---|
| kretprobe | `kernel_clone` | inheritance + `AC_EV_FORK` |
| kprobe | `do_exit` | `AC_EV_EXIT`, registry cleanup/migration |
| kprobe | `__x64_sys_execve[at]`, `__ia32_compat_sys_execve[at]` | `AC_EV_EXEC` |

execve/execveat have distinct compat syscall definitions, so the ia32 table
entry is the compat wrapper, not the generic ia32 stub — the module probes the
right one.

If a kretprobe hits its `maxactive` limit under heavy fork/exec load, the kernel
silently drops invocations. That drop is itself surfaced as `AC_EV_FORK_DROPPED`
rather than left invisible.

## 6. VMA memory scan

A snapshot of the process address space is built under the mmap read lock
(maple-tree iterator) and served to userspace via begin/get/end ioctls — the
kernel's ioctl size field is only 14 bits (16383 bytes), so bulk data can't move
in one struct. Cap: `AC_MAX_VMAS` (4096), with a `truncated` flag when hit.

| Flagged | Event | Why |
|---|---|---|
| executable **and** writable | `AC_EV_RWX` | the classic runtime code-injection signature ("RWX code cave") |
| executable with **no backing file** | `AC_EV_ANON_EXEC` | legitimate code is always file-backed; also catches write-then-`mprotect(R-X)`, where W and X are never set at the same instant and so never trip the RWX check |

`vdso`/`vvar` legitimately land in the anon-exec category, which is why the
daemon alerts on *growth* rather than raw count — see
[Detections](Detections#rwx-and-anonymous-executable-mappings).

The scan runs synchronously in ioctl context, not deferred to a workqueue.

## 7. Event ring buffer

Fixed-size ring (`AC_MAX_EVENTS` = 64 per fetch) of security events consumed by
the daemon via `AC_IOCTL_GET_EVENTS`. `AC_IOCTL_GET_EVENTS` can block
interruptibly for up to `block_ms` (clamped to 1000 ms) so the monitor isn't
spinning, and a signal interrupts the wait rather than blocking through it.
Cumulative drops are reported in `status`.

## 8. Module pinning

While the daemon holds `/dev/anticheat` open — or after `anticheat lock` —
`rmmod` fails with `EBUSY`. The `lock` pin is global rather than per-fd and
deliberately survives the locking process dying; `anticheat unlock` balances it.

## Clean unload

`ac_exit()` deregisters the misc device, unregisters every kprobe, clears the
protected-process table, and destroys the `anticheat` workqueue, in that order.
This is exercised by `test.sh`. A hang here is not a known failure mode — see
[Troubleshooting](Troubleshooting#unloading-cleanly).

## 32-bit callers

The ABI is LP64-only (`struct ac_vma_info.flags` is `unsigned long`). There is
no compat translation layer, so `ac_compat_ioctl` rejects 32-bit callers
outright with `-ENOTTY` rather than letting them silently misparse the struct.

## Kernel requirements

- **x86-64 only** — kprobe symbol names are architecture-specific.
- **6.12+** — `sized_strscpy`, the `_noprof` allocators,
  `for_class_mod_mem_type`, maple-tree VMA iteration.
- `CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL`. If a probe can't register, the
  module still loads and logs the limitation.

Every kernel-log line is prefixed `anticheat:`.
