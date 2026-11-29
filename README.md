# ModPOS — Downloads

This repository contains **no source code**. It only publishes ModPOS releases.

➡ **Download from the [Releases page](https://github.com/Elie-Z/ModPOS-releases/releases/latest)**
(under **Assets** of the latest release).

## Which file do I need?

| File | Who needs it |
|---|---|
| **`ModPOS-Setup-<version>.exe`** | ✅ **This is the only file you need to install ModPOS.** |
| `ModPOS-app-<version>.zip` | ❌ Don't download — used automatically by ModPOS to update itself. |
| `ModPOS-app-<version>.zip.sha256` | ❌ Don't download — checksum used to verify updates. |
| Source code (zip / tar.gz) | ❌ Added automatically by GitHub; contains only this README. |

## Installing

1. Download **`ModPOS-Setup-<version>.exe`** from the latest release.
2. Log in to Windows as the user who will use the till, then run the setup file.
   No administrator rights and no Python are needed.
   - If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
3. Keep **Create a desktop shortcut** ticked and click **Install**.
4. Start ModPOS from the desktop or the Start menu.

## Updates

ModPOS checks this page every time it starts. When a new version is available it asks
before installing it. Products, sales, settings and backups are **always kept**:
they are stored separately in `%LOCALAPPDATA%\ModPOS` and are never replaced by an update
or removed by uninstalling.

Requirements: Windows 10 or 11 (64-bit). An internet connection is only needed for updates.
