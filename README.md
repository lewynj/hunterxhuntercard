# Hunter × Hunter — Official License Issuance Terminal

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwind-css&logoColor=38BDF8) ![JavaScript](https://img.shields.io/badge/Vanilla_JS-111827?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![Vercel](https://img.shields.io/badge/Vercel-Ready-000000?style=for-the-badge&logo=vercel&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-D92638?style=for-the-badge)

A zero-dependency, single-file web application styled as the **Hunter Association Official License Issuance Terminal**. Generate authentic, anime-accurate **Hunter × Hunter License ID Cards** in both **Portrait** and **Landscape** orientations with custom photo upload, real-time framing controls, and crisp **3× high-resolution PNG export**.

---

## Features

* **Dual Orientations & Side-by-Side Preview**
  * Switch seamlessly between **Portrait (`1260 × 2000 px`)**, **Landscape (`2000 × 1260 px`)**, and **Side-by-Side** verification views.
* **Biometric Photo Capture & Framing**
  * Upload any PNG, JPG, or WebP photo via click or drag-and-drop.
  * Fine-tune framing with **Magnification (Zoom)** and **X/Y Offset** sliders, or **click and drag directly on the card** to reposition your photo.
* **Two Issuance Formats**
  * **Pure Anime Mode:** Exact anime replica featuring authentic geometric Hunter × Hunter script glyphs with zero English text.
  * **Custom Info Mode:** Embed your own **Hunter Name**, **License ID No.**, **Hunter Class**, and **Nen Affinity** (complete with an interactive Nen Hex-Diagram badge).
* **Star Rank Metallic Finishes**
  * Choose between **Standard (Classic Anime Shell)**, **★ 1-Star (Bronze-Gold)**, **★★ 2-Star (Platinum Sheen)**, and **★★★ 3-Star VIP (Metallic Gold Trim)**.
* **Interactive 3D Tilt & Holographic Glare**
  * Mouse-tracking 3D perspective and dynamic metallic light reflection (toggleable on/off).
* **3× High-Resolution PNG Export**
  * Renders directly on an HTML5 `<canvas>` and downloads watermark-free PNGs ready for printing or sharing.
* **100% Client-Side & Privacy-First**
  * All image processing happens locally in your browser. No photos or personal data are ever uploaded to a server.

---

## Tech Stack

* **HTML5 Canvas API** — Procedural rendering of the XX + Crimson Diamond emblem, barcode strip, Hunter script glyphs, metallic card shells, and 3× PNG export.
* **Tailwind CSS (CDN)** — Responsive, Hunter Association-themed obsidian terminal UI.
* **Vanilla JavaScript** — Zero build steps, zero frameworks, instant load times.

---

## Project Structure

```text
.
├── index.html      # Complete self-contained application (HTML, CSS, JS)
└── README.md       # Project documentation
```

---

## Running Locally

Because the entire app is contained in a single `index.html` file with no build step required:

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` directly in any modern web browser—or serve it locally with:

   ```bash
   npx serve .
   ```

---

## Deploying to Vercel

1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to [vercel.com](https://vercel.com) and click **Add New → Project**.
3. Import your GitHub repository.
4. Keep the **Framework Preset** set to **Other** (no build command or output directory needed).
5. Click **Deploy**—your Hunter Association Terminal will be live in seconds.

---

## Disclaimer

This is a fan-made tribute project inspired by *Hunter × Hunter* by **Yoshihiro Togashi**. It is not affiliated with or endorsed by Shueisha, Madhouse, or Nippon TV.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
