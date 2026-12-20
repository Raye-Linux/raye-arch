# Raye Arch — Plan

This document outlines the architecture and milestones for the Arch Linux
edition of Raye Linux.

## 1. Goals

- Deliver the Raye desktop look, feel, and core applications on an Arch Linux base.
- Keep packaging idiomatic to Arch Linux (`pacman`, `makepkg`, clean PKGBUILDs).
- Stay cleanly isolated from the Ubuntu-based Raye Linux infrastructure.

## 2. Packaging (PKGBUILDs)

- Maintain a `pkgbuilds/` tree with one directory per package.
- Build packages in a clean chroot (`devtools` / `extra-x86_64-build`) before
  promoting changes from `dev` to `main`.
- Keep dependencies minimal and rely on official Arch repositories wherever
  possible.

## 3. Repository and mirror plan

- Host a dedicated pacman repository (`raye-arch.db`) signed with a dedicated
  GPG key separate from Raye Linux's APT archive key.
- Mirror the Git repository alongside the other Raye repositories (GitHub,
  Codeberg, GitLab, Forgejo, Cloudflare R2).
- Never push packages to Raye Linux's APT repository (`resolute*`).

## 4. Release channels

- Establish dedicated Raye Arch release channels (testing / stable) and ISO
  build profiles (`archiso`) independent of Raye Update.
- Before an edition release is marked official, it goes through owner review
  and a security audit.

## 5. What is shared with Raye Linux

- Shared: Raye artwork, desktop theme, and Raye-developed applications, consumed
  from their upstream Raye repositories under their existing licenses (GPL-3.0
  and compatible asset licenses).
- Not shared: Debian packaging, Ubuntu base configuration, APT repositories,
  and Raye Update backend.

## 6. Repository layout

- `pkgbuilds/<package>/` one PKGBUILD per package, plus its `.SRCINFO`.
- `iso/` the archiso profile of the live image, written for Raye Arch.
- `tools/` build and test scripts (clean-chroot build, repository update,
  VM boot checks).
- `docs/` this plan and the notes behind each decision.

## 7. What Raye Arch packages

Raye Linux is KDE Plasma 6 with Raye's theme, shell and apps on top. Each
row is one upstream Raye repository and the packages built from it.

| Raye repository | Packages | Notes |
|---|---|---|
| `archive` | `raye-archive` | C++ library and tool, no desktop dependency. First package. |
| `theme` | `raye-theme`, `raye-style`, `raye-icon-theme`, `raye-cursor-theme`, `raye-sound-theme`, `raye-shell`, `raye-sddm-theme`, `raye-plymouth-theme`, `raye-grub-theme`, `raye-polkit-agent` | The plain files come from the `raye-theme` PKGBUILD; `raye-style`, `raye-shell` and `raye-polkit-agent` each have their own. Needs the Inter font and Plasma 6.6 or newer. |
| `apps` | `raye-apps` | One package for now (Task Manager, Calendar, Clock, Scan, graphics, Control Panel, Registry Editor, the portal); to be split per app. |
| `settings` | `raye-settings` | CMake, Qt 6, Kirigami. |
| `files` | `raye-files` | Raye's fork of Dolphin. |
| `store` | `raye-store` | Needs a pacman backend upstream before it can manage system packages; Flatpak works as is. |
| `installer` | `raye-installer` | Calamares with Raye's pages. The install scripts need Arch versions. |

Rules for every PKGBUILD:

- Sources come from the Raye repository itself, pinned to a commit (the
  Raye repositories have no release tags yet), with a checksum.
- Dependencies come from the official Arch repositories. Nothing is taken
  from the AUR or from another distribution's packaging.
- `pkgver` is the version the upstream project gives itself, with
  the commit count and hash appended.
- Tests that upstream ships run in `check()`.

Not packaged: Raye Update (updates come from pacman), the APT keyring, and
the Ubuntu base packages (`raye-base` gets an Arch counterpart written
here).

## 8. Milestones

1. **M1, first package.** `raye-archive` builds in a clean chroot, installs
   and passes its tests. This settles the PKGBUILD conventions and the
   build script.
2. **M2, the look.** The theme packages install on a stock Arch Plasma
   system and the desktop looks like Raye: colours, icons, taskbar, Start
   menu, sign-in and lock screens.
3. **M3, the apps.** Apps, Settings and Files build and run.
4. **M4, the repository.** A signed pacman repository with its own key and
   a `raye-keyring` package; a test machine installs everything with
   `pacman -S`.
5. **M5, the image.** An archiso profile boots to the Raye desktop in a
   virtual machine, on UEFI.
6. **M6, the installer.** The live image installs Raye Arch to disk and the
   installed system boots.
7. **M7, testing channel.** First public testing image, then owner review
   and the security check before anything is called official.

Later: the Raye kernel on Arch (`linux-raye`), Store support for pacman,
Secure Boot, the gaming and Windows-apps sets.

## 9. Testing

- Every package builds in a clean chroot before it reaches `main`.
- Every milestone is checked in a QEMU/KVM virtual machine: a fresh Arch
  install for the packages, and a boot of the image itself from M5 on.
- What was tested, and how, goes in the commit or pull request.

## 10. Open questions

- **Desktop patches.** Raye patches Plasma (`plasma-workspace`,
  `plasma-desktop`, `konsole`) against Ubuntu's source versions. Arch ships
  newer Plasma releases, so each patch would need a rebase and a rebuild of
  Arch's package. To decide: carry them as `raye-plasma-*` packages, or
  start with stock Plasma and add them later.
- **archiso profile.** Whether the profile may start from the example
  profile that ships with archiso (GPL-3.0-or-later, an upstream project),
  or must be written from nothing.
- **Kernel.** Raye's kernel is Ubuntu's kernel plus patches. On Arch the
  base would be the mainline kernel with the Raye patches and config
  fragments on top.
- **Hosting.** Where the pacman repository and the images are served from.

## 11. Known gaps in the packages

What builds today leaves these out, each for a stated reason:

- **Tests.** The packages build with `BUILD_TESTING=OFF`, except
  `raye-archive`. Upstream's test suites need a display-less Plasma session
  and more build dependencies; they are to be switched on package by package.
- **Launch feedback.** `kwin/launchfeedback` is written for the effect API
  of KWin 6.6 and does not compile against Arch's KWin. It needs a port
  upstream.
- **Files that replace Plasma's own.** Upstream puts its lock screen, its
  volume and brightness pop-up, and its `systemsettings` and `kcmshell6`
  commands in place of the stock files. pacman does not let two packages
  own one file, so these are not switched in yet. `raye-settings` keeps its
  two wrappers under `/usr/share/raye-settings/wrappers`.
- **System defaults.** `raye-desktop-defaults` makes Raye the look of new
  accounts (tested in a virtual machine with a new account). Left out for
  now: the taskbar layout (new accounts get Plasma's own panel in Raye
  colours), the Wayland sign-in settings (`config/sddm-raye.conf`), the
  accent repair step, the Flatpak overrides and the "KDE Plasma (standard)"
  session.
- **Boot.** `raye-grub-theme` ships without the Inter bitmap fonts, so GRUB
  draws titles in its built-in font; `raye-plymouth-theme` ships without an
  initramfs hook. Both need Arch versions (`mkinitcpio`, static Inter faces).
- **Paths.** Some upstream files install to `/usr/libexec`, which Arch does
  not use; they are left where upstream's own service files look for them.
