# Troubleshooting — PhotoStudio V9 (RC3 Acceptance Preview)

## Worker or Android Cannot Find Controller
1. Confirm both devices are on the same Wi-Fi / LAN subnet (or connected over Tailscale).
2. Allow TCP port `8767` (or your configured controller port) in the controller PC's firewall.
3. Enter the controller's `IP:Port` manually in the Worker or Android pairing screen.

## Ubuntu Offline Installer Refuses Host OS
Each Ubuntu offline bundle checks `/etc/os-release` and `python3` ABI to prevent mixing incompatible system packages. Download the exact bundle matching your Ubuntu version (`22.04`, `24.04`, or `26.04`).

## AppImage Won't Launch on Ubuntu 22.04 / 24.04
Ensure FUSE2 is installed (`sudo apt install libfuse2` on Ubuntu 22.04, `sudo apt install libfuse2t64` on Ubuntu 24.04) or run with `--appimage-extract-and-run`.

## Android Debug-Signed Upgrade Notice
Because this acceptance preview is debug-signed (`com.photostudio.gallery.v9test`), uninstall any previous debug build signed with a different key before installing. Original photos in `DCIM/` and `Pictures/` are never deleted.
