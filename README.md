# Google Antigravity — Pitch-Black Starfield Live Wallpaper

A dark, minimalist, 60fps HTML/Canvas live wallpaper featuring the **Google Antigravity** emblem and wordmark set on a pure pitch-black (`#000000`) animated deep-space starfield.

Built as a lightweight, zero-dependency, single-file web wallpaper for Windows live wallpaper engines (**Frame Rust**, **Lively Wallpaper**, **Wallpaper Engine**) and modern browsers.

---

## Features

- **Pure Pitch-Black (`#000000`)** — Clean OLED-friendly black background with zero grey haze or neon clutter.
- **3-Layer Animated Starfield** — Multi-depth stars with slow orbital rotation, linear drift, two-harmonic organic twinkling, occasional 4-point stellar flares, hairline constellation links, and crisp shooting stars.
- **Interactive Desktop Physics**
  - **Cursor Parallax & Constellation Hover** — Nearby stars softly brighten and tether to the cursor with hairline constellation lines.
  - **Click Gravity Ripple** — Clicking the desktop emits a monochrome twin shockwave ring and gently pushes nearby stars outward before they settle back into orbit.
- **Precision Centerpiece** — Zero-gravity floating Antigravity emblem framed by slow counter-rotating hairline orbital rings, cardinal tick marks, and an expanding subtle antigravity pulse, paired with the crisp white *Google Antigravity* wordmark.
- **Minimalist Real-Time Clock** — Compact 24-hour clock and 3-letter day/month date (`SEL · 22 DES`) in the top-right corner, synced live to your system clock.
- **Offline & Battery-Friendly** — Both PNG assets are embedded directly inside `index.html` (no external CDN or internet required). Automatically pauses rendering and timers when hidden behind fullscreen apps, and respects `prefers-reduced-motion`.

---

## Installation & Usage

### Frame Rust (`frame-rust`)
1. Download or clone this repository.
2. Drag and drop `index.html` (or `google-antigravity-wallpaper.zip`) directly onto the **Frame Rust** window — or add this folder under **Settings → Library / Wallpaper Directories** and click **Refresh**.
3. Double-click the tile in **Installed** to apply.

### Lively Wallpaper
1. Open **Lively Wallpaper** and click **`+` (Add Wallpaper)**.
2. Drag and drop `index.html` or the entire folder (`LivelyInfo.json` is preconfigured).

### Wallpaper Engine
1. Click **Open Wallpaper → Open Offline HTML** and select `index.html`, or import the folder using the included `project.json`.

### Browser Preview
- Open `index.html` in any modern browser and press **`F11`** for fullscreen.

---

## Project Structure

| File | Purpose |
| --- | --- |
| `index.html` | Self-contained live wallpaper (HTML, CSS, Canvas 2D starfield, and embedded base64 assets) |
| `google-antigravity-wallpaper.zip` | Ready-to-import archive (`index.html`, `project.json`, `image.png`) |
| `project.json` | Manifest for **Frame Rust** and **Wallpaper Engine** |
| `LivelyInfo.json` | Manifest for **Lively Wallpaper** |
| `image.png` | Source Google Antigravity emblem (transparent PNG) |
| `google-antigravity-logo-on-a-black-background.png` | Source Google Antigravity wordmark (transparent PNG) |

---

## Quick Customization

Open `index.html` in any text editor to tweak:
- **Date language:** Edit `DAYS` and `MONTHS` arrays in the clock script (e.g., switch `['MIN', 'SEN', ...]` to `['SUN', 'MON', ...]`).
- **Star speed & density:** Adjust `count`, `speed`, and `orbitSpeed` inside `createStars()`.
- **Hide clock:** Remove the `<aside class="clock-widget">` block.

---

## License & Attribution

- Source code (`index.html`, `project.json`, `LivelyInfo.json`) is open source under the **MIT License**.
- The **Google Antigravity** name, emblem, and wordmark are trademarks/assets of Google. This is an unofficial community wallpaper project.
