# ioctl ABI

`src/anticheat.h` — the shared ABI between the kernel module and the userspace
daemon/CLI. Plain C types only, so the same header is included by both kernel
and userspace code.

```c
#define AC_DEV_PATH      "/dev/anticheat"
#define AC_IOCTL_MAGIC   0xAC
#define AC_IOCTL_VERSION 2
```

## Access control

`CAP_SYS_ADMIN` is rechecked on **every ioctl**, not just at `open()`. So a
process that opens the device privileged and later drops privileges — a normal
pattern — or one that receives the fd via `SCM_RIGHTS` or an inherited
`exec()`, does not retain access. `test/priv_drop_test.c` proves this directly:
open as root, drop all privileges on the same process with the fd still open,
confirm the next ioctl is rejected with `-EPERM`.

**LP64 only.** `struct ac_vma_info.flags` is `unsigned long`, which changes size
under a 32-bit (ILP32) caller, and there is no compat translation layer.
`ac_compat_ioctl` rejects 32-bit callers with `-ENOTTY` rather than letting them
silently misparse the struct.

## Commands

The kernel's ioctl size field is **14 bits (max 16383 bytes)**, so bulk data
moves through begin/get/end triples rather than one giant struct.

| Command | Nr | Dir | Payload |
|---|---|---|---|
| `AC_IOCTL_STATUS` | 1 | R | `struct ac_status` |
| `AC_IOCTL_ADD_PROC` | 2 | W | `struct ac_proc_id` |
| `AC_IOCTL_DEL_PROC` | 3 | W | `struct ac_proc_id` |
| `AC_IOCTL_SCAN_BEGIN` | 4 | WR | `struct ac_scan_begin` |
| `AC_IOCTL_CHECK_SYSCALLS` | 5 | R | `struct ac_syscall_check` |
| `AC_IOCTL_GET_EVENTS` | 7 | WR | `struct ac_event_list` |
| `AC_IOCTL_FLUSH_EVENTS` | 8 | — | none |
| `AC_IOCTL_LIST_PROTECTED` | 9 | R | `struct ac_prot_list` |
| `AC_IOCTL_LOCK` | 10 | — | none |
| `AC_IOCTL_UNLOCK` | 11 | — | none |
| `AC_IOCTL_SCAN_GET` | 12 | WR | `struct ac_scan_get` |
| `AC_IOCTL_SCAN_END` | 13 | — | none |
| `AC_IOCTL_MODS_BEGIN` | 14 | R | `unsigned int` |
| `AC_IOCTL_MODS_GET` | 15 | WR | `struct ac_mod_get` |
| `AC_IOCTL_MODS_END` | 16 | — | none |

(Nr 6 is unused.)

## Limits

| Constant | Value | Bounds |
|---|---|---|
| `AC_MAX_COMM` | 16 | comm name |
| `AC_MAX_PROCS` | 64 | protected process registry |
| `AC_MAX_PROTS` | 64 | entries per `LIST_PROTECTED` |
| `AC_MAX_VMAS` | 4096 | VMA snapshot cap |
| `AC_VMA_PATH` | 128 | VMA path string |
| `AC_MAX_MODS` | 1024 | module snapshot cap |
| `AC_MAX_EVENTS` | 64 | events per `GET_EVENTS` |
| `AC_EVENT_DATA` | 128 | event detail string |
| `AC_MOD_NAME_LEN` | 64 | module name |
| `AC_GET_EVENTS_MAX_BLOCK_MS` | 1000 | clamp on `block_ms` |

## Event types

| Event | Meaning |
|---|---|
| `AC_EV_FORK` | protected process forked a child (child inherits protection) |
| `AC_EV_EXEC` | protected process invoked `execve` |
| `AC_EV_EXIT` | protected process exited |
| `AC_EV_PTRACE` | ptrace attempt against a protected process (denied) |
| `AC_EV_SYSCALL_HOOK` | syscall table entry pointing outside core kernel text |
| `AC_EV_RWX` | executable+writable mapping in a protected process |
| `AC_EV_ANON_EXEC` | executable mapping with no backing file |
| `AC_EV_INFO` | informational (module load/unload, …) |
| `AC_EV_PROCESS_VM` | `process_vm_readv`/`writev` against a protected process (denied) |
| `AC_EV_SYSCALL_REDIRECT` | a handler address changed since the boot snapshot but still points inside core text |
| `AC_EV_FORK_DROPPED` | a kretprobe hit `maxactive` and the kernel dropped invocations |

