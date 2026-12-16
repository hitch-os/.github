# Security policy

Hitch writes raw disks and runs a privileged helper, so we take security reports seriously.

## Reporting a vulnerability

Please **don't open a public issue**. Use GitHub's private reporting instead:
[Report a vulnerability](https://github.com/hitch-os/hitch/security/advisories/new).

Include what you found, how to reproduce it, and which Hitch version and OS you used. We aim to
reply within a week and will credit you in the release notes unless you'd rather we didn't.

## What counts

Especially welcome:

- Any way to make Hitch write to the disk the running system is on, or to a disk the user didn't pick.
- Ways to bypass the checksum or signature checks on downloaded systems, the signed catalog, or
  release files (`SHA256SUMS.minisig`).
- Problems with the privileged helper (`hitch-helper`) or its elevation on Windows or Linux.
- Leaks of account passwords: Hitch should only ever store password hashes on a drive.

## Supported versions

Security fixes go into the latest release. Please update before reporting.
