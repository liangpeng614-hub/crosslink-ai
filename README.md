# CrossLink AI — Marketing Website

A responsive marketing site for **CrossLink AI**, an international / cross-cultural dating & social platform built around AI values-matching, strong identity verification, and real-time translation.

> Positioning: a **legal, consensual, long-term** relationship platform. It provides social, translation and consulting services — **not** the buying or selling of marriage. The site explicitly states the boundaries the platform will never cross.

## Pages

| File | Description |
|------|-------------|
| `index.html` | English site |
| `zh.html` | 简体中文 (Simplified Chinese) site |
| `styles.css` | Shared dark-theme design system |

Sections: Hero · Safety & Trust · AI Match engine · Real-time translation · How it works (5 steps) · Pricing · Compliance commitment · CTA · Footer with language switcher.

## Tech

- Plain **HTML + CSS** — no build step, no dependencies to install.
- [Phosphor Icons](https://phosphoricons.com/) and Google Fonts (Geist / Inter / Noto Sans SC) loaded via CDN.
- Fully responsive (desktop → mobile).

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. In **Settings → Pages**, set the source to the `main` branch, root (`/`).
3. Your site goes live at `https://<username>.github.io/<repo>/`.

## Design source

The visual design originates from a Pencil (`.pen`) design file. Colors, typography, spacing and copy are ported 1:1 from that design.

---

© 2026 CrossLink AI. This platform provides only lawful social, translation and consulting services.
