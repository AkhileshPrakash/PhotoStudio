<div align="center">
  <img src="assets/photostudio-logo.svg" alt="PhotoStudio Logo" width="96" />
  <h1>PhotoStudio</h1>
  <p><strong>Your memories. Your devices. Your control.</strong></p>
  <p>A self-hosted, AI-powered photo management platform designed for personal photo libraries, local processing and connected devices.</p>

  <p>
    <img src="https://img.shields.io/badge/release-v9.0.0--rc3--preview-0284c7?style=flat-square" alt="Release v9.0.0-rc3-preview" />
    <img src="https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04%20%7C%2026.04-8b5cf6?style=flat-square" alt="Ubuntu Support" />
    <img src="https://img.shields.io/badge/Windows%20Worker-10%20%2F%2011%20x64-0ea5e9?style=flat-square" alt="Windows Worker Support" />
    <img src="https://img.shields.io/badge/Android-9%2B%20Preview-22c55e?style=flat-square" alt="Android Support" />
    <img src="https://img.shields.io/badge/status-RC3%20Acceptance%20Preview-f59e0b?style=flat-square" alt="Acceptance Preview" />
  </p>

  <p>
    <a href="#overview">Overview</a> •
    <a href="#features">Features</a> •
    <a href="#screenshots">Screenshots</a> •
    <a href="#architecture">Architecture</a> •
    <a href="#downloads">Downloads</a> •
    <a href="#installation">Installation</a> •
    <a href="#privacy">Privacy</a> •
    <a href="#faq">FAQ</a>
  </p>

  <img src="assets/photostudio-banner.webp" alt="PhotoStudio Hero Banner" width="100%" />
</div>

---

<a id="overview"></a>
## Overview

PhotoStudio is built for individuals and households who want modern photo organization and local AI face grouping without handing their personal photo library to third-party cloud storage providers.

- **Personal Photo Library Management:** Browse photos and videos, create albums, inspect folders, and manage thumbnails from a single desktop interface.
- **Local AI Processing:** Run OpenCV **YuNet** face detection and **SFace** face recognition locally on CPU without external AI APIs.
- **Photo Organization:** Organize media into albums, favorites, timeline views, and manual people workspaces.
- **Multi-Device Connectivity:** Connect secondary Ubuntu or Windows computers as processing workers and pair Android devices over LAN or Tailscale.
- **Distributed Worker Processing:** Offload heavy face-recognition batches from your primary PC to spare laptops on your network.
- **User-Controlled Storage:** Choose where your photos, thumbnails, and SQLite database live—on an internal SSD, secondary HDD, or external drive.

---

## Why PhotoStudio?

- **Use Existing Computers as Workers:** Put spare Windows or Ubuntu laptops to work processing face-detection tasks using configurable CPU and memory limits.
- **Keep Photographs on Your Own Storage:** Media never needs to leave your drives or home network.
- **Reduce Cloud Dependence:** Eliminate recurring cloud storage fees and vendor lock-in for your photo archive.
- **One Central Controller:** Manage albums, face-review approvals, connected devices, and sync rules from one Ubuntu Controller.
- **Cross-Device Companion Access:** Browse synced folders and pair your Android phone securely using QR codes and pinned TLS certificates.

---

<a id="features"></a>
## Feature Highlights

- **Smart Photo Gallery:** Timeline, photos/videos filters, search bar, and folder browsing.
- **Albums & Photo Organization:** Create and manage albums, favorites, duplicates view, and trash recovery.
- **Local AI Face Detection & Grouping:** YuNet + SFace pipeline with manual-only identity confirmation (zero silent auto-merging). *Note: Real-world identity accuracy remains subject to physical-device acceptance testing.*
- **Thumbnail Generation & Media Health:** Local thumbnail caching and FFmpeg remux/integrity queue.
- **Distributed Processing & Worker Management:** Atomic job leasing, Ed25519-verified worker packages, and `Eco` / `Balanced` / `Performance` / `Custom` CPU & RAM resource profiles. *Note: Physical Windows hardware testing is pending.*
- **Android Connectivity & Device Pairing:** QR-assisted pairing, rule-based folder synchronization, and pinned HTTPS communication. *Note: Android builds are currently debug-signed (`com.photostudio.gallery.v9test`) in acceptance preview.*
- **Local Storage & Background Task Management:** User-selectable storage paths and persistent task scheduling with **AutoPilot disabled** by default.
- **Privacy & Security Controls:** Redirect rejection on pinned worker requests, atomic batch validation on AI results, and private/hidden/trash exclusions in sync rules.

---

<a id="screenshots"></a>
## Screenshots

All desktop screenshots below were captured directly from the isolated PhotoStudio V9 WebKitGTK interface (using synthetic/demo data with zero personal photos).

### Smart Photo Gallery
<img src="assets/screenshots/01-smart-gallery.webp" alt="PhotoStudio Smart Gallery" width="100%" />
<p><em>Main desktop workspace with library navigation, timeline/filter controls, and preview banner.</em></p>

