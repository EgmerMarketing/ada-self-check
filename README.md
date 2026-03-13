# ADA Website Self-Assessment Tool

A free, interactive checklist that helps small business owners audit their website for common ADA/WCAG 2.1 AA accessibility issues.

Built by [Egmer Marketing](https://egmermarketing.com) — Kansas City, KS.

## What It Does

- 25-item checklist across 5 categories (Images & Media, Color & Contrast, Navigation & Structure, Forms & Interactive Elements, Links & Language)
- Real-time progress bar and risk scoring (High Risk → Excellent)
- Lead capture form for professional audit requests
- Mobile-first, works offline, print-friendly

## How to Use

1. Open `index.html` in any browser
2. Review each checklist item against your website
3. Check off items your site passes
4. View your score and risk level at the bottom
5. Optionally request a free professional audit

## Deploy

**Static hosting (GitHub Pages, Netlify, Vercel, S3):** Upload `index.html` — that's it. No build step, no dependencies.

**GitHub Pages:**
1. Push this repo to GitHub
2. Go to Settings → Pages
3. Set source to `main` branch, root folder
4. Your tool is live at `https://<username>.github.io/ada-self-check/`

**Any web server:** Serve `index.html` as a static file.

## Technical Details

- Single HTML file — all CSS and JS inline
- Zero external dependencies or CDN calls
- Works fully offline
- Print-friendly via CSS media query
