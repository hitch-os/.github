<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hitch-os/hitch/main/assets/brand/wordmark/hitch-wordmark-light.svg">
    <img src="https://raw.githubusercontent.com/hitch-os/hitch/main/assets/brand/wordmark/hitch-wordmark-ink.svg" alt="hitch" width="220">
  </picture>
</h1>

<p align="center">
  Install a full, persistent Linux system (or Windows To Go) onto USB drives or secondary internal drives — one drive or many at once — from Windows or Linux.
</p>

<p align="center">
  <a href="https://hitch-os.github.io">Website</a> ·
  <a href="https://github.com/hitch-os/hitch/releases/tag/v0.1.0-rc.1">Download v0.1.0-rc.1</a> ·
  <a href="https://github.com/hitch-os/hitch/releases">All Releases</a> ·
  <a href="https://github.com/hitch-os/hitch">Source Code</a>
</p>

---

Unlike live-USB tools, Hitch makes a **real, persistent install**: updates, apps, and files stay, and a portable drive boots on any UEFI PC. Build once and write to one drive or an entire batch in parallel, with each drive receiving its own unique identity (partition GUIDs, `machine-id`, SSH host keys, and hostname).

## Supported systems

| System | Editions | Status (boot-tested 2026-12-14) |
|---|---|---|
| Ubuntu | Desktop, Server | 26.10, 26.04, 24.04, 22.04 (desktop) |
| Ubuntu flavours | Kubuntu, Xubuntu, Lubuntu, Ubuntu MATE, Budgie, Studio, Unity, Cinnamon, Edubuntu, Kylin | 26.10, 26.04 (not MATE), 24.04 |
| Linux Mint | Cinnamon, MATE, Xfce | 22.3, 21.3 |
| Zorin OS | Core | 18, 17 |
| Pop!_OS | Intel/AMD, NVIDIA | 26.04, 24.04 (Secure Boot must be off) |
| Debian, Kali Linux, Fedora, openSUSE Tumbleweed, Arch Linux, CachyOS, NixOS, Bazzite | — | Planned |
| Windows To Go | From your own ISO | Planned |

Releases not boot-tested yet are offered in the app and marked **Untested**.

## Safety & privacy

- **Built on your own PC:** Hitch downloads official ISOs directly from each project's servers (verifying SHA-256 checksums, and PGP signatures where signed) or uses an ISO you supply. Hitch never hosts or redistributes operating system images.
- **System disk refusal:** A separate privileged helper (`hitch-helper`) independently re-validates every target drive and refuses the disk running your operating system.
- **Minimal privilege:** The GUI runs unprivileged. Linux builds run rootless in a user namespace, and disk writes use `udisks2` + polkit on Linux or a dedicated UAC helper on Windows.
- **Secure Boot & verification:** Portable installs use the UEFI removable boot path with signed shim/GRUB where supported, and every written drive is verified after flashing. Passwords only ever leave the app as hashes.

## License & legal

- **License:** [Apache-2.0](https://github.com/hitch-os/hitch/blob/main/LICENSE) (see [NOTICE](https://github.com/hitch-os/hitch/blob/main/NOTICE)).
- **Trademarks:** Distribution and product names are trademarks of their respective owners. Hitch is not affiliated with or endorsed by any of them.

Hitch is developed with AI assistance (Claude). All code is reviewed by the maintainers.
