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
2. Sign in to Windows with the account that will use the till, then run the setup file
   (ModPOS is installed for that Windows user only).
   No administrator rights and no Python are needed.
   - If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
3. Keep **Create a desktop shortcut** ticked and click **Install**.
4. Start ModPOS from the desktop or the Start menu.

## Updates

Each time ModPOS starts, it checks this repository's latest release on GitHub. If a newer
version is available, it asks before installing it. Products, sales, settings and backups
are **always kept**: they are stored separately in `%LOCALAPPDATA%\ModPOS` and are never
replaced by an update or removed by uninstalling.

**Already using ModPOS?** You don't need to reinstall. Close ModPOS, start it again from its
shortcut while connected to the internet, and answer **Yes** to the update.

## Requirements

- Windows 10 or 11 (64-bit).
- An internet connection is needed only for updates. Selling works fully offline.
- Optional (from version 1.2.0): a 58 mm ESC/POS receipt printer with its Windows driver installed.
  Choose it in **Settings → Receipt printer**. Nothing is printed until a printer is chosen.

## Privacy

- **Update check:** the only network request ModPOS makes. It asks GitHub
  (`api.github.com`) for the latest release number and sends no business or personal data.
  As with any website, GitHub sees the computer's IP address.
- **Installation ID** (versions after 1.0.0): on first launch ModPOS creates a random ID so
  support can tell installations apart. It's stored **only on this computer** in
  `%LOCALAPPDATA%\ModPOS\config\installation.json`, together with the ModPOS version,
  the computer name and the last launch date. It is **never sent anywhere**.

## Support

When asking for help, give the **Installation ID** and the version shown in
**Settings → About**.