**New values are always appended, never inserted.** `AC_EV_PROCESS_VM`,
`AC_EV_SYSCALL_REDIRECT`, and `AC_EV_FORK_DROPPED` all came after the original
set specifically so a module/daemon version mismatch can't silently
*misclassify* an event that already shipped.

`AC_EV_FORK_DROPPED` carries no meaningful pid — the whole point is that the
affected pid was never observed. Its `data` names which probe missed and by how
much.

## Key structs

### `ac_status`

ABI version, discovered `syscall_table_addr`, `active_procs`, `events_dropped`,
`locked`, `syscall_hook_count`, `kill_dropped`.

### `ac_proc_id`

```c
int  pid;
int  ref_pid;      /* <=0: resolve pid in the caller's own (host) ns.
                    * >0: resolve within the ns that host-pid ref_pid lives in. */
int  jit_allowed;  /* mark as a known JIT-using binary (see --jit) */
char comm[AC_MAX_COMM];
```

### `ac_scan_begin`

In: `pid`, `ref_pid`, `emit_events`. Out: `resolved_pid` (the host-namespace
pid the lookup landed on — **use this**, not the input `pid`, for any
subsequent `/proc/<pid>/…` access), `n_vmas`, `rwx_count`, `exec_count`,
`anon_exec_count`, `truncated`.

### `ac_syscall_check`

Range-check fields (`table_addr`, `nr_syscalls`, `total`, `non_text`, `hooked`)
plus the boot-baseline fields:

| Field | Meaning |
|---|---|
| `baseline_ready` | 1 if a boot-time handler-address snapshot was captured |
| `redirected` | entries whose handler differs from the baseline while still inside core text |
| `checksum_mismatch` | whole-table SHA-256 differs — catches handler churn the per-slot walk didn't individually flag |
| `baseline_sha256[65]` | hex digest captured at load; empty if `baseline_ready == 0` |
| `current_sha256[65]` | hex digest of the live table as of this check |
| `ok` | 1 if no hooked, redirected, or checksum-mismatched entries |

### `ac_event_list`

```c
unsigned int count;
unsigned int dropped;    /* cumulative */
unsigned int block_ms;   /* in: 0 = return immediately (pre-v2 behavior).
                          * >0 = block interruptibly up to this many ms,
                          * woken early on the first event. Clamped to
                          * AC_GET_EVENTS_MAX_BLOCK_MS. Not echoed back. */
struct ac_event events[AC_MAX_EVENTS];
```

A zero-filled struct — exactly what every pre-v2 caller sends — means
"return immediately", so `block_ms` was added without breaking older callers.
A signal (including a plain `SIGTERM` asking a thread to stop) interrupts the
wait and the ioctl returns `-EINTR`/`-ERESTARTSYS`. **Callers must not treat
that as the field being ignored.**

### VM flag constants

```c
#define AC_VM_EXEC  0x4
#define AC_VM_WRITE 0x2
```

The Linux ABI bit numbers for `VM_EXEC`/`VM_WRITE`, stable for decades. The
daemon uses these instead of pulling in kernel headers; the module reports raw
`vma->vm_flags`, so the values must match the running kernel.

## Versioning

`AC_IOCTL_VERSION` is the **wire-protocol version**, reported by
`anticheat status`. It is a different number from the package version
(`dkms.conf`'s `PACKAGE_VERSION` / `MODULE_VERSION`) and moves on a different,
much rarer trigger: **only when an ioctl struct layout changes incompatibly**.
A daemon and module built at different `AC_IOCTL_VERSION`s is the actual "these
two don't speak the same protocol" case this guards against.

If you change a shared struct's layout, say so explicitly in the PR description
— that's what determines whether this bumps. See [Releasing](Releasing).

## Fuzzing the interface

`test/ioctl_fuzz.c` hammers every command with malformed sizes, boundary values,
and null/unmapped/wild pointers — the real attack surface any local process
holding an open fd can reach. See
[Testing & CI → ioctl fuzzing](Testing-and-CI#ioctl-fuzzing).
