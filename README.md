# Google Antigravity — Pitch-Black Starfield Live Wallpaper

A dark, minimalist, 60fps HTML/Canvas live wallpaper featuring the **Google Antigravity** emblem and wordmark set on a pure pitch-black (`#000000`) animated deep-space starfield.

Built as a lightweight, zero-dependency, single-file web wallpaper for Windows live wallpaper engines ([**Frame Rust**](https://github.com/aliumutidiz/frame-rust), **Lively Wallpaper**, **Wallpaper Engine**) and modern browsers.

---

## Themes Included (7 Themes)

| Theme | Entry File | Ready-to-Import ZIP | Style |
| --- | --- | --- | --- |
| **1. Standard (Orbital)** | `standar.html` | `google-antigravity-wallpaper.zip` | Precision counter-rotating hairline orbital rings & subtle antigravity pulse |
| **2. Black Hole (Event Horizon)** | `themes/black-hole/black-hole.html` | `themes/black-hole/google-antigravity-black-hole.zip` | Relativistic tilted accretion disk, gravitationally lensed photon ring, tidal star capture & spaghettification, and absorption flashes |
| **3. Monochrome Stealth** | `themes/monochrome-stealth/monochrome-stealth.html` | `themes/monochrome-stealth/google-antigravity-monochrome-stealth.zip` | 100% all-black & brushed titanium-silver monochrome emblem, pure white stars, and precision bezel ticks |
| **4. Solar Eclipse** | `themes/solar-eclipse/solar-eclipse.html` | `themes/solar-eclipse/google-antigravity-solar-eclipse.zip` | Pitch-black lunar shadow core with streaming cold-silver solar corona plumes and a subtle diamond-ring glint |
| **5. Spacetime Grid** | `themes/spacetime-grid/spacetime-grid.html` | `themes/spacetime-grid/google-antigravity-spacetime-grid.zip` | Interactive relativistic 3D gravity-well mesh that curves under the emblem and ripples on cursor hover & click |
| **6. Deep Space Warp** | `themes/deep-space-warp/deep-space-warp.html` | `themes/deep-space-warp/google-antigravity-deep-space-warp.zip` | Smooth 3D forward starfield cruise with cursor steering and click warp-impulse boost |
| **7. Solar Core (Sun)** | `themes/sun/sun.html` | `themes/sun/google-antigravity-sun.zip` | Procedural living sun with counter-rotating photosphere granulation, sunspots, plasma prominence loops, solar flares, coronal streamers, and limb darkening |

---

## Features

- **Pure Pitch-Black (`#000000`)** — Clean OLED-friendly black background with zero grey haze or neon clutter.
- **3-Layer Animated Starfield** — Multi-depth stars with slow orbital rotation, linear drift, two-harmonic organic twinkling, occasional 4-point stellar flares, hairline constellation links, and crisp shooting stars.
- **Interactive Desktop Physics**
  - **Cursor Parallax & Constellation Hover** — Nearby stars softly brighten and tether to the cursor with hairline constellation lines.
  - **Click Gravity Ripple** — Clicking the desktop emits a monochrome twin shockwave ring and gently pushes nearby stars outward before they settle back into orbit.
- **Precision Centerpiece** — Zero-gravity floating Antigravity emblem framed by slow counter-rotating hairline orbital rings, cardinal tick marks, and an expanding subtle antigravity pulse, paired with the crisp white *Google Antigravity* wordmark.
- **Minimalist Real-Time Clock** — Compact 24-hour clock and 3-letter day/month date (`SEL · 22 DES`) in the top-right corner, synced live to your system clock.
- **Offline & Battery-Friendly** — Both PNG assets are embedded directly inside the HTML files (no external CDN or internet required). Automatically pauses rendering and timers when hidden behind fullscreen apps, and respects `prefers-reduced-motion`.

---

## Installation & Usage

### [Frame Rust (`aliumutidiz/frame-rust`)](https://github.com/aliumutidiz/frame-rust) — Recommended
Lightweight Windows 10/11 live wallpaper engine written in Rust with low RAM/GPU usage.
1. Install [**frame-rust**](https://github.com/aliumutidiz/frame-rust) and download or clone this repository.
2. Drag and drop `standar.html` / `themes/black-hole/black-hole.html` (or the `.zip` packages) directly onto the **Frame Rust** window — or add this folder under **Settings → Library / Wallpaper Directories** and click **Refresh**.
3. Double-click the tile in **Installed** to apply.

### Lively Wallpaper
1. Open **Lively Wallpaper** and click **`+` (Add Wallpaper)**.
2. Drag and drop `standar.html` or `themes/black-hole/black-hole.html` (or the folder).

### Wallpaper Engine
1. Click **Open Wallpaper → Open Offline HTML** and select `standar.html` or `themes/black-hole/black-hole.html`, or import the folder using `project.json`.

### Browser Preview
- Open `standar.html` or `themes/black-hole/black-hole.html` in any modern browser and press **`F11`** for fullscreen.

---

## Project Structure

| File | Purpose |
| --- | --- |
| `standar.html` | **Standard theme** — self-contained live wallpaper with embedded base64 assets |
| `google-antigravity-wallpaper.zip` | Ready-to-import archive for the Standard theme |
| `themes/black-hole/` | **Black Hole theme** (`black-hole.html`, manifests, `.zip`) |
| `themes/monochrome-stealth/` | **Monochrome Stealth theme** (`monochrome-stealth.html`, manifests, `.zip`) |
| `themes/solar-eclipse/` | **Solar Eclipse theme** (`solar-eclipse.html`, manifests, `.zip`) |
| `themes/spacetime-grid/` | **Spacetime Grid theme** (`spacetime-grid.html`, manifests, `.zip`) |
| `themes/deep-space-warp/` | **Deep Space Warp theme** (`deep-space-warp.html`, manifests, `.zip`) |
| `themes/sun/` | **Solar Core (Sun) theme** (`sun.html`, manifests, `.zip`) |
| `project.json` / `LivelyInfo.json` | Manifests for **Frame Rust**, **Wallpaper Engine**, and **Lively Wallpaper** |
| `image.png` | Source Google Antigravity emblem (transparent PNG) |
| `google-antigravity-logo-on-a-black-background.png` | Source Google Antigravity wordmark (transparent PNG) |

---

## Quick Customization

Open `standar.html` or `themes/black-hole/black-hole.html` in any text editor to tweak:
- **Date language:** Edit `DAYS` and `MONTHS` arrays in the clock script (e.g., switch `['MIN', 'SEN', ...]` to `['SUN', 'MON', ...]`).
- **Star speed & density:** Adjust `count`, `speed`, and `orbitSpeed` inside `createStars()`.
- **Hide clock:** Remove the `<aside class="clock-widget">` block.

---

## License & Attribution

- Source code (`standar.html`, `themes/black-hole/black-hole.html`, `project.json`, `LivelyInfo.json`) is open source under the **MIT License**.
- The **Google Antigravity** name, emblem, and wordmark are trademarks/assets of Google. This is an unofficial community wallpaper project.
