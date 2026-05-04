# Extreme Services — Landing Page

PPC landing page for Extreme Services, a Birmingham AL carpet cleaning company.

**Offer:** 2 rooms cleaned for $120.
**Service area:** 19 cities across the Birmingham metro.

## Stack

Static HTML + React (UMD via CDN) + Babel Standalone — no build step. Deploys
straight to Vercel as static files.

- `index.html` — entry point (loads React + the JSX modules)
- `shared.jsx` — countdown hook, icons, service-area map, exit-intent ribbon
- `variation-a.jsx` — the full landing page layout ("Pressure Cooker" direction)
- `assets/` — logo and hero image

## Local preview

Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```
