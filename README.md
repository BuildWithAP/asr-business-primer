# ASR Business Primer

A presentation deck for **Africa Specialist Referrals (ASR)** — the business primer for a medical tourism aggregator.

## View the deck

The deck is published via GitHub Pages — open the live URL for this repo (Settings → Pages, or the link in the repo's About section).

Navigation: use ← / → arrow keys, PgUp/PgDn, Space, or Home/End. Press `R` to reset to the first slide. On touch devices, tap the left/right half of the screen.

## Running locally

The deck is a self-contained `.dc.html` design component. It loads React and Babel from a CDN at runtime, so it needs an internet connection. Serve the folder over HTTP (opening the file directly with `file://` will not work):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Contents

- `index.html` — the deck (entry point for GitHub Pages)
- `ASR Business Primer.dc.html` — original source design component (identical to `index.html`)
- `support.js` — dc-runtime that bootstraps and renders the deck
- `deck-stage.js` — reusable web component handling slide navigation, speaker notes, and keyboard/touch controls
- `uploads/` — source PowerPoint the deck was built from
