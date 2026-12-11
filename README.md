<div align="center">

# HybridOS 3.0

**A next-generation hybrid operating system built from scratch — combining macOS 27 Liquid Glass aesthetics, Windows 12 desktop ergonomics, native Recovery tools, and built-in `.exe` application compatibility.**

[![Status](https://shields.io)](https://github.io)
[![Build](https://shields.io)](https://github.com)
[![Architecture](https://shields.io)](https://github.com)
[![Live Preview](https://shields.io)](https://github.io)

[**🌐 View Live UI Showcase**](https://github.io) • [**📋 Current Status**](#-current-development-status) • [**✨ Features**](#-key-features) • [**🗺️ Roadmap**](#%EF%B8%8F-roadmap)

</div>

---

> [!WARNING]
> **Early Pre-Alpha Build — Not Ready for Daily Use**  
> **HybridOS 3.0** is an experimental operating system built from scratch and currently in active development. Core subsystems, hardware display pipelines, and storage persistence are still under heavy engineering and testing. **Do not install or run on primary machines with important data.**

---

## 📖 Overview

**HybridOS 3.0** is designed from the ground up to bridge the visual polish of **macOS 27 Liquid Glass** with the everyday workflow and application compatibility of **Windows 12** — all packaged into a fast, self-contained bootable environment with its own recovery suite and system utilities.

---

## 📊 Current Development Status

| Subsystem | Status | Implementation Details |
| :--- | :---: | :--- |
| **Liquid Glass Compositor & Shell** | ✅ Working | Custom translucent window manager, dynamic Waves backdrop, smooth open/close animations |
| **macOS 27 Top Bar & Control Center** | ✅ Working | Live status indicators, animated slide-down Control Center, Wi-Fi/Bluetooth/Focus pills, Display & Sound sliders |
| **Windows 12 Start Menu & Dock** | ✅ Working | Floating glass Dock, 6×3 pinned app launcher with live search, smooth slide-up animation |
| **Rounded File Explorer** | ✅ Working | 20px rounded dark-glass explorer, rubber-band drag selection, right-click context menus, inline `F2` rename |
| **Native Recovery & Disk Utility** | ✅ Working | Pre-boot recovery environment, physical drive detection, GPT partition formatting, SSD installer wizard |
| **Built-in Productivity Suite** | ✅ Working | HybridOS Notes & Code Studio, Glass Calculator, Chromium Web Browser, Audio Chime & Speaker Tester |
| **Hardware GPU Mode-Setting** | 🚧 In Progress | Native widescreen 16:9 acceleration tuning across bare-metal AMD, Intel, and NVIDIA GPUs |
| **Persistent SSD Boot Handover** | 🚧 In Progress | Full standalone SSD boot without external boot media |
| **`.exe` / `.msi` Runtime Layer** | 🚧 In Progress | Compatibility tuning for running native Windows executables directly from File Explorer |

---

## ✨ Key Features

- **Hybrid Desktop Ergonomics:** Combines a top macOS-style menu bar and Control Center with a centered Windows 12 floating Dock and Start Menu.
- **Familiar Desktop Interactions:** Left-click rubber-band multi-file selection box, full right-click context menus (`Open`, `Rename`, `Duplicate`, `Delete`, `Properties`), and standard shortcuts (`F2`, `Delete`, `Ctrl+N`).
- **Comprehensive System Settings Studio:** Dedicated multi-category settings app covering Network (Ethernet auto-detect & Wi-Fi scanner), Audio output selection + hardware beep test, Display resolution & brightness, Personalization, and Accounts.
- **Built-In Pre-Boot Recovery:** Includes a native Recovery environment with Disk Utility (GPT formatting) and an automated Setup Assistant.

---

## 🗺️ Roadmap

- [x] Custom Liquid Glass Desktop Shell & Window Compositor
- [x] Animated macOS 27 Control Center & Windows 12 Start Menu
- [x] Rounded File Explorer with Drag-Selection & `F2` Inline Renaming
- [x] Functional System Settings (Network Scanner, Audio Chime Test, Display Controls)
- [ ] Full bare-metal GPU driver initialization across all modern graphics cards
- [ ] Seamless persistent SSD installation & standalone boot
- [ ] Public bootable ISO image & automated USB creator release
- [ ] Integrated App Store & OTA system updater

---

<div align="center">

**Developed by [Gabi17324](https://github.com)**  
*HybridOS 3.0 — Pre-Alpha Developer Preview*

</div>
