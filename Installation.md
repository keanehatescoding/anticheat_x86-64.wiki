# Installation

Four install paths, in rough order of how durable they are. Pick by what your
distro looks like, not by what's quickest.

| Path | Survives kernel upgrade | Secure Boot | Use when |
|---|---|---|---|
| [`make install`](#static-install) | ❌ | ❌ (unsigned) | quick local testing |
| [DKMS](#dkms-rebuild-on-kernel-upgrade--secure-boot) | ✅ | ✅ (MOK) | a normal desktop distro |
| [Distro package](#distro-packages) | ✅ | ✅ (MOK) | you want package-manager integration |
| [`make install-deck`](#steamos--steam-deck--other-immutable-distros) | ❌ | n/a | SteamOS and other immutable `/usr` |

## Static install

```sh
sudo make install
```

Installs the binary to `/usr/local/sbin` and the module to
`/lib/modules/$(uname -r)/extra/`. It does **not** survive the next kernel
upgrade, and it won't load at all under Secure Boot without a signature.
`sudo make uninstall` reverses it.

## DKMS: rebuild on kernel upgrade + Secure Boot

```sh
sudo ./scripts/dkms-install.sh
```

This registers the module with DKMS, which rebuilds it automatically every time
a new kernel package is installed (via the `/etc/kernel/postinst.d/dkms` hook
most distros already ship).

It also installs an `/etc/dkms/framework.conf.d/anticheat.conf` fragment
pointing DKMS's **built-in** Secure Boot signing at a self-generated Machine
Owner Key under `/var/lib/anticheat/mok/`. From then on DKMS signs every build
with it automatically — no custom signing script involved.

**The first build on a Secure Boot machine asks you to reboot once and approve
the key in the firmware's blue "MOK Management" screen.** That's a UEFI
requirement — no software can auto-approve a new trusted key, by design — and
it happens once per machine, not per kernel update.

`dkms.conf` sets `BUILD_EXCLUSIVE_KERNEL` to 6.12+, so DKMS cleanly skips a
still-installed older kernel during a staggered upgrade instead of failing with
a raw compiler error.

### DKMS does not autoload the module

`AUTOINSTALL="yes"` only makes DKMS *rebuild and install* the module for each
new kernel. It does not `modprobe` it. Loading is a manual step on every install
and every subsequent kernel upgrade:

```sh
sudo modprobe anticheat
```

Nothing in this project installs a `/etc/modules-load.d/` entry, a systemd unit
for the module, or `modprobe_on_install` in DKMS's framework config.

### Removing the DKMS registration

```sh
sudo dkms remove -m anticheat -v 1.0.0 --all     # version from dkms.conf's PACKAGE_VERSION
```

## Distro packages

All three produce the same `hypranticheat` / `hypranticheat-dkms` split, with
the DKMS + MOK setup wired into the package manager's own hooks instead of a
manual script run.

| Distro | Location | Status |
|---|---|---|
| Arch / AUR | `packaging/aur/` (`PKGBUILD`, pacman `post_install`/`post_upgrade`/`pre_remove`) | built and verified on a real Arch machine |
| Debian / Ubuntu | `packaging/debian/` (stage as `debian/` at the repo root, then `dpkg-buildpackage`) | **not yet** run through a real build + install cycle |
| Fedora / RHEL | `packaging/fedora/hypranticheat.spec` (`rpmbuild`, `%post`/`%preun`) | **not yet** run through a real build + install cycle |

Read the "Not yet verified" section in each one's `README.md` before relying on
the Debian or Fedora packaging. Neither is published to an archive, PPA, or
COPR — build locally.

## SteamOS / Steam Deck / other immutable distros

`/lib/modules` and `/usr` are read-only on SteamOS and get replaced wholesale on
every OTA update, so neither `make install` nor DKMS's kernel-postinst rebuild
hook applies.

```sh
make install-deck        # installs under ~/.local/share/anticheat
sudo insmod ~/.local/share/anticheat/anticheat.ko
```

This must be rebuilt and reloaded manually after a SteamOS update — there is no
on-device header package for DKMS to rebuild against. `make uninstall-deck`
reverses it.

## Optional: the report server

`server/ac_server.py` is a separate, optional service with no kernel
involvement at all. `server/ac_server.service` is a ready-to-copy systemd unit
(dedicated non-root user, `Restart=on-failure`, `ProtectSystem=strict`,
`NoNewPrivileges=true`). See [Report Server](Report-Server#deployment) for the
install steps and the TLS caveat.

---

Canonical source: `README.md` → "Build", "Load / use", "Automatic rebuild on
kernel updates + Secure Boot (DKMS)", "SteamOS".
