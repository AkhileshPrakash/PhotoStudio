# Installation Guide — PhotoStudio V9 (RC3 Acceptance Preview)

You do **not** need to clone this repository, install Python, or install Node.js. Download only the installer for your device from [GitHub Releases](https://github.com/AkhileshPrakash/PhotoStudio/releases/tag/v9.0.0-rc3-preview).

## 1. Verify Download Checksum (Recommended)
Compare your downloaded file against `SHA256SUMS.txt`:
- **Linux:** `sha256sum <downloaded-file>`
- **Windows PowerShell:** `Get-FileHash <downloaded-file> -Algorithm SHA256`

## 2. Ubuntu Main Controller PC
Choose the package matching your exact Ubuntu version (`22.04`, `24.04`, or `26.04` x64):
- **Option A — AppImage (Ubuntu 22.04 or 24.04):**
  ```bash
  chmod +x PhotoStudio-V9-RC3-Controller-ubuntu*.AppImage
  ./PhotoStudio-V9-RC3-Controller-ubuntu*.AppImage
  ```
- **Option B — Offline Bundle (Ubuntu 22.04, 24.04, or 26.04):**
  ```bash
  tar -xzf PhotoStudio-V9-Ubuntu-*-Offline-x64.tar.gz
  cd controller-offline
  ./install-offline.sh          # or: ./install-offline.sh --user
  ```
Launch **PhotoStudio V9 RC3 (Acceptance Preview)** from your Ubuntu application menu and choose your storage folder in the first-launch setup wizard.

## 3. Ubuntu Secondary Worker PC
Extract `PhotoStudio-V9-Ubuntu-*-Offline-x64.tar.gz` for your Ubuntu version, enter `worker-offline/`, and run `./install-offline.sh` (or `--user`). Launch **PhotoStudio Worker V9 RC3**, click **Discover** (or enter your Controller's `IP:Port`), and confirm the pairing code.

## 4. Windows 10 / 11 Worker Laptop (No Python Required)
- **Installer:** Download `PhotoStudio-V9-Worker-Standalone-Setup-x64.exe`, run the setup wizard, and open **PhotoStudio Worker** from the Start Menu or Desktop.
- **Portable:** Extract `PhotoStudio-V9-Worker-Standalone-Portable-x64.zip` and run `PhotoStudioWorker.exe`.

## 5. Android Phone (Android 9+)
- **Most modern 64-bit phones:** Download `PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk` (`109 MB`).
- **Older 32-bit ARM phones:** Download `armeabi-v7a.apk` (`106 MB`).
- **Universal fallback:** Download `universal.apk` (`144 MB`).
- Tap the APK to install. It uses the isolated package ID `com.photostudio.gallery.v9test` and will not overwrite existing data. Open the app, grant media permissions, and scan the pairing QR code from your Controller's **Devices** tab.
