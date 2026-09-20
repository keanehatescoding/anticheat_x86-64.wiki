# Detections

What the userspace side actually looks for, what each check deliberately does
*not* claim, and which ones are verdicts vs. signals for a human.

**Read this distinction first.** Some checks are evidence; some are context.
The difference is wired into the code, not just the prose: only `LOG_ALERT` and
`LOG_CRIT` feed the auto-report hook in `logmsg()`, so a heuristic logging at
`LOG_WARNING` is visible to an operator but never accumulates as a report
against a `client_id`.

| Check | Kind | Severity | Feeds ban pipeline |
|---|---|---|---|
| Syscall hook / redirect | verdict-grade | `LOG_CRIT` | ✅ |
| Hidden module | verdict-grade | `LOG_CRIT` | ✅ |
| ptrace / process_vm denial | verdict-grade | `LOG_ALERT` | ✅ |
| Baseline tamper (`--hash --check`) | verdict-grade | `LOG_ALERT` | ✅ |
| Render-hook (present-call bytes) | verdict-grade | `LOG_ALERT` | ✅ |
| Anon-exec growth | signal | `LOG_ALERT`, or `LOG_WARNING` if `--jit` | ✅ / ❌ with `--jit` |
| `LD_PRELOAD` | heuristic | `LOG_WARNING` | ❌ |
| Vulkan-layer env vars | heuristic | `LOG_WARNING` | ❌ |
| Implicit Vulkan-layer manifests | heuristic | `LOG_WARNING` | ❌ |
| VM/hypervisor presence | heuristic | `LOG_WARNING`/`LOG_INFO` | ❌ |

## RWX and anonymous-executable mappings

`anticheat scan --pid N`

Two signatures out of the kernel's VMA snapshot:

- **RWX** — a mapping that is executable *and* writable. The classic runtime
  code-injection signature.
- **Anon-exec** — an executable mapping with **no backing file at all**.
  Legitimate code is always backed by a file (the binary or a shared library),
  so this also catches the write-then-`mprotect(R-X)` pattern: shellcode written
  to an RW mapping and then made executable. W and X are never both set at the
  same instant, so that pattern never trips the RWX check.

`vdso` and `vvar` legitimately appear as anon-exec — they're present from
process start and never change. So the periodic check records each protected
pid's count when it is **first observed** and only alerts on a *later increase*
(`anon_baseline_check()`). No noise from vdso/vvar, and no allowlist to
maintain.

