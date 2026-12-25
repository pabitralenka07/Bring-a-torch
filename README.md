<div align="center">

# Bring a Torch: Pitch-Dark Interactive Developer Portfolio

[![GitHub Repo](https://img.shields.io/badge/GitHub-Bring--a--torch-181717?style=flat&logo=github&logoColor=white)](https://github.com/pabitralenka07/Bring-a-torch)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)](main.js)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-2ea44f?style=flat&logo=checkmarx&logoColor=white)](index.html)

**A zero-dependency, pitch-dark interactive portfolio built with vanilla HTML5, CSS3, HTML5 Canvas 2D, and procedural Web Audio where your cursor acts as a physical flashlight.**

<!-- TODO: Add hosted Live Demo link once deployed (e.g. [Live Demo](https://...) • ) -->
[Architecture](#-system-architecture) • [Quick Start](#-quick-start-local-development) • [Deployment](#-deployment)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Quick Start (Local Development)](#-quick-start-local-development)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)

---

## 🚀 Overview

Bring a Torch turns a developer portfolio into a darkened room that visitors explore with a cursor-driven flashlight, reactive shadows, and synthesized room acoustics. Flipping the wall switch floods the room with fluorescent light, boots up a CRT monitor, and reveals pinned project cards.

- **Explore in the Dark**: Click or tap anywhere to ignite the beam, cast real-time directional shadows across the room, and illuminate floating dust motes.
- **Keep the Battery Alive**: Watch the beam dim, warm in color temperature, and flicker over a 16-second drain cycle—then shake the mouse or phone to rattle fresh batteries back in.
- **Flip the Light Switch**: Trigger a multi-step fluorescent tube strike animation and power on the `Workbench RP–03` CRT monitor to cycle through project channels.
- **Customize via Data**: Edit `data.js` to swap your name, bio handles, flipbook phrases, and the 8 pinned GitHub project cards without touching the rendering engine.

---

## ✨ Key Features

### 1. Physics-Inspired Flashlight & 3-Canvas Light Rig

- **Three-Layer Composited Rig**: Renders `#tint` (`mix-blend-mode: multiply`), `#dark` (`destination-out` radial mask), and `#fx` (`mix-blend-mode: screen` bloom and dust motes) at half resolution for soft gradients and device-capped `1.5` DPR for sharp particles.
- **Smoothed Beam & Perspective Stretch**: Follows the pointer using exponential smoothing (`lag: 10`), anchoring the flashlight origin below the viewport (`0.5 * W`, `1.3 * H`) so the beam stretches into an ellipse as you aim upward.
- **11-Stop LED Profile & Flicker Noise**: Interpolates light falloff across an 11-point `PROFILE` curve (`0` to `2.6 * R`) and modulates brightness with layered smooth value noise (`vnoise`) plus stochastic voltage drops below `42%` battery.
- **Battery Drain & Shake Recovery**: Drains from full charge over `drainSeconds: 16` (`CONFIG.drainSeconds`, minimum `0.06`), shifting color temperature warmer as power drops; recovers on 4+ rapid pointer direction reversals (`> 700 px/s` within `650 ms`) or 3+ device accelerometer spikes (`|mag - 9.8| > 13` within `700 ms`).

### 2. Procedural Web Audio Engine (`TorchAudio`)

- **Zero External Audio Files**: Synthesizes every sound effect at runtime using Web Audio `AudioContext`, `OscillatorNode`, `BiquadFilterNode`, `StereoPannerNode`, `DynamicsCompressorNode`, and generated white/brown noise buffers.
- **Continuous Room & Battery Beds**: Loops low-passed brown noise (`260 Hz`) and band-passed air (`4500 Hz`) for room ambience, plus a frame-gated `100 Hz` sawtooth + `3000 Hz` high-pass crackle for dying-battery buzz.
- **Tactile & Spatial Sound Effects**: Generates stereo-panned sounds for torch clicks, battery tube rattles, spiral pad page turns, wall switch clunks, fluorescent tube strikes (`tink`), `50 Hz` mains ballast hum (`100 Hz`/`200 Hz`/`50 Hz`/`8800 Hz`), CRT power-on (`11.8 kHz` whine), channel zaps, and cat hisses/scampers.

### 3. Interactive Room Props & Hidden Cat

- **Dynamic Directional Shadows**: Updates CSS custom properties (`--sx`, `--sy`, `--sb`, `--sa`) on all 8 cards, the hero heading, and cast shadows behind the flipbook and monitor using cached layout coordinates (`measure()`) so the `requestAnimationFrame` loop avoids layout thrashing.
- **Spiral Flip Pad (`flipbook`)**: Cycles through `SITE.padWords` with a `620 ms` 3D page-turn animation triggered by clicking the pad, dwelling the torch beam on it for `500 ms`, or automatically every `3400 ms` (`padEveryMs`) when room lights are on.
- **Workbench `RP–03` CRT Monitor**: Tilts gently toward the torch (`--look-x`, `--look-y`), tracks glass glare (`--gx`, `--gy`), boots with a CRT scanline wake animation when the lights switch on, and cycles through `CH 01`–`CH 09` via `◂`/`▸` buttons or every `3600 ms` (`channelEveryMs`).
- **Hiding Cat AI**: Reveals glowing pupils (`--look` tracks the beam) after `2600 ms` (`eyesDelayMs`) at one of three `.spot` locations (`floorL`, `shelf`, `floorR`), blinks randomly, hisses and gallops to the nearest wall when caught in the beam (`beamDist < 0.85`), and returns after `7000 ms` (`catReturnMs`).

### 4. Project Wall, Mobile Sensors & Filming Controls

- **8-Card Pinned Project Wall**: Dynamically renders `window.WORK` from `data.js` into an 8-column desktop grid (`4 × 2` on tablets, `2 × 4` on mobile) with optional hover video previews, `Coming soon` badges, and `GitHub` links.
- **Mobile Touch & Sensor Support**: Supports touch drag aiming, edge auto-scrolling near the top/bottom `12%` of the viewport, `DeviceOrientationEvent` tilt aiming, and `DeviceMotionEvent` shake-to-recharge (with iOS permission prompts on `touchend`).
- **Keyboard Filming Controls**: Press `?` or `/` to toggle the on-screen shortcut panel (`R` reset, `H` hide cursor, `B` toggle battery drain, `L` instant lights on/off, `F` fullscreen, `M` mute).

---

## 🏗️ System Architecture

All logic runs client-side in the browser with a strict separation between static data (`data.js`), audio synthesis (`audio.js`), and the frame-driven rendering/interaction controller (`main.js`).

```text
+-------------------------------------------------------------------------+
|                           Browser Environment                           |
|                                                                         |
|  +-----------------------+     +-------------------------------------+  |
|  |   data.js (Config)    |---->|          main.js (Controller)       |  |
|  |  SITE, WORK, padWords |     |  - Layout cache (cardBoxes, spots)  |  |
|  +-----------------------+     |  - State (S, PAD, CH, cat)          |  |
|                                |  - 60fps requestAnimationFrame loop |  |
|  +-----------------------+     +--------+------------------+---------+  |
|  | Input & Sensor Events |--------------+                  |            |
|  | Pointer, Keys, Touch, |                                 |            |
|  | DeviceOrientation/Mot |                                 v            |
|  +-----------------------+     +------------------+  +---------------+  |
|                                | 3-Canvas Rig     |  | audio.js      |  |
|                                | 1. #tint (mult)  |  | (TorchAudio)  |  |
|                                | 2. #dark (cutout)|  | Noise/Osc +   |  |
|                                | 3. #fx   (screen)|  | Filters + Pan |  |
|                                +------------------+  +-------+-------+  |
|                                         |                    |          |
|                                         v                    v          |
|                                +------------------+  +---------------+  |
|                                | DOM / CSS Props  |  | Web Audio API |  |
|                                | Shadows, CRT,    |  | AudioContext  |  |
|                                | Flipbook, Cat    |  | -> Speakers   |  |
|                                +------------------+  +---------------+  |
+-------------------------------------------------------------------------+
```

---

## 💻 Technology Stack

| Layer | Technologies | Responsibility |
| :--- | :--- | :--- |
| Markup & Structure | HTML5 (`index.html`) | Semantic room layout, CRT console markup, SVG cat/icon templates, and script loading |
| Styling & Visuals | CSS3 (`style.css`), Custom Properties, Container Queries | Responsive wall grid (`8`/`4`/`2` columns), CRT scanlines, 3D page-turn animations, dynamic shadows |
| Rendering & Physics | Vanilla JavaScript ES6+ (`main.js`), HTML5 Canvas 2D | 3-canvas lighting pipeline, value-noise flicker, dust particle simulation, cat state machine |
| Audio Synthesis | Web Audio API (`audio.js`) | Procedural sound generation for room tone, battery buzz, switches, CRT hum, and cat SFX |
| Configuration | Plain JS (`data.js`) | Site metadata (`SITE`), flipbook phrases (`padWords`), and project cards (`WORK`) |
| Typography | Bundled WOFF2 (`Bricolage Grotesque`, `JetBrains Mono`), Google Fonts (`Permanent Marker`) | Self-hosted variable sans/mono fonts plus handwritten margin note font |

---

## 📂 Project Directory Structure

```text
Bring-a-torch/
├── assets/                 # Static image/media assets
│   └── me.webp             # Profile portrait rendered in the CRT monitor and favicon
├── fonts/                  # Self-hosted WOFF2 typography
│   ├── bricolage-latin-ext.woff2
│   ├── bricolage-latin.woff2
│   ├── jetbrains-mono-400.woff2
│   └── jetbrains-mono-500.woff2
├── audio.js                # Procedural Web Audio API synthesizer (window.TorchAudio)
├── data.js                 # Editable portfolio metadata (SITE) and 8 project cards (WORK)
├── index.html              # Room DOM structure, canvases, help panel, and script entrypoints
├── LICENSE                 # MIT License file
├── main.js                 # Canvas light rig, shadow engine, input handlers, CRT, and cat AI
├── README.md               # Project documentation
└── style.css               # Room styling, CRT monitor UI, animations, and responsive breakpoints
```

<!-- TODO: Add project poster screenshots under `assets/media/<slug>/poster.webp` (e.g., `assets/media/cineverse/poster.webp`) to populate card thumbnails and CRT channel previews. -->

---

## ⚡ Quick Start (Local Development)

No build tools, package managers, or runtime dependencies are required—any static HTTP server works.

### Prerequisites

- A modern browser with HTML5 Canvas 2D and Web Audio API support (Chrome, Safari, Firefox, or Edge)
- Any local static server (for example, `python3` or Node.js `npx serve`)
- `git` to clone the repository

### 1. Clone and Serve Locally

```bash
# Clone the repository
git clone https://github.com/pabitralenka07/Bring-a-torch.git
cd Bring-a-torch

# Serve the static files on port 8080 with Python 3
python3 -m http.server 8080
```

Alternatively, using Node.js without installing global packages:

```bash
# Or serve the static files with Node.js
npx serve .
```

### 2. Open in Browser

- **App URL (Python server)**: `http://localhost:8080`
- **Clean mode (hides initial hint)**: `http://localhost:8080/?clean`

### 3. Customize Your Portfolio Content

Edit `data.js` to configure your profile details and project wall:

- Update `window.SITE` (`name`, `handle`, `website`, `codeUrl`, `wallMeta`, and `padWords`).
- Update `window.WORK` (8 project objects with `slug`, `title`, `kind`, `tag`, `card`, `comingSoon`, `badge`, `url`, `poster`, and optional `preview` video / `views`).
- Replace `assets/me.webp` with your own portrait and add card thumbnails at the paths referenced by `poster` in `data.js`.

---

## ☁️ Deployment

Because the project has no build step or backend, you can deploy the repository root directly to any static host:

- **GitHub Pages**: Enable Pages in repository settings from the `main` branch root (`/`).
- **Vercel / Netlify**: Import `https://github.com/pabitralenka07/Bring-a-torch.git` with no build command and `.` as the output directory.

<!-- TODO: Add link to live deployment URL and any custom domain configuration -->

---

## 🤝 Contributing

Contributions, bug fixes, and visual/audio refinements are welcome.

1. **Fork the repository** on GitHub.
2. **Create a feature branch**:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Commit your changes**:
   ```bash
   git commit -m "Add your concise commit message"
   ```
4. **Push to your branch** and open a **Pull Request** against `main`.

---

## 📄 License

Bring a Torch is open-source software licensed under the [MIT License](LICENSE).

---

<div align="center">

### 👤 Author

**Pabitra Lenka**

[![GitHub](https://img.shields.io/badge/GitHub-pabitralenka07-181717?style=flat&logo=github)](https://github.com/pabitralenka07)

<!-- TODO: add LinkedIn / portfolio / email -->

⭐ If you find this project useful, please give it a star!

</div>

---

## 🙏 Acknowledgments

- **HTML5 Canvas 2D & Web Audio APIs** for enabling real-time lighting compositing and zero-asset procedural sound synthesis.
- **DeviceOrientation & DeviceMotion APIs** for mobile tilt aiming and shake-to-recharge battery mechanics.
- **Bricolage Grotesque & JetBrains Mono** (bundled WOFF2) and **Permanent Marker** (via Google Fonts) for typography.
