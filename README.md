# ASCII-Studio
http://ascii-studio-29z5.netlify.app

# ASCII Studio — Client-Side Image to ASCII Portrait Generator

**ASCII Studio** is a privacy-first, 100% browser-based creative web application that transforms photographs (JPG, PNG, WEBP) into high-contrast monochrome or full-color RGB ASCII character portraits in real time. Built with React 18 and Vite, all image decoding, pixel luminance analysis, character mapping, and file exports happen locally on the user's device using the HTML5 Canvas API—no images are ever uploaded to a server.

## Live Demo
- **Production URL:** http://ascii-studio-29z5.netlify.app
- **Author & Portfolio:** [Rifat Iqbal](https://www.rifatiqbal.com)

---

## Key Features

- **Drag-and-Drop & Accessible Upload:** Upload JPG, PNG, or WEBP images up to 20 MB via drag-and-drop, file browser, or keyboard navigation, with instant file type/size validation, thumbnail preview, and clean object-URL memory management.
- **Real-Time ASCII Conversion:** Automatically converts uploaded images into character grids and updates live as settings change, using debounced slider input (`60 ms`) and `requestAnimationFrame` scheduling so the UI stays responsive.
- **Adjustable Resolution (`40`–`180` Columns):** Fine-tune output detail from compact terminal blocks to high-density character portraits (`100` columns default).
- **Monochrome & Color RGB Modes:**
  - **Monochrome Mode:** Renders crisp `#EDF0F7` characters over a `#000000` terminal canvas.
  - **Color Mode:** Preserves each pixel's original `rgb(r, g, b)` color and groups consecutive same-color characters into single `<span>` runs for fast DOM rendering.
- **Dual Export Options:**
  - **Download TXT (`ascii-portrait.txt`):** Plain-text character grid ready for code editors, terminals, or notes.
  - **Export PNG (`ascii-portrait.png`):** Re-renders the entire ASCII grid onto a dedicated high-resolution offscreen canvas (`8×14 px` per glyph with `24 px` padding and `DM Mono` typography) for sharp downloads regardless of screen size.
- **Responsive Dark Terminal UI:** Built around a high-contrast dark palette (`#080A0F` background, `#10141C` panels, `#A5F36B` accent) using `DM Sans` and `DM Mono`, adapting smoothly from a two-column desktop workspace to a stacked mobile layout.
- **Copyright & Content Protection:** Includes explicit ownership metadata, disabled text selection (`user-select: none`), right-click/copy/cut/dragstart and inspect-shortcut deterrents, and source-map-free production builds (`sourcemap: false`).

---

## Technical Architecture

1. **Image Decoding & Validation (`src/utils/asciiEngine.js`):**
   - Validates MIME type (with file-extension fallback when MIME is empty) and enforces a `20 MB` ceiling before creating an object URL and decoding via `HTMLImageElement`.
2. **Aspect-Ratio-Corrected Canvas Sampling:**
   - Downsamples the image onto an offscreen `<canvas>` at `columnCount` width and `Math.round((sourceHeight / sourceWidth) * columnCount * 0.55)` rows (`CHAR_ASPECT_RATIO = 0.55`) to counter the taller-than-wide proportions of monospace glyphs so square images stay square.
3. **Luminance & Density Mapping:**
   - Computes perceptual brightness per pixel using ITU-R BT.709 luminance (`0.2126·R + 0.7152·G + 0.0722·B`), mapping transparent pixels (`alpha === 0`) to `0`.
   - Maps normalized brightness across a 70-character density ramp (`" .'`^,:;Il!i><~+_-?][}{1)(|\\/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$"`) from sparse glyphs for dark regions to dense glyphs for bright highlights.
4. **Static Production Build & Hosting:**
   - Configured in `vite.config.js` with `base: './'` (compatible with both root domains and subpath hosting) and `build.sourcemap: false`.
   - Deployed as a static SPA on Netlify via `netlify.toml` (`npm run build` → `dist/`).

---

## Tech Stack
- **Frontend:** React `18.2.0`, ReactDOM `18.2.0`
- **Build & Bundling:** Vite `5.x`, `@vitejs/plugin-react`
- **Icons & Typography:** `lucide-react`, Google Fonts (`DM Sans`, `DM Mono`)
- **Browser APIs:** HTML5 Canvas (`2D` context with `willReadFrequently`), File / Blob / Object URL APIs
- **Hosting:** Netlify

---

## Copyright & License
© 2026 **Rifat Iqbal** ([www.rifatiqbal.com](https://www.rifatiqbal.com)). **All rights reserved (`UNLICENSED`).**  
Unauthorized copying, modification, redistribution, or commercial reuse of this project or its source code is prohibited without prior written permission.
