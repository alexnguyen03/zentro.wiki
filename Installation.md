# Installation

Zentro is a standalone desktop application. No server, no account, no internet required to use it.

## System Requirements

| Platform | Minimum OS | Architecture |
|----------|-----------|--------------|
| Windows  | Windows 10 (build 19041+) | x64 |
| macOS    | macOS 11 (Big Sur) | x64, Apple Silicon |
| Linux    | Ubuntu 20.04 / Debian 11 or equivalent | x64 |

## Download

1. Go to the [Zentro GitHub Releases page](https://github.com/AlexNguyen/zentro/releases).
2. Find the latest release tagged `vX.Y.Z`.
3. Download the correct installer for your platform:

| Platform | File to download |
|----------|-----------------|
| Windows  | `Zentro-Setup-x.y.z.exe` |
| macOS    | `Zentro-x.y.z.dmg` |
| Linux    | `Zentro-x.y.z.AppImage` or `zentro_x.y.z_amd64.deb` |

## Installing

### Windows

1. Run `Zentro-Setup-x.y.z.exe`.
2. Follow the installer wizard. No admin rights are required for a per-user install.
3. Launch Zentro from the Start Menu or the desktop shortcut.

### macOS

1. Open `Zentro-x.y.z.dmg`.
2. Drag **Zentro** to the **Applications** folder.
3. On first launch, right-click the app icon and choose **Open** to bypass the Gatekeeper warning (required once because the app is not distributed through the Mac App Store).

### Linux

**AppImage:**
```bash
chmod +x Zentro-x.y.z.AppImage
./Zentro-x.y.z.AppImage
```

**.deb package:**
```bash
sudo dpkg -i zentro_x.y.z_amd64.deb
```

## First Launch

On first launch Zentro:

- Creates its configuration directory (`%APPDATA%\zentro` on Windows, `~/.config/zentro` on Linux/macOS).
- Opens the **Project Hub** — you will not be connected to any database yet.

No additional drivers or plugins need to be installed. Zentro bundles all four database drivers (PostgreSQL, MySQL, SQL Server, SQLite) out of the box.

## Updating

Zentro checks for updates automatically. When an update is available, a notification appears in the toolbar. Click it to see the changelog and download the new version. You can also check manually via the app menu → **Check for Updates**.
