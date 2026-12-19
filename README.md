<p align="center">
  <img src="assets/photostudio-logo.svg" alt="PhotoStudio V9 Logo" width="112" />
</p>

<h1 align="center">PhotoStudio V9</h1>
<p align="center">
  <strong>Local-first AI photo &amp; video manager with distributed Ubuntu/Windows workers and Android companion sync.</strong><br/>
  <em>Current Release: PhotoStudio V9 — RC3 Acceptance Preview (<code>v9.0.0-rc3-preview</code>)</em>
</p>

---

![PhotoStudio V9 Preview](assets/screenshots/photostudio-v9-preview.png)

## Downloads (`v9.0.0-rc3-preview`)

> You do **not** need to clone this repository, install Python, or install Node.js. Download only the installer for your device:

| Platform | Package | Download Link | Notes |
|---|---|---|---|
| **Windows 10 / 11 x64** | Standalone Worker Installer | [`PhotoStudio-V9-Worker-Standalone-Setup-x64.exe`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Worker-Standalone-Setup-x64.exe) | 128 MB — Bundled Python 3.12 + AI models |
| **Windows 10 / 11 x64** | Standalone Portable ZIP | [`PhotoStudio-V9-Worker-Standalone-Portable-x64.zip`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Worker-Standalone-Portable-x64.zip) | 131 MB — Extract & run `PhotoStudioWorker.exe` |
| **Ubuntu 26.04 x64** | Offline Controller & Worker | [`PhotoStudio-V9-Ubuntu-26.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-26.04-Offline-x64.tar.gz) | 215 MB — `resolute` `.deb`s + Python 3.14 wheels |
| **Ubuntu 24.04 x64** | Controller AppImage | [`PhotoStudio-V9-RC3-Controller-ubuntu24.04-x86_64.AppImage`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-RC3-Controller-ubuntu24.04-x86_64.AppImage) | 234 MB — Single-file portable app |
| **Ubuntu 24.04 x64** | Offline Controller & Worker | [`PhotoStudio-V9-Ubuntu-24.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-24.04-Offline-x86_64.tar.gz) | 200 MB — `noble` `.deb`s + Python 3.12 wheels |
| **Ubuntu 22.04 x64** | Controller AppImage | [`PhotoStudio-V9-RC3-Controller-ubuntu22.04-x86_64.AppImage`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-RC3-Controller-ubuntu22.04-x86_64.AppImage) | 235 MB — Single-file portable app |
| **Ubuntu 22.04 x64** | Offline Controller & Worker | [`PhotoStudio-V9-Ubuntu-22.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-22.04-Offline-x64.tar.gz) | 195 MB — `jammy` `.deb`s + Python 3.10 wheels |
| **Android 9+ (ARM64)** | Recommended Phone APK | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk) | 109 MB — Isolated `com.photostudio.gallery.v9test` |
| **Android 9+ (ARM32)** | 32-bit ARM Phone APK | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-armeabi-v7a.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-armeabi-v7a.apk) | 106 MB |
| **Android 9+ (x86_64)** | Emulator / x86_64 APK | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-x86_64.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-x86_64.apk) | 109 MB |
| **Android 9+ (All CPUs)** | Universal Fallback APK | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-universal.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-universal.apk) | 144 MB |
| **Checksums** | SHA-256 Verification | [`SHA256SUMS.txt`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/SHA256SUMS.txt) | Verify all release downloads |

---

## Key Features
- **Local-First Gallery & Albums:** Browse photos/videos, organize albums, search/filter, and manage thumbnails locally with zero external cloud uploads.
- **Distributed AI Face Grouping:** OpenCV **YuNet** face detection + **SFace** face recognition running on CPU with configurable worker profiles (`Eco`, `Balanced`, `Performance`, `Custom`).
- **Controller vs. Worker Architecture:**
  - **Controller (Ubuntu):** Holds your photo index, SQLite database, albums, and web/desktop interface.
  - **Worker (Windows or Ubuntu):** Connects securely to the Controller over LAN/Tailscale to process face-detection/embedding tasks using spare CPU/RAM.
- **Android Companion Sync:** View your gallery and sync selected folders using rule-based synchronization with pinned TLS verification.

## Minimum System Requirements
- **Desktop / Worker:** 64-bit x86_64 CPU (no dedicated GPU required), 8 GB RAM, 2 GB free disk space + photo storage.
- **Android:** Android 9.0 (API 28) or newer.

## Quick Setup & Device Pairing
1. Install and launch **PhotoStudio Controller** on your main Ubuntu PC and pick your storage location.
2. Open **Devices** in the Controller to view your pairing code / QR code.
3. Install **PhotoStudio Worker** (Windows or Ubuntu) or the **Android APK**, discover your Controller on LAN (or enter `IP:Port` manually), and confirm pairing.
4. See [INSTALLATION.md](INSTALLATION.md) and [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for full instructions.

## Privacy & Known Limitations
- **Privacy:** All photos, databases, and AI face embeddings remain on your own devices. AutoPilot is disabled.
- **Acceptance Preview Status:** Android APKs are debug-signed (`com.photostudio.gallery.v9test`) and built locally after the Android cloud CI runner failed on SDK setup. Clean physical-device acceptance testing across Ubuntu 22.04/24.04, Windows 10/11, and Android hardware remains pending.
- **Licenses:** See [LICENSE](LICENSE) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