**This flags presence, not content.** It has no signature scanning and cannot
tell injected shellcode from a legitimate JIT engine (V8, .NET, JVM) mapping
freshly-generated machine code. A JIT-heavy protected process will show a
legitimately growing count over its lifetime. Use
[`protect --jit`](CLI-Reference#--jit) to mark such a pid: growth is still
logged, at reduced severity, just not auto-reported.

## Memory-integrity baselines

```sh
anticheat scan --pid N --hash --save     # record
anticheat scan --pid N --hash --check    # verify
```

SHA-256 over each file-backed **executable** mapping of a protected process.
`--check` reports mappings whose runtime content differs from their baseline — a
strong signal of runtime code patching.

**Never auto-created.** The daemon's periodic re-hash only compares against
baselines an operator already saved with `--save` on a binary they verified
clean. A process with no saved baseline is silently skipped, not auto-trusted.

**Storage.** `/var/lib/anticheat/baselines/` (override: `AC_BASELINE_DIR`), one
file per path, named by a SHA-256 of the path, up to 256 segment records each.

**Per-segment records.** Within a file, each mapping is keyed by
`(inode, file offset, size)` rather than path alone. A library with more than
one executable `PT_LOAD` segment gets one independently-tracked record per
segment, instead of the last `--save` silently overwriting the others, and two
mappings sharing a start offset at different lengths don't evict each other.

**Stale records are reported, not silently trusted.** A mapping at a known
`(inode, offset)` whose size no longer matches — e.g. the file was rebuilt at
the same path — is treated as having *no compatible baseline* rather than hashed
against a stale digest, and reported as such so you know to re-run `--save`. A
baseline written by a pre-per-segment daemon build is detected as an unreadable
legacy format and given the same treatment.

**Crash-safe writes.** `--save` writes via a same-directory temp file +
`rename()` under an `flock()` on the target. A write error, a killed process, or
two concurrent `--save` runs on the same path cannot corrupt or drop another
segment's record. A file already holding 256 *other* segments' records fails the
save outright rather than silently dropping it.

## Render-hook detection

`anticheat scan --pid N --check-hooks`

Catches the classic ESP/overlay/aimbot technique of inline-hooking the graphics
API's frame-present call, across **every** rendering API a Linux game
realistically uses:

| Symbol | Library | Covers |
|---|---|---|
| `vkQueuePresentKHR` | `libvulkan.so` | native Vulkan, and Proton D3D9/10/11/12 (DXVK/VKD3D translate down to Vulkan) |
| `glXSwapBuffers` | `libGL.so` | native OpenGL, older Proton titles on wined3d's GL backend |
| `eglSwapBuffers` | `libEGL.so` | EGL-created GL/GLES contexts — common under Wayland and for GLES engines |

A process using only one of the three cleanly reports the rest as "not loaded",
not an error. Most processes only ever map one.

### No signature database

The daemon reads the *exact same on-disk file* the target has mapped, parses its
ELF section headers to find the symbol's file-relative offset, and compares those
bytes against the same offset read from the target's memory via `/proc/<pid>/mem`.
An inline/trampoline hook changes those bytes; an unmodified process matches
byte for byte. The reference copy is whatever the target itself is currently
using, read fresh at check time — nothing goes stale as Mesa/NVIDIA driver or
Vulkan loader versions change.

### Whole-symbol comparison

The ELF symbol table carries each function's actual size (`st_size`), and the
check reads exactly that many bytes, clamped to
`[AC_HOOK_CHECK_MIN_BYTES, AC_HOOK_CHECK_MAX_BYTES]` = `[8, 512]`. A fixed
window would either miss a hook placed deeper into a long function or read past
the end of a short one — `glXSwapBuffers` is 17 bytes on a real system,
`vkQueuePresentKHR` is 81. `test.sh` proves the capability this unlocks by
self-hooking `vkQueuePresentKHR` at **offset 40**, past where a fixed 32-byte
window would have looked.

`st_size` comes from the same attacker-influenceable file as everything else
here, so it's bounded, never trusted as authoritative on its own. A symbol with
no size info (stripped or unusual builds) falls back to a 32-byte default window
— a deep detour into an unsized symbol could still be missed.

### Never `dlopen()`s the target file

This is a safety property, not a style preference. The path is resolved through
the *target's own* mount namespace, which is not a trusted input — a process can
be set up so an attacker controls what's mounted at the path the kernel reports.
`dlopen()` would run that file's constructors **as root**. The ELF symbol table
is parsed with plain `pread()` instead. Verified directly: a constructor planted
in a file at an attacker-controlled mount-namespace path does not run when the
check reads it.

### Mount-namespace aware

Opening the kernel-reported path from the daemon's own (host) mount namespace
would assume the file there is the file the target actually mapped — untrue for
a process in a container/sandbox with a private bind-mount at that path
(Flatpak, Steam Runtime). The daemon opens `/proc/<pid>/root/<path>` instead,
which the kernel resolves exactly as the target sees it. For a target sharing
the daemon's namespace, `/proc/<pid>/root` is just `/`, so this is a strict
correctness fix with no downside.

Verified empirically with `test/mount_ns_probe.c` plus a real `unshare --mount`
namespace in `test.sh`: without it, a private bind-mount shadowing an otherwise
identical host path silently produced the wrong reference bytes.

### Known blind spots

- **`LD_PRELOAD` symbol interposition** and **malicious Vulkan layers** — neither
  touches the target symbol's bytes. Partially covered by the heuristic checks
  below.
- **Hooks inside DXVK/VKD3D's own translation-layer code**, rather than in
  `libvulkan.so` itself.
- **Hooks in the Vulkan loader's internal dispatch table**, rather than the
  exported symbol.

GLX and EGL have no layer system, so the layer-specific gap is Vulkan-only;
`LD_PRELOAD` interposition applies to all three equally.

## LD_PRELOAD and Vulkan-layer environment variables

```sh
anticheat scan --pid N --check-preload
anticheat scan --pid N --check-vklayers
```

Both read `/proc/<pid>/environ` and report specific variables if set:

| Check | Variables |
|---|---|
| `--check-preload` | `LD_PRELOAD` |
| `--check-vklayers` | `VK_INSTANCE_LAYERS`, `VK_LOADER_LAYERS_ENABLE` (force-enable a layer by name — older and current loader mechanisms), `VK_LAYER_PATH`, `VK_ADD_LAYER_PATH` (point the loader at extra manifest directories) |

Both share one internal primitive (`ac_read_environ_vars()`) that reads
`environ` once and checks every candidate name in the same pass.

`environ` is read directly because it's populated once by the kernel at
`exec()` and never updated by the process's own later `setenv()` calls — so it
reflects what the process actually launched with, not something it could
relabel at runtime.

**Deliberately heuristics, not verdicts.** MangoHud, gamemode, gamescope and
plenty of other legitimate tools use both `LD_PRELOAD` and Vulkan layers
routinely — MangoHud's overlay *is* a Vulkan layer. A game with an FPS overlay
or a compatibility shim is normal. Both checks say so in their output, and both
log at `LOG_WARNING` so they never feed the ban pipeline on their own.

Because `environ` is fixed at `exec()`, the periodic versions warn **at most
once per pid** — re-warning about unchanging values every cycle forever would be
pure noise.

## Implicit Vulkan-layer manifests

`anticheat scan --pid N --check-implicit-layers`

`--check-vklayers` only covers the *environment variable* activation path. An
**implicit** layer manifest dropped into one of the loader's default search
directories is auto-enabled with no environment variable at all. This check
closes that by replicating what the Vulkan loader itself does:

1. **Enumerate the same directories** — the target user's own per-user paths
   (`~/.config/vulkan/implicit_layer.d/`,
   `~/.local/share/vulkan/implicit_layer.d/` — the more realistic injection
   vector, since writing there needs no elevated privilege) and the system-wide
   ones (`/etc/vulkan/implicit_layer.d/`, `/usr/share/vulkan/implicit_layer.d/`,
   and their `/usr/local/...` counterparts).
2. **Parse each `*.json` manifest** found.
3. **Cross-reference the target's own `environ`** to determine whether each
   discovered layer is actually active for *that* process right now: present,
   and not disabled via its own `disable_environment` variable.

**Per-user paths resolve against the target's user, not root's.** The daemon
runs as root but the target runs as its own user, so the uid is read from
`/proc/<pid>/status`'s `Uid:` line and resolved with `getpwuid_r()`. Using
root's `$HOME` would silently miss the entire per-user vector.

**Manifests are parsed, never executed, and never trusted as well-formed.**
This is exactly the kind of file the check exists to be suspicious of.
`json_extract_string()`/`json_extract_disable_env()` are a small, bounded,
targeted extractor for the specific fields the schema needs (`name`,
`library_path`, and the single key inside `disable_environment`'s nested object)
— not a general JSON parser. Nothing from a discovered `library_path` is ever
opened or loaded, only reported. Verified directly: a truncated, syntactically
broken manifest and 500 bytes of raw random data in the same directory don't
crash or hang the check, they're skipped.

**Allowlist, explicitly non-exhaustive.** A small list of common legitimate
overlay/vendor layer name prefixes (MangoHud, vkBasalt, RenderDoc, LatencyFleX,
Steam's overlay and Fossilize layers, and the Mesa/NVIDIA/AMD/Intel/Khronos
layers) keeps the periodic check quiet on a normal Linux gaming setup. This is
a name-based heuristic, **not a security boundary** — a cheat could name its own
layer `VK_LAYER_MANGOHUD_overlay` to blend in. Which is precisely why the
one-shot CLI check reports *every* active layer regardless of the allowlist, so
a human reviewing isn't relying on the name check alone.

**The periodic version re-scans every cycle**, unlike the environ checks —
manifest files live on disk and can change while a session is running. It reuses
`anon_baseline_check()`'s design: whatever unrecognized layers are already
active the first time a pid is observed become that pid's baseline, silently,
and only a *later increase* is worth a `LOG_WARNING`.

## VM/hypervisor detection

`anticheat vmcheck`

Checks whether the OS itself — not any specific process — is running inside a
virtual machine. Cheat authors routinely develop and test inside a VM to keep
their real hardware unbanned, or run the target game in one to reverse-engineer
the protection in a disposable environment.

Deliberately system-wide and one-shot: whether the OS is virtualized can't
change mid-session, so `cmd_start()` runs it once at startup and logs the result
rather than polling it.

Two independent, purely userspace signals — no kernel module involvement at all,
since CPUID and `/sys/class/dmi/id/` already give any process the authoritative
answer:

- **CPUID hypervisor-present bit** (leaf 1, ECX bit 31). If set, leaf
  `0x40000000`'s EBX/ECX/EDX — only architecturally defined once the presence
  bit is set — give a 12-character vendor ID: `KVMKVMKVM`, `VMwareVMware`,
  `VBoxVBoxVBox`, `Microsoft Hv`, `XenVMMXenVMM`, `TCGTCGTCGTCG` (QEMU's own
  software CPU emulation, distinct from KVM-accelerated QEMU), `prl hyperv`
  (Parallels), `bhyve bhyve`.
  `__cpuid()` is used rather than the leaf-range-checked `__get_cpuid()`
  deliberately — `0x40000000` is a hypervisor-reserved leaf, and the checked
  function would refuse to read past leaf 0's reported max standard leaf.
- **DMI/SMBIOS strings** (`sys_vendor`, `product_name`, `board_vendor` under
  `/sys/class/dmi/id/`) — corroborating, not authoritative, and it also catches
  a hypervisor that masks the CPUID bit but leaves default BIOS strings in
  place. `Microsoft Corporation` is matched only in combination with a
  `product_name` containing `Virtual Machine` (Hyper-V's real value) — real
  Microsoft Surface hardware also reports `sys_vendor=Microsoft Corporation` and
  would otherwise be a false positive.

**Heuristic.** Running in a VM is completely normal — cloud gaming, CI, testing,
GPU-passthrough streaming rigs — so this never feeds the ban pipeline.

**Unavoidable limitation.** A hypervisor can be configured to hide the CPUID
leaf (VMware's `hypervisor.cpuid.v0 = FALSE`, VirtualBox's equivalent, KVM/QEMU
CPUID masking) and to override the DMI strings (QEMU's `-smbios`). That defeats
both checks — a property of the technique, not a bug more engineering closes.

---

Kernel-side detections (syscall integrity, hidden modules, ptrace/process_vm
denial): **[Kernel Module](Kernel-Module)**.
Canonical source: `README.md`.
