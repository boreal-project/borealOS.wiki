This guide explains how to build your own **BorealOS** ISO from source.

> **Note**: Building requires a **Debian or Debian-based** system and python3-pil package installed(Debian 12+ recommended).

## Prerequisites

- At least 50GB of free disk space
- `git`, `sudo`, and basic build tools
- Internet connection (for fetching packages)

## Build Steps

1. **Clone the repository** (use the dev branch for latest changes):

```bash
git clone https://github.com/DamianDaniel/borealOS.git
cd borealOS
git checkout dev
```

2. **Go to the installer directory**:

```bash
cd src/installer
```

3. **Run the build script**:

```bash
./build-iso.sh
```

During the build process, you will be prompted to choose:
- Your preferred **Shell** (`sh` or `fish`)
- Your preferred **Desktop Environment / Window Manager** (KDE Plasma, XFCE, Niri, TaigaWM, etc.)
- **Keyboard layout**

4. **Wait for the build to complete**

The script will handle everything else (live-build, package installation, configuration, etc.).

## Output

Once the build finishes successfully, you will find the ISO here:

```
borealOS/src/installer/borealOS.iso
```

## Next Steps

- Verify the ISO with `sha256sum`
- Follow the [Installation Guide](https://github.com/DamianDaniel/borealOS/wiki/Installation) to create bootable media and install

## Troubleshooting

- Make sure you have enough disk space and RAM
- Run with `bash -x ./build-iso.sh` if you need debug output
- Check the [Repository Layout](https://github.com/DamianDaniel/borealOS/wiki/Repository-Layout) for more details on the build system