| AI People Workspace | Albums & Organization | Device & Worker Management |
| :---: | :---: | :---: |
| <img src="assets/screenshots/02-ai-people.webp" alt="AI People Workspace" width="100%" /> | <img src="assets/screenshots/03-photo-organization.webp" alt="Albums and Organization" width="100%" /> | <img src="assets/screenshots/04-device-management.webp" alt="Device Management" width="100%" /> |
| *Manual-only People grouping & filters* | *Album creation & media organization* | *Controller & distributed worker fleet* |

> **Android Screenshot Status:** An Android mobile screenshot (`05-android-experience.webp`) is not included because no physical Android device or emulator AVD was attached to the build host during capture.

---

<a id="architecture"></a>
## How PhotoStudio Works

<div align="center">
  <img src="assets/photostudio-architecture.svg" alt="PhotoStudio Architecture Diagram" width="100%" />
</div>

1. **Photo Library & User Storage:** Your original photos, thumbnails, and SQLite database reside on storage you choose.
2. **Ubuntu Controller:** Serves the desktop UI, manages albums/people metadata, issues time-bounded task leases, and enforces TLS pinning & pairing.
3. **Ubuntu & Windows Workers:** Pull leased AI tasks over pinned HTTPS, run YuNet/SFace locally on CPU within configured resource limits, and return validated results.
4. **Android Mobile Application:** Pairs via QR/LAN, displays your mobile gallery, and synchronizes authorized folders according to your rules.

---

## Platform Feature Comparison

| Feature | Ubuntu Controller | Ubuntu Worker | Windows Worker | Android App |
|---|---|---|---|---|
| **Gallery & Album Management** | Supported | Not applicable | Not applicable | Preview |
| **SQLite Library & Storage Authority** | Supported | Not applicable | Not applicable | Not applicable |
| **Local YuNet + SFace AI Inference** | Supported | Supported | Supported (Preview) | Planned |
| **CPU & RAM Resource Profiles** | Supported | Supported | Partial (OS job limits unverified on physical hardware) | Not applicable |
| **LAN / Tailscale Pinned TLS Pairing** | Supported | Supported | Supported (Preview) | Preview |
| **Rule-Based Folder Sync** | Supported | Not applicable | Not applicable | Preview |
| **Standalone Zero-Python Package** | Offline `.tar.gz` / AppImage | Offline `.tar.gz` | Supported (PyInstaller + NSIS) | Standalone APK |

---

<a id="downloads"></a>
## Download PhotoStudio

All official installers for **PhotoStudio V9 — RC3 Acceptance Preview** are hosted on [GitHub Releases (`v9.0.0-rc3-preview`)](https://github.com/AkhileshPrakash/PhotoStudio/releases/tag/v9.0.0-rc3-preview). You do **not** need to clone this repository.

### Controllers (Main Ubuntu PC)

| Target OS | Format | Size | Download |
|---|---|---|---|
| **Ubuntu 26.04 x64** | Offline Controller & Worker Bundle | 215 MB | [`PhotoStudio-V9-Ubuntu-26.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-26.04-Offline-x64.tar.gz) |
| **Ubuntu 24.04 x64** | Controller AppImage | 234 MB | [`PhotoStudio-V9-RC3-Controller-ubuntu24.04-x86_64.AppImage`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-RC3-Controller-ubuntu24.04-x86_64.AppImage) |
| **Ubuntu 24.04 x64** | Offline Controller & Worker Bundle | 200 MB | [`PhotoStudio-V9-Ubuntu-24.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-24.04-Offline-x64.tar.gz) |
| **Ubuntu 22.04 x64** | Controller AppImage | 235 MB | [`PhotoStudio-V9-RC3-Controller-ubuntu22.04-x86_64.AppImage`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-RC3-Controller-ubuntu22.04-x86_64.AppImage) |
| **Ubuntu 22.04 x64** | Offline Controller & Worker Bundle | 195 MB | [`PhotoStudio-V9-Ubuntu-22.04-Offline-x64.tar.gz`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Ubuntu-22.04-Offline-x64.tar.gz) |

### Processing Workers (Secondary Windows & Ubuntu PCs)

| Target OS | Format | Size | Download |
|---|---|---|---|
| **Windows 10 / 11 x64** | Standalone Setup Installer (No Python needed) | 128 MB | [`PhotoStudio-V9-Worker-Standalone-Setup-x64.exe`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Worker-Standalone-Setup-x64.exe) |
| **Windows 10 / 11 x64** | Standalone Portable ZIP (No Python needed) | 131 MB | [`PhotoStudio-V9-Worker-Standalone-Portable-x64.zip`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-V9-Worker-Standalone-Portable-x64.zip) |
| **Ubuntu 22.04 / 24.04 / 26.04 x64** | Included in Offline Bundles (`worker-offline/`) | — | Use matching Ubuntu Offline Bundle above |

### Android Mobile App (`com.photostudio.gallery.v9test`)

| CPU Architecture | Size | Download |
|---|---|---|
| **ARM64 (`arm64-v8a`, Recommended)** | 109 MB | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk) |
| **ARM32 (`armeabi-v7a`)** | 106 MB | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-armeabi-v7a.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-armeabi-v7a.apk) |
| **x86_64** | 109 MB | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-x86_64.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-x86_64.apk) |
| **Universal Fallback** | 144 MB | [`PhotoStudio-v0.2.0-rc3-acceptance-preview-universal.apk`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/PhotoStudio-v0.2.0-rc3-acceptance-preview-universal.apk) |

