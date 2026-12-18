# 3D Splashback

Marketing site for 3D Splashback — glass kitchen splashbacks, made and fitted
from Drumree, Co. Meath, across Dublin, Meath, Kildare and the rest of Ireland.

## What it is

A single static page. No build step, no framework, no dependencies.

- `index.html` — the whole site: markup, CSS and JavaScript in one file
- `assets/` — photography and logo files

The only external request the page makes is to Google Fonts
(Archivo and Hanken Grotesk).

## Sections

Hero, why glass, seven finishes (swipeable rail), printed-glass band,
gallery with lightbox, measure-up tool, measure & fit vs assisted DIY,
customer reviews, FAQ, contact.

## Features

- Measure-up tool: add runs of wall in millimetres, get total glass area in m²
  and a copyable summary to send for a quote
- Gallery lightbox with keyboard navigation
- Light and dark themes, following the visitor's system setting
- Scroll-driven motion throughout, disabled under `prefers-reduced-motion`
- No horizontal overflow down to 390px

## Running it locally

Any static file server will do:

```
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploying

Static site, deployed on Vercel. No build command and no output directory —
Vercel serves the repository root as-is. `vercel.json` sets long cache headers
on `/assets/*` and keeps `index.html` revalidating.

## Contact

+353 85 275 6153 · 3dsplashbacks@gmail.com
Unit 4, Merrywell Business Park, Merrywell, Drumree, Co. Meath (by appointment)
