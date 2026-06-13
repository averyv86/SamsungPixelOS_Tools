# SamsungPixelOS Tools for Galaxy Tab A9 (SM-X110)

This repository contains consolidated, tested flashing images and tools to install a Pixel/Chrome-styled custom ROM on the Samsung Galaxy Tab A9 (Wi-Fi variant, SM-X110 / gta9wifi).

## ⚠️ Warning
Flashing custom firmware involves risks. Ensure your bootloader is unlocked and you have backed up important data. Use these tools at your own risk.

## 📦 Included Files
The following files are available in the [Releases](https://github.com/averyv86/SamsungPixelOS_Tools/releases) section:

1.  **`recovery_orangefox_fixed.tar`**: Patched OrangeFox Recovery with working touchscreen drivers for the SM-X110.
2.  **`vbmeta_disabler.tar`**: Custom VBMeta image to disable Samsung's Verified Boot (AVB) and stop bootloops.
3.  **`system_pixel_chrome.img`**: The Project Elixir (Android 14) GSI system image.
4.  **`system_pixel_chrome.tar`**: Odin-flashable version of the system image.
5.  **`vbmeta_system.img`**: Additional security disabler for the system partition.

---

## 🚀 Flashing Instructions

### 1. Prerequisites
- **Odin3** installed on your PC.
- **Samsung USB Drivers** installed.
- **Bootloader Unlocked** on your tablet.

### 2. Install Recovery
1.  Put the tablet into **Download Mode** (Hold Vol Up + Vol Down while plugging in USB).
2.  Open **Odin**, click **AP**, and select `recovery_orangefox_fixed.tar`.
3.  Uncheck "Auto Reboot" in Odin options and click **Start**.
4.  Once finished, force the tablet to restart by holding **Power + Vol Down**, then immediately switch to **Power + Vol Up** to enter OrangeFox.

### 3. Bypass Security & Format
1.  Inside OrangeFox, go to **Wipe** -> **Format Data** -> type `yes`.
2.  Go back to the PC and flash `vbmeta_disabler.tar` using Odin's **USERDATA** slot (or flash the `.img` inside OrangeFox to the VBMeta partition).

### 4. Install the System
1.  Flash `system_pixel_chrome.img` via **Fastbootd** or directly inside OrangeFox.
2.  Reboot to System.

---

## 🛠 Build Info
- **Base ROM:** Project Elixir (Android 14)
- **Kernel:** Stock Samsung 5.10.x (Ported to Recovery)
- **Platform:** MediaTek MT6789 (Helio G99)
- **Maintainer:** Avery (Assisted by AI)

---

## Credits
- OrangeFox Recovery Project
- Project Elixir Team
- Samsung for the stock kernel sources
