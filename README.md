# BOTW-Koriko

A Mali- and Dimensity-oriented fork of **BOTWRecompAndroid**, bringing *The Legend of Zelda: Breath of the Wild* (Nintendo Switch versions **1.0.0, 1.6.0, 1.8.2, and 1.9.0**) to mid-range and budget Android devices with tight memory budgets.

This is **not Switch emulation**: the game code is statically recompiled into native C for Android or, in experimental Native Mode, run directly on the device's ARM64 CPU, while the game's graphics API (NVN) is translated to Vulkan.

> [!NOTE]
> **Upstream Credits:** Originally created by [mamcjr](https://github.com/mamcjr/BOTWRecompAndroid) and built on the engine of **[LAS Recomp](https://github.com/peiikai/LASRecomp)** by peiikai and **[LASRecompAndroid](https://github.com/mamcjr/LASRecompAndroid)**.

## Goals of This Fork

While the upstream project was primarily developed and tested on flagship Snapdragon/Adreno hardware, **BOTW-KorokLeaf** is tailored for **ARM Mali GPUs**, **MediaTek Dimensity SoCs**, and phones with **1–4 GB of free runtime RAM**:

- **Lower RAM & VRAM Footprint:** Aggressive cache eviction budgets, immediate staging buffer cleanup, and tighter texture/memory pool management to prevent Android's Low Memory Killer (LMK) from terminating the app—**without sacrificing native visual quality**.
- **ARM Mali GPU First:** Out-of-the-box Vulkan compatibility, descriptor/pipeline tuning, and Tile-Based Deferred Rendering (TBDR) optimizations for Mali GPUs (Mali-G57, G68, G77, G78, G610, G710, and Immortalis) without relying on custom third-party drivers.
- **MediaTek Dimensity Optimization:** Tuned threading, Native Mode timer/clock accuracy, and thermal/frame-pacing stability for Dimensity-powered devices.

> [!WARNING]
> **Experimental Fork.** Performance and stability vary depending on your Android OS version, free RAM, and stock Mali Vulkan driver revision. Expect bugs on untested GPU driver versions.

## Supported Platform

- **Target:** Android (ARM64)
- **Development Hosts:** Windows with the Android SDK and NDK installed.
- **Test Device/Devices** Xiaomi 12T, Dimensity 8100-Ultra, 8 Gb ram

## Key Features (Inherited & Ongoing)

- **Dual Execution Modes:** Choose **Recompiled Mode** (compiles the game code once on-device) or experimental **Native Mode** (skips the initial build step). You can switch from Recompiled Mode to Native Mode later.
- **In-Place Game Files:** Load extracted Switch `exefs` and `romfs` folders directly from storage without duplicating ~16 GB of data (requires Android All-Files Access).
- **DLC, Saves & Mods:** Supports Expansion Pass data, ZIP save import/export, emulator save folder imports, and file/DLC mods.
- **Graphics & Upscaling:** Optional 60 fps support, unlocked aspect ratio, internal/output resolution scaling, FSR 1 upscaling, FXAA/SMAA, and granular **RAM Saving** & **Driver Compatibility** toggles.
- **Controls:** Customizable touch controls, physical Bluetooth/USB gamepads, and gyroscope aiming.
- **Optional Frame Generation (LSFG):** Supports Lossless Scaling frame generation (2x–4x) if you supply your own `Lossless.dll`. *(Note: Building with LSFG enabled licenses the resulting APK under GPL-3.0-or-later; see [NOTICE.md](NOTICE.md).)*

## Disclaimer

This repository contains **no copyrighted Nintendo assets, game binaries, or encryption keys**. You must supply your own legally dumped *The Legend of Zelda: Breath of the Wild* files to build and run the project.
