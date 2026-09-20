# Getting Started

The fastest path from a fresh checkout to something running. For a durable
install that survives kernel upgrades, see [Installation](Installation) instead.

> **Run the live/root steps in a VM, not your main machine.** A bug in a loaded
> kernel module can panic or corrupt the host, not just crash a process.

## Requirements

| For | You need |
|---|---|
| Daemon/CLI, mock tests, server | a C compiler; Python 3 for the server |
| Kernel module | kernel headers for **6.12 or newer**, matching the kernel you'll load it on |
| Everything | **x86-64** — no other architecture is supported |

The module needs `CONFIG_KPROBES` and `CONFIG_KALLSYMS_ALL` in the target
kernel. If a probe can't be registered the module still loads and logs the
limitation rather than failing outright.

The Makefile auto-detects a clang/LLVM-built kernel (as on Arch/CachyOS) and
builds the module with the same toolchain.

## 1. Build

```sh
make              # anticheat.ko + the anticheat binary
make daemon       # userspace only — no kernel headers needed
make module       # module only
```

## 2. Try it with no root and no kernel module

`test/mock_anticheat.c` is an `LD_PRELOAD` stand-in for the kernel module that
implements the same ioctl ABI. It exercises every CLI command end to end
without loading anything into the kernel:

```sh
make test-mock                  # the full mock suite
# or drive the CLI by hand:
LD_PRELOAD=test/libmock_anticheat.so ./anticheat status
```

This is a development tool only. See [Testing & CI](Testing-and-CI#the-userspace-mock).

## 3. Load the module and protect a process

```sh
sudo insmod ./anticheat.ko        # or: sudo modprobe anticheat, after install
sudo ./anticheat status
sudo ./anticheat protect --pid $(pgrep -x mygame)
sudo ./anticheat list
```

Protection is **inherited by forked children**, and the registry stores
`task_struct` references rather than bare pid numbers, so it's immune to pid
reuse. While a protected process is registered:

- `ptrace` attach against it fails with `EIO` and never actually attaches
- `process_vm_readv`/`process_vm_writev` against it fail with `ESRCH` before
  reading a byte
- by default (`ac_policy` bit 0) the offending process is also `SIGKILL`ed

## 4. Take a memory-integrity baseline

Baselines are never created automatically — only an operator running `--save`
on a binary they have already verified clean creates one.

```sh
sudo ./anticheat scan --pid <pid> --hash --save    # record
sudo ./anticheat scan --pid <pid> --hash --check   # verify against the record
```

## 5. Run the monitor

```sh
sudo ./anticheat start            # or --foreground
```

The monitoring loop consumes kernel events and re-runs every periodic check on
its own schedule; alerts go to syslog (`LOG_AUTH`) and `/var/log/anticheat.log`.
See [Monitoring Daemon](Monitoring-Daemon) for the full schedule and severity
rules.

## 6. Full live test

```sh
sudo ./test.sh
```

Loads the module, protects a victim `sleep`, verifies fork inheritance, attempts
a `strace -p` attach (which must be denied), runs scans and baselines, and
verifies lock/unlock semantics.

## Unloading

```sh
sudo ./anticheat unlock     # only if lock was used, or the daemon crashed while holding it
sudo rmmod anticheat
```

`rmmod` returns `EBUSY` while the daemon holds `/dev/anticheat` open or the
module is explicitly `lock`ed. `unlock` balances the global pin count directly,
so it works even if the process that took the lock is long gone — that's the
documented panic-button recovery path.

If a load, unload, or normal use ever ends in a crash or hang, go to
[Troubleshooting](Troubleshooting) **before** loading it again.
