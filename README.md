<div align="center">

# H.Z. Motion Forge Studio

**Standalone, Code-Driven Motion Graphics, Overlay, B-Roll & CapCut-Style Subtitles Studio**

[![Latest Release](https://img.shields.io/github/v/release/hiuuu/HZ-Motion-Forge-Releases?style=for-the-badge&color=06b6d4&label=Latest%20Release)](https://github.com/hiuuu/HZ-Motion-Forge-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-7c3aed?style=for-the-badge)](#download--quick-start)
[![License](https://img.shields.io/badge/License-Apache%202.0-10b981?style=for-the-badge)](#license)
[![Templates](https://img.shields.io/badge/Templates-100%20Unique-f59e0b?style=for-the-badge)](#key-features)

*Deterministic, pixel-sharp 2D, 2.5D & True 3D WebGL motion graphics with transparent Alpha export, offline Whisper subtitles, and zero subscription fees.*

[Download Latest Release](https://github.com/hiuuu/HZ-Motion-Forge-Releases/releases/latest) · [Features](#key-features) · [Quick Start](#download--quick-start) · [Auto-Updater](#built-in-auto-updater) · [Support / Donate](#support--donate)

</div>

---

## Overview

**H.Z. Motion Forge Studio** is a standalone desktop-class motion graphics and video overlay studio built for YouTubers, video editors, documentary creators, and agencies. It combines a pro 3-tier NLE interface with a deterministic rendering engine (React + Remotion + Three.js + FFmpeg) so every title, chart, social CTA, HUD, B-Roll, and animated subtitle renders with **100% typographic precision**, **transparent Alpha support (WebM / ProRes)**, and **zero AI distortion**.

> **Note:** This repository (`hiuuu/HZ-Motion-Forge-Releases`) is the official public distribution and auto-update channel for compiled releases of H.Z. Motion Forge Studio.

---

## Key Features

### 100 Unique Production-Ready Templates
Zero duplicates — every template is responsive (**16:9 Landscape** & **9:16 Vertical**), theme-aware, Alpha-ready, and supports full **RTL/LTR** & **19 World Numeral Scripts**:
- **2D Core & 2.5D Motion:** Lower thirds, KPI cards, animated charts, split comparisons, milestone timelines, kinetic typography, and 2.5D perspective cards.
- **Viral Kinetic Text:** Sunburst impact words, split mask curtains, newspaper cutouts, boxing slam, terminal typewriter, cyber glitch, redacted classified reveals, neon flicker, highlighter sweeps, and marquee ribbons.
- **Creator CTA & Social Engagement:** YouTube Subscribe + Bell animation, Like/Share/Save dock, Instagram/TikTok follow cards, podcast audio waveforms, chat threads, push notifications, Live Stream HUD, polls, QR CTA cards, End-Screens, milestone counters, and 5-star reviews.
- **Shapes, Annotations & Camera Overlays:** Hand-drawn circles/underlines, curved Bezier pointers, cinema spotlight masks, DSLR `REC` viewfinder, retro `VHS`, `CCTV` HUD, countdown timers, censor bars, GPS map pins, and animated checklists.
- **Data, Finance & Documentary:** Stock/crypto candlesticks, radial speedometers, donut breakdowns, horizontal timelines, Pros/Cons tables, conversion funnels, leaderboards, 4-up KPI Bento grids, calendar flips, search bar autocomplete, and code-diff cards.
- **Cinematic B-Roll & Alpha Transitions:** Aurora mesh flows, cyber horizon grids, bokeh particles, data rain, topographic contours, blueprints, halftone comic bursts, soundscape ribbons, liquid wipes, shutter blinds, and cinematic end credits.
- **True 3D WebGL (`Three.js`):** 3D metallic smartphone showcase, 3D orbiting bar chart, floating glass card, spinning PBR coin/medal, 4-face showcase cube, and 3D abstract studio B-Roll.

### Three Integrated Workspaces
1. **Single Studio:** Real-time preview with checkerboard Alpha, Chroma Green, custom footage background simulation, Safe Zones, and instant Zod-powered controls.
2. **Multi-Layer Compositor:** Stack and time multiple templates together in one unified composition.
3. **CapCut-Style Subtitles Studio:** Offline local **Whisper.cpp** word-level transcription, **18 built-in subtitle presets** (including SVG & Emoji active-word decorators), bilingual translation, and transparent Alpha subtitle export.

### Global Localization & Pro Workflow
- **12 Distinct Visual Themes** (7 Dark + 5 Light/Editorial) + Custom User Themes.
- **19 World Numeral Scripts:** Auto, Latin, Persian, Arabic-Indic, Chinese/Kanji, Chinese Financial, CJK Fullwidth, Korean Hangul, Hindi/Devanagari, Bengali, Tamil, Telugu, Gujarati, Gurmukhi, Thai, Myanmar, Khmer, Tibetan, and Roman Numerals — synced live across all 3 workspaces.
- **App-Wide Dark & Light UI Mode** with high-contrast NLE controls.
- **Staged Batch Render Queue:** Queue Single, Multi-Layer, and Subtitle jobs across tabs and batch-render with one click.
- **Marketplace Packs (`.mfpack.json`):** Export and import custom templates, themes, and subtitle presets effortlessly.
- **Built-in Web Audio SFX Engine** with persistent global mute and 50 royalty-free CC0 `.wav` sound effects.
- **Optional AI Copilot (BYOK):** Supports Ollama, Gemini, and OpenAI with full **HTTP / HTTPS / SOCKS5 Proxy** support and 100% local API key storage.

---

## Download & Quick Start

### Prerequisites
- **Node.js 20+** installed on your system ([nodejs.org](https://nodejs.org/)).
- Any modern Chromium-based browser (Edge, Chrome, or Brave).

### Download the Latest Release
Go to the [**Latest Release**](https://github.com/hiuuu/HZ-Motion-Forge-Releases/releases/latest) page and download the `.zip` archive for your operating system:

| Operating System | Archive File | How to Launch |
| :--- | :--- | :--- |
| **Windows (64-bit)** | `HZ-Motion-Forge-Studio-v*-win.zip` | Extract and double-click **`Launch-MotionForge.bat`**.<br>*(Optional: run `Create-Desktop-Shortcut.bat` for a Desktop icon.)* |
| **macOS (Apple Silicon & Intel)** | `HZ-Motion-Forge-Studio-v*-mac.zip` | Extract, **Right-Click** `Launch-MotionForge.command` → **Open**.<br>*(If macOS Gatekeeper warns, run `xattr -cr .` in Terminal inside the extracted folder.)* |
| **Linux (x64)** | `HZ-Motion-Forge-Studio-v*-linux.zip` | Extract and run **`./launch-motionforge.sh`**.<br>*(Optional: run `./Create-Linux-Desktop-Entry.sh` for an app menu shortcut.)* |

---

## Built-In Auto-Updater

H.Z. Motion Forge Studio includes a built-in **OS-aware Auto-Updater**:
1. Click the version badge in the top toolbar to open **Software Updates**.
2. Click **Check for Updates** — the app queries this public repository, matches your OS (`Windows`, `macOS`, or `Linux`), and verifies the package's **SHA-256 checksum** via `manifest.json`.
3. Click **Download & Install Update** — your custom `user-library/`, `exports/`, local `tools/whisper/` models, and settings are **strictly preserved**.

---

## Support & Donate

If **H.Z. Motion Forge Studio** saves you hours of editing or helps grow your channel, consider supporting its ongoing development:

| Network / Asset | Wallet Address |
| :--- | :--- |
| **TRON / USDT (TRC-20)** | `TF5KYwqDXHGTa7QKPxAS5xtfVjX3dMwQwz` |
| **ETH / USDT (ERC-20)** | `0x2C88B04f6457B06e01B6Ce8150Ad79b784c9DC08` |

*(Please double-check the network — TRC-20 or ERC-20 — before sending. Offline scannable QR codes are also available directly inside the app's **Donate** modal.)*

---

## Author & Contact

- **Developer:** Hamed Zandieh
- **Email:** [hamed.zandieh@gmail.com](mailto:hamed.zandieh@gmail.com)
- **Releases & Updates:** [github.com/hiuuu/HZ-Motion-Forge-Releases](https://github.com/hiuuu/HZ-Motion-Forge-Releases)

---

## License

Copyright © 2026 **Hamed Zandieh**.

Licensed under the **Apache License, Version 2.0** (`Apache-2.0`). You may obtain a copy of the License at:
[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an **"AS IS" BASIS**, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
