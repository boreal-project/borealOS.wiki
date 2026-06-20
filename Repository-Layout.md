This document describes the structure and philosophy of the BorealOS project.

BorealOS is a lightweight, aesthetics-focused Debian-based Linux distribution using **OpenRC** as the init system.

## Top-level Directories (dev branch)

```text
borealOS/
├── packages/                # Custom or patched packages maintained by the team
├── .assets/                 # Logos, wallpapers, banners, screenshots, branding
├── tools/                   # Development and maintenance scripts
├── src/                     # Core source code (in-house tools)
├── .github/                 # GitHub workflows, issue templates
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── ...
```

### Detailed Breakdown

| Directory          | Purpose                                                              | Status          |
|--------------------|----------------------------------------------------------------------|-----------------|
| **packages/**      | BorealOS-specific or modified Debian packages                        | Placeholder     |
| **.assets/**       | All visual assets (wallpapers, logos, etc.)                          | Active          |
| **tools/**         | Helper scripts for building, testing, and releasing                  | Active          |
| **src/**           | Source code for BorealOS-specific tools                              | Active          |
| **.github/**       | CI/CD workflows and contribution templates                           | Active          |

## Key Philosophy

- Clean separation of concerns
- Strong emphasis on documentation
- Minimal vendoring
- OpenRC-first design
- Multiple desktop options (KDE Plasma, XFCE, Niri, TaigaWM)
- Community-driven and aesthetics-focused

---

**Last updated:**

For the most up-to-date structure, always refer to the [dev branch](https://github.com/DamianDaniel/borealOS/tree/dev).
