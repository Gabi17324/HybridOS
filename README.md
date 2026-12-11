<div align="center">

# HybridOS 3.0

**A next-generation hybrid operating system engineered from scratch — combining macOS 27 Liquid Glass aesthetics, Windows 12 desktop ergonomics, native Recovery tools, and built-in `.exe` application compatibility.**

[![Status](https://shields.io)](https://github.io)
[![Build](https://shields.io)](https://github.com)
[![Architecture](https://shields.io)](https://github.com)
[![UI Engine](https://shields.io)](https://github.io)
[![Live Preview](https://shields.io)](https://github.io)

[**🌐 Live Project Showcase**](https://github.io) • [**📖 Overview**](#-overview) • [**🏗️ Architecture**](#%EF%B8%8F-system-architecture) • [**📊 Development Status**](#-current-development-status) • [**⌨️ Controls & Shortcuts**](#%EF%B8%8F-desktop-controls--shortcuts) • [**🗺️ Roadmap**](#%EF%B8%8F-roadmap)

</div>

---

> [!WARNING]
> **Early Pre-Alpha Build — Not Ready for Daily or Production Use**  
> **HybridOS 3.0** is an experimental operating system built from scratch and currently in active development. Core subsystems, bare-metal graphics mode-setting, audio routing, and storage persistence are still undergoing heavy engineering and testing in virtualized (QEMU) and dedicated test hardware environments. **Do not install or run on primary machines containing important data.**

---

## 📖 Overview

**HybridOS 3.0** was created from the ground up with a clear goal: to unify the refined translucency, fluid motion, and clean menu structure of **macOS 27 Liquid Glass** with the intuitive desktop workflow, window management, and application compatibility of **Windows 12**.

Unlike traditional desktop shells that require heavy background bloat or complex post-install setup, HybridOS 3.0 boots directly into a self-contained graphical environment complete with its own **Pre-Boot Recovery**, **GPT Disk Utility**, **Setup Assistant**, **Animated Control Center**, **System Settings Studio**, and a built-in compatibility runtime for executing Windows `.exe` and `.msi` software directly from File Explorer.

---

## 🏗️ System Architecture

HybridOS 3.0 is structured around five core modular layers designed for speed, responsiveness, and hardware-accelerated visuals:

1. **Pre-Boot Recovery & Storage Engine:**
   - Detects internal NVMe/SATA drives and external USB devices automatically.
   - Includes a native **Disk Utility** capable of initializing and formatting drives with clean GPT partition tables, alongside a guided **SSD Installer** and **4-step Setup Assistant**.
2. **Liquid Glass Compositor & Display Pipeline:**
   - Custom translucent window manager supporting rounded window corners (`20px–28px`), smooth fade-in/slide animations, dynamic mesh wallpapers, and hardware-accelerated rendering.
3. **Hybrid Shell (macOS 27 Top Bar + Windows 12 Dock & Start Menu):**
   - **Top Menu Bar:** Displays active system status (Ethernet/Wi-Fi link state, master volume percentage, active user profile, live clock) and anchors the **macOS 27 Control Center**.
   - **Bottom Floating Dock & Start Menu:** Houses pinned applications, a live-searchable `6×3` application launcher, and smooth slide-up transitions.
4. **Native Productivity & System Utilities:**
   - **Rounded File Explorer:** Dark-glass file browser supporting multi-item rubber-band drag selection, right-click context menus, inline `F2` renaming, file duplication, and properties inspection.
   - **System Settings Studio:** Multi-category control panel for Network (Ethernet DHCP & Wi-Fi scanner), Audio (speaker device selector + hardware chime test), Displays (resolution & brightness), Personalization, and Accounts.
   - **Built-In Apps:** HybridOS Notes & Code Studio (with `.py`/`.sh` script execution), Glass Calculator, and a full Chromium-based Web Browser.
5. **Windows Compatibility Runtime (`.exe` / `.msi`):**
   - Integrated execution layer allowing Windows binaries to be launched directly from the Desktop or File Explorer.

---

## 📊 Current Development Status

| Subsystem | Status | Implementation Details |
| :--- | :---: | :--- |
| **Liquid Glass Compositor & Shell** | 🚧 In Progress | Custom translucent window manager, dynamic Waves backdrop, smooth open/close animations |
| **macOS 27 Top Bar & Control Center** | 🚧 In Progress | Live status bar, animated slide-down Control Center, Wi-Fi/Bluetooth/Focus pills, Display & Sound sliders |
| **Windows 12 Start Menu & Dock** | 🚧 In Progress | Floating glass Dock, `6×3` pinned app launcher with instant search, slide-up motion |
| **Rounded File Explorer** | 🚧 In Progress | `20px` rounded dark-glass explorer, rubber-band drag selection, context menus, inline `F2` rename |
| **Native Recovery & Disk Utility** | 🚧 In Progress | Pre-boot recovery UI, drive detection, GPT partition formatting, SSD installation wizard |
| **System Settings Studio** | 🚧 In Progress | 9 organized categories including real Wi-Fi scanner, Ethernet DHCP, speaker selector & beep test |
| **Built-in Productivity Suite** | 🚧 In Progress | Notes & Code Studio, Glass Calculator, Chromium Web Browser, and system Terminal |
| **Hardware GPU Mode-Setting** | 🚧 In Progress | Native widescreen `16:9` acceleration tuning across bare-metal AMD, Intel, and NVIDIA GPUs |
| **Persistent SSD Boot Handover** | 🚧 In Progress | Full standalone SSD boot persistence without requiring external USB boot media |
| **`.exe` / `.msi` Runtime Layer** | 🚧 In Progress | Compatibility and DirectX/Vulkan translation tuning for native Windows executables |

---

## 💻 Target Hardware & Testing Requirements

While HybridOS 3.0 is still in pre-alpha development, current builds are tested under the following specifications:

- **Architecture:** 64-bit `x86_64` processor (Intel Core / AMD Ryzen or QEMU `x86_64` with UEFI OVMF)
- **Memory:** Minimum `2 GB RAM` (`4 GB+ RAM` recommended for live RAM disk + browser + `.exe` runtime)
- **Graphics:** UEFI GOP / DRM-compatible GPU (AMD Radeon, Intel HD/UHD/Iris, NVIDIA, or QEMU `VirtIO` / `StdVGA`)
- **Storage:** USB Flash Drive (`2 GB+`) for live testing or dedicated test SSD for Recovery installation tests

---

## ⌨️ Desktop Controls & Shortcuts

HybridOS 3.0 implements familiar desktop mouse interactions and keyboard shortcuts out of the box:

| Action / Shortcut | Behavior |
| :--- | :--- |
| **Left-Click + Drag (Desktop)** | Draws a translucent blue rubber-band selection rectangle to select multiple files and folders |
| **Right-Click (Desktop)** | Opens the Desktop context menu (`+ New Folder`, `+ New Text/Code File`, `Explorer`, `Terminal`, `Settings`) |
| **Right-Click (File / Folder)** | Opens the item context menu (`Open`, `Rename`, `Duplicate`, `Delete`, `Properties`) |
| **`F2`** | Renames the currently selected Desktop folder or file |
| **`Delete`** | Deletes all currently selected Desktop items |
| **`Ctrl + N`** | Creates a new named folder directly on the Desktop |
| **`Ctrl + S` (in Notes Studio)** | Saves the active text or code file immediately |

---

## 🗺️ Roadmap

- [ ] *(In Progress)* Custom Liquid Glass Desktop Shell & Window Compositor
- [ ] *(In Progress)* Animated macOS 27 Control Center & Windows 12 Start Menu
- [ ] *(In Progress)* Rounded File Explorer with Rubber-Band Drag Selection & `F2` Renaming
- [ ] *(In Progress)* Comprehensive System Settings Studio (Network Scanner, Speaker Selector, Audio Beep Test)
- [ ] *(In Progress)* Built-in Notes & Code Studio, Glass Calculator, and Web Browser
- [ ] Full bare-metal widescreen GPU driver initialization across all modern graphics cards
- [ ] Seamless persistent SSD installation & standalone UEFI boot handover
- [ ] Expanded `.exe` / `.msi` compatibility layer with GPU acceleration
- [ ] Official public bootable `.iso` image & automated USB flasher utility
- [ ] Multi-window snap layouts, virtual workspaces, and integrated App Store

---

## 🤝 Contributing & Feedback

Because **HybridOS 3.0** is in active pre-alpha development, bug reports, UI/UX suggestions, and hardware compatibility test results are welcome via [GitHub Issues](https://github.com).

---

<div align="center">

**Engineered & Maintained by [Gabi17324](https://github.com)**  
*HybridOS 3.0 — Pre-Alpha Developer Preview*

</div>
