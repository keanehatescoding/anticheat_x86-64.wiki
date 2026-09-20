# Contributing

Summary of `CONTRIBUTING.md`, which is canonical.

This is a Linux kernel module paired with a userspace daemon/CLI, so a few
things work differently from a typical userspace-only project.

## Before you open a PR

- **Found a security vulnerability?** Don't open a public PR or issue — see the
  [Security Policy](Security-Policy).
- **Touching the kernel module or anything security-relevant?** Skim the
  [Threat Model](Threat-Model) first. It defines the adversary model and trust
  boundaries the code actually needs to hold.

## Prerequisites

| For | Needs |
|---|---|
| Kernel module | kernel headers **6.12+** (`sized_strscpy`, `_noprof` allocators, `for_class_mod_mem_type`, maple-tree VMA iteration) |
| Daemon, mock tests, server | just a C compiler; Python 3 for the server |
| Same static analysis as CI | `shellcheck` and `sparse` |

The Makefile auto-detects `LLVM=1` if your running kernel was itself built with
clang.

## Building

```sh
make                  # module + daemon
make module | daemon  # just one
make clean
```

## Pick the testing tier that matches your change

Most changes need neither root nor a VM. Full matrix:
**[Testing & CI](Testing-and-CI)**.

- **Daemon/CLI logic** → `make test-mock` (no root, no module — exactly what CI
  runs via `make ci`)
- **Server** → `./server/test_server.sh`, `python3 server/test_ratelimiter_unit.py`
- **A specific kernel-side behavior** → the purpose-built live helper for it
  (`priv-drop-test`, `render-hook-test`, `mount-ns-test`, `anon-exec-test`,
  `thread-exit-migration-test`, `thread-spawn-after-protect-test`). Each needs
  root and the real module; the comment above its Makefile target says what it
  proves.
- **Full end-to-end** → `sudo ./test.sh`. **Run this in a VM, not your main
  machine.**
- **ioctl fuzzing** → `make ioctl-fuzz`. Against the mock this only proves the
  harness doesn't crash; the real test is against a loaded module as root,
  watching `dmesg`.

## Before opening a PR

Run what CI runs:

```sh
make ci     # -Wall -Wextra -Werror build + the full mock suite
```

If you touched the kernel module, also build it against your own headers and, if
you can, boot-test it in a VM. **The per-push CI job only compiles and
sparse-checks the module — it doesn't load it.** Real load-time testing happens
in the nightly KASAN/lockdep job.

## Code conventions

- New C files: `SPDX-License-Identifier: GPL-2.0` plus a short comment
  describing the file's purpose, matching the existing files in `src/`.
- **Kernel-side changes must stay sparse-clean.** `make module` currently has
  zero sparse warnings; keep it that way.
- Shell scripts must pass `shellcheck` **and keep their executable bit** — a
  rebase or auto-fix commit can silently drop it, and CI checks for this
  specifically because it has happened before.
- Commit messages follow conventional-commit style (`fix(...)`, `feat(...)`) —
  keep new ones consistent with recent history.

## Touching the ioctl ABI

If a change alters the layout of a struct shared between the module and the
daemon (`src/anticheat.h`), **say so explicitly in the PR description.** That
determines whether `AC_IOCTL_VERSION` needs to bump — independently of the
normal version bump. See [ioctl ABI → versioning](ioctl-ABI#versioning) and
[Releasing](Releasing).

## What happens after you open a PR

- `ci.yml` runs automatically: userspace build + mock/server suite, and a kernel
  module compile + sparse + DKMS-signing smoke test against pinned linux-6.12
  headers.
- An automated Claude Code Review comment appears — **treat it as a first-pass
  reviewer, not a merge gate.**
- Heavier jobs (the real KASAN/lockdep boot fuzz, the stress test) run nightly
  rather than per PR, so **a green CI run doesn't cover everything**. For a
  security-relevant change, expect to wait for or manually trigger one.

## License

GPL-2.0. By submitting a PR you agree your contribution is under the same
license.
