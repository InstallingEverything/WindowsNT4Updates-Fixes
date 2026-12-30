# Windows NT 4.0 Updates, Fixes & Drivers

A curated collection of updates, fixes, drivers, and applications for Microsoft Windows NT 4.0,
compiled to bring the OS as close to current as possible.

<p align="center">
  <img src="NT4Logo.png" alt="Windows NT 4.0 Logo">
</p>

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Installation](#installation)
  - [Recommended Install Order](#recommended-install-order)
- [Contents](#contents)
- [Verifying Your Download](#verifying-your-download)
- [Compatibility](#compatibility)
- [Known Issues / Troubleshooting](#known-issues--troubleshooting)
- [Stats](#stats)
- [License & Disclaimer](#license--disclaimer)
- [Contributing](#contributing)

## Overview

This project provides a bootable ISO containing service packs, hotfixes, drivers, and
essential applications for Windows NT 4.0, primarily targeting virtual machine environments.

## Getting Started

> **Important:** It is strongly recommended to take a VM snapshot before proceeding.

1. Download the ISO from the [Releases](../../releases) page.
2. Mount it in your VM or burn it to a DVD.
3. The ISO will autostart and display an interactive menu.

<p align="center">
  <img src="Screenshot2.png" alt="Autostart menu screenshot">
</p>

## Installation

Everything below — service packs, hotfixes, Internet Explorer, Media Player, .NET/JET, apps, and
drivers — is included on the ISO. You do not need to download anything separately.

Follow the menu options in order. Items can also be accessed directly from the root of the disc:

- **Service Packs** — install before any other updates
- **Internet Explorer** — available on the root of the disc or via the menu

### Recommended Install Order

Installing these out of order on NT 4.0 is a common source of broken installs. Follow this order:

1. **Service Pack 6a** ([SP.md](SP.md)) — install first; it is cumulative and supersedes SP1–5.
2. **Post-SP6a hotfixes** ([Updates.md](Updates.md)) — Windows NT 4.0 system updates.
3. **Internet Explorer** ([Apps.md](Apps.md)) — pick the version your apps require, then apply the
   matching IE updates from [Updates.md](Updates.md).
4. **Windows Media Player 6.4** — then its updates from [Updates.md](Updates.md).
5. **Windows Installer, .NET Framework 1.1, JET 4.0 SP8** ([Apps.md](Apps.md)) — in that order, only
   if a specific app you plan to install requires them.
6. **Drivers** ([Drivers.md](Drivers.md)) — install last, after the OS and runtime updates are in place.

Reboot after each major step (service pack, IE version change, driver install) before continuing.

## Contents

| Section | Description |
|---|---|
| [Updates](Updates.md) | Hotfixes and patches |
| [Service Packs](SP.md) | Official Microsoft service packs |
| [Drivers](Drivers.md) | Hardware drivers (USB, audio, video) |
| [Apps](Apps.md) | Essential applications (.NET, IE, Media Player, etc.) |
| [Changelog](CHANGELOG.md) | What changed between releases |

## Verifying Your Download

Each release ISO's SHA-256 checksum is published in [CHECKSUMS.md](CHECKSUMS.md). Verify your
download before mounting it:

```powershell
# Windows (PowerShell)
Get-FileHash .\NT4.V1.1.1.iso -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum NT4.V1.1.1.iso
```

Compare the result against the value listed for that release in [CHECKSUMS.md](CHECKSUMS.md).

## Compatibility

The included drivers have been tested with:

- VMware Workstation (all drivers supported, including SVGA II video)
- PCem and VirtualBox (audio and USB drivers only — video driver is VMware-specific)

## Known Issues / Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| VM hangs or blue-screens during setup/boot on a modern host | NT 4.0 has no native multi-core/ACPI support | Configure the VM with **1 vCPU** and disable ACPI/APIC support before installing. The Service Pack 6a multiprocessor hotfix (Q238891 — see [SP.md](SP.md)) is also included on the disc and should be applied once the OS is up. |
| `STOP 0x0000007B INACCESSIBLE_BOOT_DEVICE` | Wrong virtual disk controller selected for the VM | Use a **SCSI** (BusLogic) virtual disk controller in VMware, or the controller NT 4.0's installer can see — IDE SATA/NVMe controllers are not recognized by NT 4.0's setup. |
| Display stuck at 16 colors / low resolution after install | The generic VGA driver is all that's installed by default | Install the VMware SVGA II driver from [Drivers.md](Drivers.md) after the OS and service pack are in. |
| No sound or USB devices detected | Default NT 4.0 install has no drivers for virtualized audio/USB hardware | Install the Sound Blaster AudioPCI and Inside Out Networks USB drivers from [Drivers.md](Drivers.md). |
| ISO doesn't autostart | Autorun is disabled or not supported by the VM/host | Open the mounted drive in Explorer/File Manager and run the menu executable at the root of the disc manually. |
| Service pack or hotfix install hangs or fails | Installed out of order, or running with more than 1 vCPU | Follow the [Recommended Install Order](#recommended-install-order); drop to 1 vCPU for the install. |
| Downloaded ISO won't mount or looks corrupted | Incomplete or corrupted download | Verify the file against [CHECKSUMS.md](CHECKSUMS.md) and re-download if it doesn't match. |

Hit something not listed here? Open an issue with your VM platform, host CPU, and the exact point
of failure.

## Stats

<p align="center">
  <a href="https://github.com/InstallingEverything/WindowsNT4Updates-Fixes/compare/V1.1.1...main"><img src="https://img.shields.io/github/commits-since/InstallingEverything/WindowsNT4Updates-Fixes/V1.1.1?style=plastic&label=Commits" alt="Commits since release"></a>
  <a href="https://github.com/InstallingEverything/WindowsNT4Updates-Fixes/releases/tag/V1.1.1"><img src="https://img.shields.io/github/v/release/InstallingEverything/WindowsNT4Updates-Fixes?display_name=release&style=plastic&label=Release" alt="Latest release"></a>
  <a href="https://github.com/InstallingEverything/WindowsNT4Updates-Fixes/releases"><img src="https://img.shields.io/github/downloads/InstallingEverything/WindowsNT4Updates-Fixes/total?style=plastic&label=Downloads" alt="Total downloads"></a>
</p>

> Maintainer note: the Commits/Release badges reference tag `V1.1.1` directly — bump it to the new
> tag (and the compare link) when publishing a new release.

## License & Disclaimer

This project's own content — documentation, ISO menu/scripts, and curation — is licensed under the
[MIT License](LICENSE).

The service packs, hotfixes, drivers, and application installers bundled on the release ISOs are
the property of Microsoft Corporation (and, for individual drivers, their respective vendors) and
are redistributed here unmodified, for archival and VM-compatibility purposes only. This project
is not affiliated with, endorsed by, or sponsored by Microsoft. All trademarks belong to their
respective owners. These files are provided "as is," with no warranty of any kind — use at your
own risk, and always test in a disposable VM or snapshot first.

If you are a rights holder and have concerns about any file distributed here, please open an issue.

## Contributing

Want to submit a new hotfix, driver, or app? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

*Compiled and maintained by [Installing Everything](https://github.com/InstallingEverything).*
