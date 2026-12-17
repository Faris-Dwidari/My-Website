# Faris Dweidri

Live site: [faris.faris-xz.workers.dev](https://faris.faris-xz.workers.dev/)

Source code for my personal portfolio. It is a static site built with plain HTML, CSS, and vanilla JavaScript, with no framework and no build step.

## How it works

The site supports Arabic (RTL) and English (LTR). On a first visit it checks the browser language, then saves whichever language you pick in `localStorage`. Most of the copy lives in `content.json`, so editing text, services, or projects only takes changing one file.

Other details:

- Dark theme (`#0b0b0c`) with `#ffc400` accents and Google Fonts (`IBM Plex Sans Arabic`, `Inter`, `Space Grotesk`, `JetBrains Mono`)
- Top scroll-progress bar, mobile menu, and `IntersectionObserver` scroll reveals
- Respects `prefers-reduced-motion` and `forced-colors`
- Open Graph and Twitter card metadata using `og-image.jpg` (1200x630)
- WhatsApp contact links with a pre-filled greeting

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page shell, meta tags, and Google Fonts |
| `styles.css` | Layout, theme variables, RTL/LTR rules, and responsive styles |
| `app.js` | Fetches `content.json`, renders the sections, and handles language switching, scroll progress, and reveals |
| `content.json` | Arabic and English text, skills, services, projects, and stats |
| `portrait-cutout.webp` | Hero portrait image |
| `og-image.jpg` | Social preview image |

## Running locally

`app.js` loads `content.json` with `fetch()`, so opening `index.html` directly from disk (`file://`) will fail to load the content. Run a local HTTP server in the project folder instead:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

The live site is hosted on Cloudflare Workers. Because there is no build step, any static host works (Cloudflare Pages, GitHub Pages, Netlify, or Nginx). Upload the files in the repository root as they are.

## Contact

- Website: [faris.faris-xz.workers.dev](https://faris.faris-xz.workers.dev/)
- WhatsApp: [+966 57 102 5860](https://wa.me/966571025860)
