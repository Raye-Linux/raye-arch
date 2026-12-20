# Contributing to Raye Arch

Thank you for helping build the Arch Linux edition of Raye Linux.

## Rules

1. **Clean-room only.** Never copy code, scripts, configs, or patches from
   other distributions.
2. **License.** Contributions are licensed under GPL-3.0 (see [LICENSE](LICENSE)).
   Do not add files with incompatible or unclear licenses.
3. **No secrets.** Never commit API tokens, passwords, private keys, or
   personal addresses.
4. **Stay isolated.** Raye Arch never publishes to Raye's APT repositories or
   Raye Update.

## Branches

- Open pull requests against `dev`, not `main`.
- `main` is updated from `dev` once changes are tested and ready.
- History on `main` and `dev` is preserved: no force-pushes or branch deletions.

## Commits and testing

- Keep each commit focused on one change with a short English commit message.
- Verify PKGBUILDs build cleanly in a clean chroot before submitting.
- Document how you tested your change in the pull request description.
