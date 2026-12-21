<div align="center">

  <img src="assets/header.png" alt="Hunter x Hunter License Terminal" width="200" />

  <h1>Hunter &times; Hunter &mdash; Official License Issuance Terminal</h1>

  <p>
    A zero-dependency, single-file web application styled as the <strong>Hunter Association Official License Issuance Terminal</strong>.<br />
    Generate anime-accurate Hunter License ID cards in Portrait and Landscape orientations with custom photo framing and crisp 3&times; PNG export.
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwind-css&logoColor=38BDF8" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Vanilla_JS-111827?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Vercel-Ready-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel Ready" />
    <img src="https://img.shields.io/badge/License-MIT-D92638?style=for-the-badge" alt="MIT License" />
  </p>

</div>

---

## Overview

The **Official License Issuance Terminal** runs entirely client-side inside a single `index.html` file. No build step, no backend, and no external uploads are required—every photo adjustment and card export is processed locally in your browser.

---

## Key Features

| Category | Description |
| :--- | :--- |
| **Dual Orientations** | Switch between **Portrait** (`1260 × 2000 px`), **Landscape** (`2000 × 1260 px`), and **Side-by-Side** verification views. |
| **Photo Capture & Framing** | Upload PNG, JPG, or WebP images via click or drag-and-drop. Adjust **Magnification (Zoom)** and **X/Y Offset** with sliders, or drag directly on the card. |
| **Issuance Formats** | **Pure Anime Mode** (geometric Hunter script glyphs, no English text) and **Custom Info Mode** (Hunter Name, License ID No., Class, and Nen Affinity with an interactive Nen Hex-Diagram badge). |
| **Star Rank Finishes** | Choose between **Standard**, **★ 1-Star (Bronze-Gold)**, **★★ 2-Star (Platinum Sheen)**, and **★★★ 3-Star VIP (Metallic Gold Trim)**. |
| **3D Tilt & Holographic Glare** | Toggleable mouse-tracking 3D perspective with dynamic metallic light reflection. |
| **3× High-Resolution Export** | Renders directly onto an HTML5 `<canvas>` and downloads watermark-free PNGs ready for printing or sharing. |
| **Privacy-First** | 100% client-side execution. No images or personal information ever leave your device. |

---

## Tech Stack

- **HTML5 Canvas API** — Procedural rendering of the `XX` + Crimson Diamond emblem, barcode strip, Hunter script glyphs, metallic shells, and 3× PNG export.
- **Tailwind CSS (CDN)** — Responsive obsidian terminal interface styled after the Hunter Association aesthetic.
- **Vanilla JavaScript** — Zero dependencies, zero build tooling, and instant load times.

---

## Project Structure

```text
hunterxhuntercard/
├── assets/
│   └── header.png   # README header artwork
├── index.html       # Self-contained application (HTML, CSS, JS)
└── README.md        # Project documentation
```

---

## Getting Started

### Prerequisites

Any modern web browser (Chrome, Edge, Firefox, or Safari). Node.js is optional and only needed if you prefer using a local dev server.

### Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/lewynj/hunterxhuntercard.git
   cd hunterxhuntercard
   ```

2. **Launch the application**

   Open `index.html` directly in your browser, or start a lightweight local server:

   ```bash
   npx serve .
   ```

---

## Deployment

### Vercel

1. Push your changes to GitHub.
2. Open [vercel.com](https://vercel.com) and select **Add New → Project**.
3. Import the `lewynj/hunterxhuntercard` repository.
4. Keep the **Framework Preset** set to **Other** (no build command or output directory required).
5. Click **Deploy** to publish the terminal.

---

## Disclaimer

This is a fan-made tribute project inspired by *Hunter × Hunter* by **Yoshihiro Togashi**. It is not affiliated with, endorsed by, or associated with Shueisha, Madhouse, or Nippon TV.

---

## License

This project is released under the **MIT License**.
