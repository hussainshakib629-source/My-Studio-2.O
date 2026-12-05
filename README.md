# Sakib Studio Pro — Eco Minimal Premium Edition

A free, 100% static, offline-ready creative studio workspace featuring **76 creative tools across 12 categories**, redesigned with an **Eco Minimal Premium** homepage while preserving every individual tool's original studio UI and export engine.

## Features

- **76 Creative Tools in 12 Categories**: Motion Video, Backgrounds, Lighting, Overlays, Evergreen & Elements, Patterns, Ramadan, Occasion (12-month calendar), Christmas (unlockable seasonal pack), Color, Prompt Tools, and Stock Tools.
- **Eco Minimal Premium Homepage**: Clean SaaS-inspired desktop workspace (collapsible left sidebar, live search + `Ctrl+K` command palette, Welcome Hero, Category Grid, Popular & Featured Bento cards, Quick Access strip, All Tools filter/sort, and Deep Forest footer) plus a responsive Android-optimized mobile UI with bottom navigation.
- **Preserved Theme System**: Defaults to **Eco Minimal** light theme with **Deep Forest** dark mode toggle, plus preserved **Dark Studio**, **Aurora Glass**, **Bento Dark**, and **Classic Light** homepage themes in Settings.
- **Updated & Integrated Studios**:
  - **Infographic & Motion Pro v6** (`#t=infomotion`): 150 commercial infographics, 52 motion presets (28 AE Pro + 24 Classic), 15–65 MP SVG/EPS + 2K/4K MP4/MOV/WebM export.
  - **JPG & Vector Studio Pro v2** (`#t=jpgvector2`): 54 abstract & glow styles, 300 DPI JPG/PNG (15–65 MP), zero-mask SVG/EPS, and Adobe Stock metadata batch ZIP export.
- **Iframe Tool Isolation**: Each tool opens in an isolated sandboxed iframe container, keeping all original controls, shortcuts, themes, and render pipelines intact.
- **PWA & Offline Ready**: Includes `manifest.webmanifest`, `sw.js` (`studio-pro-eco-v2.1.0`), vector `favicon.svg`, and PNG/maskable app icons.
- **Zero Backend Required**: All preferences (favorites, recent tools, theme) stay in browser `localStorage`.

## Folder Structure (Flat Root — Easy Mobile Upload & AI Editing)

```text
.
├── index.html               # Lightweight homepage UI, themes & shell (~140 KB — edit directly with any AI!)
├── tools-data.js            # All 76 isolated studio tools & thumbnails (leave untouched unless adding tools)
├── sw.js                    # Service worker for offline caching & live auto-updates
├── manifest.webmanifest     # PWA manifest with relative ./ paths
├── favicon.svg              # Vector Eco Minimal brand logo icon
├── icon-192.png             # 192x192 PWA app icon
├── icon-512.png             # 512x512 PWA app icon
├── icon-maskable-512.png    # 512x512 maskable PWA app icon
└── README.md                # Project documentation
```

> **Note for AI Editors:**
> - To edit the **homepage UI, layout, colors, themes, carousel, or shortcuts**, edit **`index.html`** directly (~152 KB, no build step needed).
> - To **add a new tool without touching `tools-data.js`**, add an entry to **`EXTRA_TOOLS`** right inside `index.html` (either inline `html: "..."` for 1-file updates, or `url: "mytool.html"` alongside a new HTML file).
> - All 76 original tools are safely stored in **`tools-data.js`**.

## Local Usage

Because browsers restrict Service Workers on `file://` URLs, serve the folder over a local static HTTP server:

```bash
# Using Node.js
npx serve .

# Or using Python
python -m http.server 8080
```

Then open `http://localhost:8080` (or the port shown in your terminal).

## GitHub Upload & GitHub Pages Deployment

1. Create a new public (or private) repository on GitHub.
2. Upload all 9 flat files from the project root (`index.html`, `tools-data.js`, `sw.js`, `manifest.webmanifest`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`) directly to the `main` branch (no subfolders needed).
3. Open **Repository Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Your site will be live at `https://<username>.github.io/<repository-name>/`. All paths (`./`, `sw.js`, `manifest.webmanifest`, icons) are relative and work on GitHub Pages subpaths.

## External API & Privacy Notes

- No API keys, tokens, or credentials are bundled in this repository.
- Optional AI and scraping utilities (**Image to Prompt Studio**, **Metadata Studio Pro**, **Image to Master Prompt Studio**, **Adobe Stock Intelligence**) use a Bring-Your-Own-Key (BYOK) model where you supply your own Google AI Studio API key or Apify token directly in the browser, stored only in your local browser storage.
- All other 72 vector, pattern, infographic, and motion tools run 100% client-side and offline.
