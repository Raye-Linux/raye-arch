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
