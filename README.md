# Mermaid Theme Lab

**Reader-side theming for Mermaid diagrams.** Preview any diagram in light, dark, neutral, or high-contrast schemes with one click — and export a GitHub-safe version that stays readable in both modes.

Free, open source, single HTML file. No build, no server, no account.

**Live:** https://bparth24.github.io/mermaid-theme-lab/

## Why

Hardcoded diagram colors (`%%{init}%%` themes, `themeVariables`, `rect rgb(...)` backgrounds) look right on the author's screen and break in the other mode — the author can never know which mode the reader is in. This tool applies theming at view time instead, and exports mode-safe sources you can commit.

## Features

- One-click theme presets: GitHub Light, GitHub Dark, Neutral, High Contrast, Chrome Auto-Dark Safe (built to survive Chrome's force-dark / Auto Dark Mode)
- Split view: the selected preset rendered beside the opposite-mode GitHub baseline
- Force-dark simulator: preview (approximately) how Chrome's Auto Dark Mode will transform a diagram
- Pan & zoom controls: on-canvas arrow pad, zoom in/out, and reset for navigating large diagrams
- Light/dark UI for the tool itself: follows your system preference, with a manual toggle in the header
- `rect` section-color remapping — *adaptive tints* or *neutral zebra* (these colors live in the source, out of reach of theme config)
- Live color pickers for common `themeVariables`
- **Copy GitHub-safe source**: init stripped, rect colors remapped, ready to commit
- SVG export with the page background baked in
- Accepts sources with code fences, `%%{init}%%` blocks, or YAML front-matter

## Usage

### Run locally

```bash
git clone https://github.com/bparth24/mermaid-theme-lab.git
cd mermaid-theme-lab
python3 -m http.server 8000
```

Then open http://localhost:8000.

> Opening `index.html` directly (double-click) also works, but loads a minimal built-in demo — browsers block `fetch()` over `file://`, so the full example in `examples/` only loads when served over HTTP or from the live link above.

### Workflow

1. Paste your diagram — fences and init blocks are stripped automatically
2. Pick a theme preset; toggle **Split light / dark** to validate both modes at once
3. If the diagram uses `rect` backgrounds, try **Adaptive tints** or **Neutral zebra**
4. Export with **Copy GitHub-safe source** (for markdown files) or **Download SVG**

> **Dark-mode tip:** for diagrams that will be read in dark mode — including by viewers running Chrome's Auto Dark Mode (force-dark) — the best-tested combination is the **Chrome Auto-Dark Safe** or **GitHub Dark** preset with **Adaptive tints**. Verify with the **Simulate force-dark** toggle.

## Roadmap

- Force-dark tuning for the remaining presets (Neutral, High Contrast)
- Colored section borders instead of fills
- Shareable URLs with the diagram source in the hash
- Dual light/dark image export for GitHub's `#gh-light-mode-only` / `#gh-dark-mode-only` trick
- Flowchart `classDef` / `style` color remapping

## Author

Developed by Parth Bhatt.

Disclaimer: AI tools were used for UI design and development.

## Contributing

Contributions are welcome — feel free to raise issues and open pull requests.

## License

MIT