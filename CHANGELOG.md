# Changelog

## v9.0.0-rc3-preview (PhotoStudio V9 — RC3 Acceptance Preview)
- Native Windows x64 standalone worker installer (`PhotoStudio-V9-Worker-Standalone-Setup-x64.exe`) and portable ZIP (`PhotoStudio-V9-Worker-Standalone-Portable-x64.zip`) with bundled Python 3.12 runtime and YuNet/SFace ONNX models (no separate Python install required).
- Distro-specific Ubuntu 22.04 (`jammy`), 24.04 (`noble`), and 26.04 (`resolute`) offline Controller & Worker bundles with `/etc/os-release` and Python ABI guards.
- Ubuntu 22.04 and 24.04 x64 Controller AppImages.
- Android ABI-split (`arm64-v8a`, `armeabi-v7a`, `x86_64`) and `universal` APKs using isolated `com.photostudio.gallery.v9test` package identity.
- Hardened TLS certificate pinning, worker resource enforcement, canonical sync folder mapping, and AI result integrity checks.
- AutoPilot remains disabled by default.
