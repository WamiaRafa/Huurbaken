# Huurbaken

Bilingual (Dutch / English) one-page website for Huurbaken, a fictional German company that buys rented homes and buildings directly from owners. Built for the Marstark 24-Hour Build Challenge. All content and form data are test data.

## Stack
Static HTML, CSS and vanilla JavaScript in a single `index.html`. No build step, no dependencies.

## Features
- Dutch and English with a working NL/EN switch (choice remembered)
- Owner lead form with validation (test only, nothing is sent)
- Fully responsive (phone, tablet, desktop), dark mode, reduced-motion support
- Scroll animations, animated counters, pulsing beacon

## Brand identity
- **Logo:** `huurbaken-logo.svg` (house with a beacon on the roof; "baken" means beacon)
- **Favicon:** inline SVG in `index.html`

| Role | Color | Code |
|---|---|---|
| Ink / primary | Charcoal | `#22262B` |
| Accent | Terracotta | `#C4501F` |
| Wordmark accent | Deep brick | `#A8401A` |
| Background | Warm cream | `#FAF6F0` |
| Border | Sand | `#E6DDD2` |
| Muted text | Warm grey | `#5E5A55` |

**Fonts:** Fraunces (headings), Inter (body), via Google Fonts.

## Run locally
Open `index.html` in a browser.

## Deploy
Import the repo on Vercel (Framework Preset: Other, no build command).
