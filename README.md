<div align="center">

# 🚂 SWITCHYARD — 8086 Assembly Railway Controller

**A real-time railway traffic dispatch simulation written in pure 16-bit x86 Assembly for DOS.**

[![Architecture](https://img.shields.io/badge/Architecture-8086_x86_Assembly-0071C5?style=for-the-badge&logo=intel&logoColor=white)](https://github.com/aliabdullah-se/Railway-Controller-AssemblyLanguage)
[![Graphics](https://img.shields.io/badge/Graphics-VGA_Mode_13h_(320x200)-E34F26?style=for-the-badge)](https://github.com/aliabdullah-se/Railway-Controller-AssemblyLanguage)
[![Emulator](https://img.shields.io/badge/Emulator-DOSBox_0.74--3-2EA44F?style=for-the-badge)](https://www.dosbox.com/)
[![Asset Pipeline](https://img.shields.io/badge/Asset_Pipeline-Python_3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)](LICENSE)

</div>

---

## 🖥️ Visual Showcase

| Main Menu (VGA Mode 13h) | Live Railyard Dispatch |
| :---: | :---: |
| ![Title Screen](assets/title_screen.png) | ![Gameplay Demo](assets/gameplay_demo.gif) |

<details>
<summary><b>🔄 Before vs. After: Text Mode Prototype → VGA Mode 13h Overhaul</b></summary>
<br>

| Original Semester Build (80×25 Text Mode) | Upgraded Build (320×200 VGA Mode 13h) |
| :---: | :---: |
| ![Original Prototype](assets/before_prototype.png) | ![Upgraded Gameplay](assets/after_gameplay.png) |

</details>
---

## 📖 Overview

**SWITCHYARD** is a bare-metal railway controller simulation built on the **16-bit Intel 8086 architecture**. Players act as a central railyard dispatcher—toggling interlocking track switches in real time to route incoming trains from two entry lines to their designated destination stations (**A**, **B**, **C**, or **D**).

Originally engineered as a Computer Organization & Assembly Language (COAL) semester project using standard DOS text/line output, the project has been upgraded with a **Retro Rail Tycoon VGA Mode 13h rendering engine** featuring custom 256-color pixel art, masked sprite blitting, and flicker-free double buffering—while keeping the original 16-bit simulation state machine 100% intact.

---

## ✨ Key Features

* 🎨 **VGA Mode 13h Graphics Engine:** Renders in `320×200` 256-color mode via direct video memory addressing (`0A000h`) and custom VGA DAC palette programming (ports `3C8h` / `3C9h`).
* ⚡ **Flicker-Free Double Buffering:** Dynamically allocates off-screen 64 KB DOS memory segments (`INT 21h, AH=48h`) and synchronizes frame blits (`REP MOVSW`) with the VGA vertical retrace (`3DAh`).
* 🎮 **Single-Player & Two-Player Co-op:** Play solo across all four track switches or team up locally on one keyboard with split switch responsibilities.
* 🔀 **Real-Time Interlocking Switch Logic:** Four mechanical track switches dynamically alter train paths across shared and direct rails.
* 📈 **Progressive Speed Scaling:** Train dispatch velocity ramps up (`x1`+) as successful routings accumulate.
* 🧩 **Modular Binary Asset Pipeline:** Offloads pixel-art tiles, sprites, and bitmap fonts into external `.BIN` files to respect the strict 64 KB `.COM` segment limit.

---

## 🎮 Gameplay & Controls

Each incoming train carries a destination badge (**A**, **B**, **C**, or **D**). Flip the track switches before a train reaches a junction to guide it onto the matching station platform.

### 📜 Rules & Objectives

| Mode | Win Condition | Loss Condition | Active Switches |
| :--- | :--- | :--- | :--- |
| **Single Player** | **10** Correct Routings | **5** Misrouted Trains | Switches `1`, `2`, `3`, `4` |
| **Two-Player Co-op** | **20** Correct Routings | **5** Misrouted Trains | P1: `1, 2` \| P2: `3, 4` |

### ⌨️ Keybindings

| Context | Key(s) | Action |
| :--- | :--- | :--- |
| **Main Menu** | `UP` / `DOWN` + `ENTER` | Navigate and select game mode |
| **Main Menu** | `1` / `2` | Quick-launch Single Player or Two-Player Co-op |
| **Single Player** | `1`, `2`, `3`, `4` | Toggle Switches 1, 2, 3, and 4 |
| **Co-op (Player 1)** | `1`, `2` | Toggle Entry Switches 1 and 2 |
| **Co-op (Player 2)** | `J`, `K` | Toggle Junction Switches 3 and 4 |
| **Global** | `ESC` | Return to Menu / Restore DOS Text Mode & Exit |

---

## 🧠 System Architecture & Memory Layout

Because DOS `.COM` executables are constrained to a single **64 KB segment** (`ORG 100h`), embedding multiple `320×200` (`64,000`-byte) uncompressed screens directly inside `RC.asm` would exceed segment boundaries. 

At startup, `RC.COM` shrinks its initial memory block (`INT 21h, AH=4Ah`) and allocates dedicated conventional memory segments for off-screen composition:

```text
+-----------------------------------+  00000h
| Interrupt Vector Table & BIOS     |
+-----------------------------------+
| CS / DS / SS (RC.COM - 64 KB)     |  Code, State Machine, Sprite & Font Tables
+-----------------------------------+
| BgSeg (64,000 Bytes)              |  Static Railyard Backdrop (BG.BIN / TITLE.BIN)
+-----------------------------------+
| BackBufSeg (64,000 Bytes)         |  Off-Screen Frame Composition Buffer
+-----------------------------------+
| VGA Video RAM (Segment 0A000h)    |  Active 320x200x256 Hardware Framebuffer
+-----------------------------------+  AFFFFh
