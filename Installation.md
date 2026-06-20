# Installation Guide

Welcome! Installing **BorealOS** is designed to be straightforward.

## Download BorealOS

BorealOS provides **pre-configured ISOs** for different Desktop Environments / Window Managers and Shells.

### Recommended Way: Use the Official ISO Selector

Visit the **[BorealOS ISO Downloader](https://borealos.org/download)** (or wherever your future website will be hosted).

On the website you can:
- Choose your preferred **Desktop Environment / Window Manager**:
  - KDE Plasma
  - XFCE
  - Niri
  - TaigaWM
- Choose your preferred **Shell**:
  - `sh` (default, lightweight)
  - `fish` (user-friendly, with completions)
- The site will generate and let you download the exact ISO matching your choices.

> **Tip**: Start with **XFCE + sh** if you want the lightest experience.

## Alternative: Manual Download (when available)

When direct links are published, they will appear here and on the [Releases page](https://github.com/DamianDaniel/borealOS/releases).

## Verify the Download (Strongly Recommended)

After downloading the ISO:

```shell
# Example for SHA256 verification
sha256sum borealOS-*.iso
```

Compare the output with the checksums provided on the download page.

## Creating Bootable Media

### On Linux / macOS

```shell
sudo dd if=borealOS-*.iso of=/dev/sdX bs=4M status=progress && sync
```

Replace `/dev/sdX` with your USB device (use `lsblk` to identify it).

### On Windows

Use **Rufus**, **balenaEtcher**, or **Ventoy**.

## Booting the ISO

1. Insert the USB drive and reboot your computer.
2. Enter your BIOS/UEFI boot menu (usually F12, F10, or Esc).
3. Select the USB drive.
4. At the bootloader, choose **"BorealOS Live"**.

You will boot into the live environment and will be able to choose between GUI and TTY.

## Installing to Disk

1. Launch the **(Calamares) Installer** (`GUI:` Calamares should be available on desktop `TTY:` Our terminal installer should start automatically).
2. Follow the guided steps:
   - Select your language and region
   - Choose partitioning (Erase disk or Manual)
   - Set username, password, and hostname
3. The installer will copy the system and apply your chosen desktop + shell configuration using OpenRC.

## Post-Installation

After rebooting into the installed system:
- Configure OpenRC services as needed.

## Troubleshooting

See the dedicated [Troubleshooting](https://github.com/DamianDaniel/borealOS/wiki/Troubleshooting) page.