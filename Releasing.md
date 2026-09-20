# Releasing

Summary of `RELEASING.md`, which is canonical — follow that file when actually
cutting a release; this page is orientation.

## Two independent version numbers

### Package version — `MAJOR.MINOR.PATCH`

Tracked in **two places that must move together**:

| Place | Why it matters |
|---|---|
| `dkms.conf`'s `PACKAGE_VERSION` | not cosmetic — it's the literal path component for DKMS's staged source (`/usr/src/anticheat-$VERSION`) and built module. `scripts/dkms-install.sh` reads it dynamically, so that script needs no edit on a bump. |
| `MODULE_VERSION("...")` at the bottom of `src/anticheat_module.c` | shows up in `modinfo anticheat.ko` |

Bumped by judgment, not a mechanical rule — this is a kernel module + CLI pair,
not a library with a formal public API:

- **MAJOR** — an incompatible ioctl wire-protocol change, or removing/renaming a
  CLI subcommand or its documented behavior
- **MINOR** — a new detection feature, subcommand, or flag, backward compatible
- **PATCH** — bug fixes, hardening, docs/CI with no new user-facing surface

### `AC_IOCTL_VERSION` — a different number, a rarer trigger

In `src/anticheat.h`, reported by `anticheat status`. It's the **wire-protocol
version for the `/dev/anticheat` ioctl ABI**, not the package version. Bump it
**only when an ioctl struct layout changes incompatibly** — a daemon and module
built at different `AC_IOCTL_VERSION`s is the exact "these two don't speak the
same protocol" case it guards against — independently of whatever package bump
is happening in the same release.

## Checklist

1. **Confirm `master` is green** and skim `git log v<LAST>..HEAD` for anything
   that changes which bump applies.
2. **Bump `PACKAGE_VERSION` and `MODULE_VERSION` together, in one commit.** Bump
   `AC_IOCTL_VERSION` too, but only if the ioctl struct layout actually changed.
3. **Open it as a normal PR**, get it through CI, merge.
4. **Tag the merged commit and push the tag:**

   ```sh
   git checkout master && git pull --ff-only
   git tag -a v<VERSION> -m "v<VERSION>"
   git push origin v<VERSION>
   ```

5. **The tag push triggers `release.yml`**, which builds the userspace daemon,
   packages it as `anticheat-<tag>-x86_64.tar.gz` (a tarball, because a bare
   binary asset doesn't reliably keep its executable bit through a GitHub
   Release download), and creates the Release. This is the point of tagging: CI
   artifacts from a plain push are ephemeral; a Release's assets are permanent.

   > **The kernel module is deliberately not published as a raw `.ko`.** The
   > workflow still builds it — gating the Release on it compiling — but doesn't
   > attach it. A `.ko` linked against a *synthesized* `Module.symvers` to
   > satisfy modpost is not a module verified to load on any real running
   > kernel; vermagic and, with `CONFIG_MODVERSIONS`, symbol CRC checks would
   > plausibly reject it. Publishing it as a generic "linux 6.12 module" would
   > overstate what was verified. `make module`, `scripts/dkms-install.sh`, and
   > the AUR package build a real one against the installing machine's kernel.

6. **Sanity-check the published Release**: download the archive, extract it,
   confirm the binary is executable without a manual `chmod`, and run its
   `--help`/`status` against the mock. **Not a substitute** for real load-time
   testing of the module — just a check that the one shipped asset isn't
   obviously broken.
7. **Update the AUR package — in *both* places.**

   ```sh
   cd packaging/aur
   sed -i "s/^pkgver=.*/pkgver=<VERSION>/; s/^pkgrel=.*/pkgrel=1/" PKGBUILD
   updpkgsums                          # real digest replaces the SKIP
   makepkg --printsrcinfo > .SRCINFO   # AUR enforces *this* file's digest
   cd - && ./scripts/check-aur-checksum.sh
   ```

   `updpkgsums` is **not optional bookkeeping.** Until the tag from step 4
   exists there's no tarball to hash, so `sha256sums` sits at the `SKIP`
   placeholder — which, once the tarball does exist, means the package installs
   whatever bytes that URL happens to serve, unchecked.
   `scripts/check-aur-checksum.sh` is the backstop: it tolerates `SKIP` only
   while `v<pkgver>` is untagged, and CI runs it on every push, so forgetting
   this turns `master` red rather than shipping quietly.

   Then mirror it into the AUR checkout — every edit above happened *here*, so
   that checkout still holds the old `pkgver` and the old `SKIP`:

   ```sh
   AUR=<path-to-aur-checkout>
   cp packaging/aur/PKGBUILD packaging/aur/.SRCINFO packaging/aur/hypranticheat-dkms.install "$AUR/"
   git -C "$AUR" diff --stat   # expect all three files listed as changed
   git -C "$AUR" commit -am "Update to v<VERSION>" && git -C "$AUR" push
   ```

   > **If that `commit` reports *nothing to commit*, the `cp` did not land.**
   > The `&&` then swallows the `push` and the release has **not** reached AUR,
   > however clean the output looks. `check-aur-checksum.sh` won't catch this
   > either — it reads this repo's copy, which by then is correct.

   (`pkgrel` bumps on its own, without a `pkgver` change, only when the
   *packaging* changes but upstream didn't.)

8. **Bump the Debian and Fedora packaging to match.** Neither publishes anywhere
   automatically — no PPA or COPR is wired up — this just keeps `packaging/`
   buildable at the new version for anyone building locally.

   ```sh
   cd packaging/debian && dch -v <VERSION>-1 "New upstream release." && cd -
   rpmdev-bumpspec -n <VERSION> -c "New upstream release." packaging/fedora/hypranticheat.spec
   ```

There is **no** separate "-dev"/pre-release version between releases — the next
bump happens at step 2 of the *next* release, not right after this one ships.
