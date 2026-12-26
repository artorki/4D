<div align="center">

# Video Summagator

**SPACE / TIME STUDY — Interactive 4D Spacetime & Block Universe Visualizer**

*A moving image unfolded through time, rendered as a real-time 3D WebGL spacetime volume directly in your browser.*

**[Live Demo](https://artorki.github.io/4D/)**

![Single-File App](https://img.shields.io/badge/Architecture-Single--File%20HTML-00e5ff?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=flat-square&logo=three.js)
![WebGL](https://img.shields.io/badge/Renderer-WebGL%20%2B%20OrbitControls-1e293b?style=flat-square)
![Web Audio](https://img.shields.io/badge/Audio-Web%20Audio%20API-0284c7?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Client--Side-10b981?style=flat-square)
![Build](https://img.shields.io/badge/Build-Zero%20Build-3f3f46?style=flat-square)

[Features](#-features) • [Display Modes](#-display-modes) • [Controls & Shortcuts](#-keyboard--mouse-controls) • [Getting Started](#-getting-started) • [Technical Details](#-technical-details)

</div>

---

## Overview

**Video Summagator** visualizes a 2D video stream `(X, Y)` stacked across time `(T)` inside a 3D coordinate volume (`X × Y × T`). Inspired by slit-scan photography, epipolar plane images (EPI), and the Block Universe interpretation of time, it lets you inspect past, present, and future simultaneously—either through a built-in **procedural egg free-fall scenario with 4 branching futures** or by loading **any local video file** directly in the browser.

Everything runs inside a single self-contained [`index.html`](./index.html) file with no build step, backend, or file uploads.

---

## ✨ Features

- **Monolithic Spacetime Cube (EPI Slit-Scan Walls):** The four lateral faces of the 3D volume (`Top`, `Bottom`, `Left`, `Right`) are dynamically textured with edge-row and edge-column slit-scans sampled across time, framed by front/back end caps and a toggleable double-wireframe glass enclosure.
- **Laser-Crisp "Now" Cutting Plane:** A full-opacity `320 × 180` optical scanning plane with a glowing cyan border and vertical center hairline glides along the time axis, synchronized with the bottom-left **SELECTED FRAME** preview card.
- **Procedural Egg Free-Fall Scenario (Default):** A `10.00s` illustrative physics scene (`y = y₀ + ½gt²`) that forks at `4.50s` into 4 alternative future histories, complete with 3D worldline curves.
- **Local Video Continuum Mode:** Load any browser-decodable video (`video/*`) to build a continuous 3D spacetime cube locally with live extraction progress, `Contain` / `Cover` aspect-ratio fitting, and one-click `Reset to Egg`.
- **Interactive Camera & Timeline:** Smooth damped `OrbitControls`, orthogonal projection presets (`X–Y`, `X–T`, `Y–T`), master scrub bar visually dividing past and future, variable playback speed (`0.2×`–`2.5×`), and frame-step navigation.
- **Procedural Web Audio Synthesis (Optional):** Off by default. When enabled, synthesizes real-time sound cues for the egg scenario (critical-moment marker, catch thud, elastic bounce, shell crack, and filtered-noise shatter).
- **Bilingual UI & Theoretical Physics Drawer:** Combines an English interface with Persian branch labels and an embedded RTL theoretical physics reading panel explaining the conceptual foundations and relativistic caveats.
- **Responsive Layout:** Adapts overlay panels across desktop, tablet (`≤1024px`), and mobile (`≤768px`) viewports.

---

## 🧊 Display Modes

Switch modes from the top toolbar, the **LIVE CONTROLS** sidebar, or by pressing **`C`**:

| Mode | Description |
| :--- | :--- |
| **Crystal Cube** *(default)* | Solid spacetime cube displaying the 6 slit-scan / end-cap surfaces, the moving **Now** plane, and optional worldlines. |
| **Hybrid** | Combines the translucent EPI cube walls with internal temporal slices floating inside the volume. |
| **Exploded** | Hides the outer cube walls to expose individual translucent temporal slices. In the egg scenario, the 4 future branches physically diverge in space after `4.50s`. |

---

## 🎥 Camera Presets

| Preset | Position `(X, Y, Z)` | View Plane | Purpose |
| :--- | :--- | :--- | :--- |
| **Orbit 3D** *(default)* | `(24, 13, 27)` | 3D perspective | Free exploration around the entire spacetime block. |
| **Side (Y–T)** | `(38, 0, 0)` | Height × Time | Inspect vertical motion trajectories and parabolic free fall. |
| **Top (X–T)** | `(0, 38, 0.001)` | Width × Time | Overhead slit-scan perspective across the timeline. |
| **Front (X–Y)** | `(0, 0, 36)` | Width × Height | Standard 2D spatial frame view looking down the time axis. |

> *Note: The top camera-preset toolbar is automatically hidden on viewports narrower than `768px`.*

---

## 🥚 Default Scenario: 4 Branching Futures

Before the critical moment (`4.50s`), all four histories share a single trunk trajectory governed by normalized parabolic free fall. After `4.50s`, you can explore four illustrative outcomes (with matching worldline colors and synthesized sound effects):

| Hotkey | Branch | Color | Behavior |
| :---: | :--- | :---: | :--- |
| `1` | Caught by hand | `#00e5ff` | Decelerates to a stop inside a rendered hand after the fork point. |
| `2` | Lands safely intact | `#10b981` | Hits the floor and executes damped ballistic rebounds (restitution `0.35`). |
| `3` | Lands & cracks | `#f59e0b` | Lands intact on the floor and displays surface cracks. |
| `4` | Shatters & splatters | `#ef4444` | Breaks into yolk, white, and shell shards; its intact worldline terminates at impact. |

> *When a custom video is loaded, branch controls are disabled and the video is rendered as a single continuous spacetime block with a central time-axis guide. Click **Reset to Egg** or press **`R`** to return.*

---

## 🎛 Live Controls Sidebar

The top-right collapsible panel (reopen via **`⚙ CONTROLS >`**) exposes:

- **Spacetime Architecture:** Display mode selector, **Cube Wall Opacity (EPI)** (`0.10`–`1.00`), **Double Glass Wireframe** toggle.
- **Video source:** Local file picker (`Choose video...`), frame fitting (**Contain** / **Cover**), **Reset to Egg**, and live sample decoding progress.
- **Timeline:** Time scrubber, **Play / Pause**, **Return to start**, **Speed** (`0.2`–`2.5`).
- **Branching Futures:** Buttons for branches `1`–`4` (disabled in custom video mode).
- **Volume & Optics:** **Time depth** (`1.00`–`6.00`), **Now Cutting Plane** toggle, **Worldline Paths / Time Axis** toggle, **Past Slices Opacity** (`0.00`–`0.90`), **Future Translucency** (`0.00`–`0.80`).
- **Theoretical Physics:** Embedded reading drawer covering conceptual foundations in Persian (RTL).
- **Audio Toggle:** Header button to enable/disable Web Audio synthesis.

---

## ⌨️ Keyboard & Mouse Controls

| Input | Action |
| :--- | :--- |
| **Mouse Drag** | Orbit around the 3D spacetime volume |
| **Mouse Scroll** | Zoom in / out (`minDistance: 6`, `maxDistance: 120`) |
| `Space` | Play / Pause |
| `←` / `→` | Step backward / forward by one temporal sample |
| `1` – `4` | Select branching future *(egg scenario only)* |
| `↑` / `↓` | Cycle through branching futures *(egg scenario only)* |
| `C` | Cycle display mode (`Crystal Cube` → `Hybrid` → `Exploded`) |
| `R` | Reset scene to the default procedural egg scenario |

---

## 🚀 Getting Started

No installation, bundler, or build step is required.

### Option 1 — Open Directly
Clone or download the repository and open [`index.html`](./index.html) in a modern WebGL-capable browser (Chrome, Edge, Firefox, or Safari).

### Option 2 — Serve Locally (Recommended)
Serving over `localhost` avoids browser file-origin quirks:

```powershell
# Using Python
python -m http.server 8000
```

```bash
# Or using Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser.

> **Internet requirement for CDNs:** External scripts and fonts (`Three.js r128`, `OrbitControls`, `Tailwind CSS v4 browser CDN`, and Google Fonts `JetBrains Mono` / `Inter` / `Vazirmatn`) are loaded via CDN. An internet connection is needed on first load unless cached by the browser.

---

## 📁 Project Structure

```text
.
├── index.html   # Complete app: UI, styles, WebGL scene, EPI generator, video extractor & audio engine
└── README.md    # Project documentation
```

---

## 🔧 Technical Details

| Component | Details |
| :--- | :--- |
| **Rendering Engine** | `Three.js r128` (`WebGLRenderer`, antialias, `pixelRatio ≤ 2`, exponential fog) |
| **Default Volume Resolution** | `160` time samples (`SLIT_T`), `320 × 160` (top/bottom `X–T` walls), `160 × 180` (left/right `Y–T` walls), `320 × 180` (end caps & **Now** plane), `160 × 90` internal slices (`36` slices in egg mode) |
| **Uploaded Video Pipeline** | Dual hidden `<video>` elements (`source-video` for playback/scrubbing, `extractor-video` for sequential frame seeking). Decodes `40` evenly spaced positions (`VIDEO_SAMPLES = 40`) once each to populate both internal slices and the `160`-step slit-scan wall canvases. |
| **Temporal UV Alignment** | Top and right wall geometry UVs are flipped so canvas row/column `0` always maps consistently to the start of time (`-Z`) across all 4 lateral faces. |
| **Resource Lifecycle** | Dynamic slice textures and materials are explicitly disposed on rebuild (`disposeSliceMesh`), and object URLs created for uploaded videos are revoked on reset and `beforeunload`. |
| **Audio Synthesis** | Pure `Web Audio API` (oscillators, gain envelopes, filtered white-noise buffers)—no external audio assets. |
| **Rendering Efficiency** | On-demand rendering via `requestRender()` driven by playback state, camera orbit changes, slider updates, and window resizes. |

---

## 🔒 Privacy

All uploaded videos are read via `URL.createObjectURL(file)` and processed strictly inside your browser's memory. **No video frames or metadata ever leave your device.**

---

## ⚠️ Limitations & Theoretical Note

- **Conceptual visualization, not a relativity simulator:** A 2D video frame `(X, Y)` is mapped along a visual time axis `T` with arbitrary depth scaling. As noted in the in-app theoretical panel, real spacetime involves 3 spatial dimensions, relativity of simultaneity, and no universal "now." The four egg branches represent hypothetical alternative histories for visual exploration—not proof of parallel universes or quantum prediction.
- **Custom video mode differences:** Uploaded videos stop at the end of playback (whereas the egg scenario loops), display a single central time axis rather than object-tracked worldlines, and disable the 4 branching controls.
- **Browser codec support:** Local video decoding depends on the codecs supported natively by your browser. If seeking fails on a sample, it is gracefully omitted and reported in the extraction status text.
- **Static CDN dependencies:** CDN links are pinned in `index.html`; offline use requires local copies of those assets.

---

<div dir="rtl">

### خلاصه فارسی

**Video Summagator** یک ابزار تعاملی سه‌بعدی (مبتنی بر `Three.js` / `WebGL` در یک فایل `index.html` بدون نیاز به بیلد) است که ویدیوی دوبعدی را در امتداد محور زمان به‌شکل **مکعب فضا-زمان (جهان بلوکی)** نمایش می‌دهد. این برنامه شامل سناریوی پیش‌فرض سقوط آزاد تخم‌مرغ با ۴ شاخهٔ آینده، سه حالت نمایش (`Crystal Cube`، `Hybrid`، `Exploded`)، دیواره‌های اسلیت‌اسکن (`EPI`)، صداسازی اختیاری با `Web Audio API` و امکان بارگذاری ویدیوی دلخواه به‌صورت **۱۰۰٪ محلی داخل مرورگر** است.

</div>