- **Verify Downloads:** [`SHA256SUMS.txt`](https://github.com/AkhileshPrakash/PhotoStudio/releases/download/v9.0.0-rc3-preview/SHA256SUMS.txt) (`1.3 KB`)

---

<a id="installation"></a>
## Quick Installation

1. **Ubuntu Controller / Worker:** Download the `.tar.gz` matching your exact Ubuntu version (`22.04`, `24.04`, or `26.04`), extract it, and run `./install-offline.sh` inside `controller-offline/` or `worker-offline/` (or run the `.AppImage` on Ubuntu 22.04 / 24.04).
2. **Windows Worker:** Download `PhotoStudio-V9-Worker-Standalone-Setup-x64.exe`, run the graphical installer, and open **PhotoStudio Worker** from the Start Menu.
3. **Android:** Install `PhotoStudio-v0.2.0-rc3-acceptance-preview-arm64-v8a.apk` and scan your Controller's pairing QR code.

See [INSTALLATION.md](INSTALLATION.md) for complete step-by-step instructions.

---

## Hardware Requirements

- **CPU:** 64-bit `x86_64` processor (CPU-only operation; no dedicated GPU required; tested target: Intel Core i3 10th Gen).
- **RAM:** 8 GB RAM recommended (workers support configurable `Eco`, `Balanced`, `Performance`, and `Custom` limits).
- **Storage:** ~2 GB free disk space for application runtime/models plus space for your photo library and thumbnail cache.

---

<a id="privacy"></a>
## Privacy & Data Ownership

- Photos, thumbnails, SQLite databases, and face embeddings stay on storage you control.
- Workers and Android clients verify pinned controller TLS certificates and reject unexpected HTTPS-to-HTTP or cross-origin redirects.
- **AutoPilot is disabled** by default.

---

## Current Release Status (`PhotoStudio V9 RC3 — Acceptance Preview`)

- **Native Builds Available:** Windows x64 standalone `.exe`/`.zip` and Ubuntu 22.04 / 24.04 / 26.04 x64 bundles/AppImages are available.
- **Android Packaging:** APKs are **debug-signed** (`com.photostudio.gallery.v9test`) and were built locally after the Android cloud CI job failed on runner SDK setup.
- **Pending Verification Gates:** Physical-device acceptance across the 19-checkpoint hardware checklist and independent security reviews (`CODEX-003`–`CODEX-015` and 25 `B603` entries) remain pending.
- **Important:** Always maintain independent backups of your important photographs.

---

<a id="faq"></a>
## Frequently Asked Questions

- **What is a controller?** The main Ubuntu desktop application that stores your library index, albums, and people data and coordinates connected devices.
- **What is a worker?** A lightweight companion app running on Ubuntu or Windows that processes AI face-detection tasks for your controller.
- **Do I need a GPU?** No. PhotoStudio runs YuNet and SFace inference on standard CPUs.
- **Do I need to install Python?** No for Windows standalone installers (`Setup.exe` / `Portable.zip`) or Ubuntu AppImages; Ubuntu offline bundles also include an isolated Python wheelhouse.
- **Can I use multiple computers?** Yes. You can pair multiple Ubuntu or Windows workers to one controller.
- **Can I use my existing photo storage?** Yes. You choose your storage directory during first-launch setup.
- **Which Android APK should I download?** Most modern phones use `arm64-v8a.apk`. If unsure, use `universal.apk`.
- **How do I pair devices?** Open **Devices** in the controller to view the pairing code/QR code, then discover your controller on LAN (or enter `IP:Port` manually) from the worker or Android app.
- **Can I use PhotoStudio without cloud photo storage?** Yes. PhotoStudio is designed for local-first storage on your own drives.
- **How do I back up my application configuration?** Back up your controller's `database/photostudio.db` and `config/` directory before upgrading.

---

## Documentation & Support

- [Installation Guide](INSTALLATION.md)
- [Troubleshooting Guide](TROUBLESHOOTING.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE) & [Third-Party Licenses](THIRD_PARTY_LICENSES.md)
- [GitHub Releases](https://github.com/AkhileshPrakash/PhotoStudio/releases)
