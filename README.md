# Noble Coffee — Website

Official website concept for **Noble Coffee**, Durban North's neighbourhood espresso bar.

Built with plain HTML, CSS and JavaScript — no build tools, no frameworks, no monthly hosting fees. Hosted free on GitHub Pages.

---

## Live site

Once GitHub Pages is enabled (see below), the site will be live at:

```
https://<your-username>.github.io/<repo-name>/
```

---

## File structure

```
noble-coffee/
├── index.html
└── images/
    ├── logo.jpg                      → circular logo (footer)
    ├── logo-nav-transparent.png      → full logo lockup (nav)
    ├── hero-espresso-cups.jpg        → hero background
    ├── hero-icon-watermark.png       → large white icon overlay on hero
    ├── about-avo-toast.jpg
    ├── menu-iced-coffee.jpg
    ├── space-group-table.jpg
    ├── gallery-espresso-machine.jpg
    ├── gallery-menu-board.jpg
    ├── gallery-shopfront-latte.jpg
    ├── gallery-acai-bowl.jpg
    ├── gallery-croissant-cup.jpg
    ├── gallery-coffee-croissant.jpg
    ├── gallery-chocolate-cake.jpg
    ├── gallery-espresso-pour.jpg
    └── gallery-latte-pour.jpg
```

Every image is a real file — nothing embedded as base64 — so the page stays fast and easy to edit.

---

## Hosting on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under "Branch," select `main` and save
4. Site goes live in a minute or two at the URL above

To connect a custom domain (e.g. `noblecoffee.co.za`) instead of the `github.io` address, add it under the same Pages settings and point the domain's DNS at GitHub Pages.

---

## What's on the site

- **Hero** — full-bleed photo, large white icon watermark, Perks & Points / Locations / Join the Team buttons
- **Stats strip** — rating, opening time, follower count
- **About** — Noble's story
- **Menu** — Espresso Bar + Cold & Slow, pulled directly from the in-store menu board (Blend/Single Origin pricing)
- **The Space** — interior/vibe section with "vibe," "best for," "peak time," "typical stay" details
- **Gallery** — 9-photo carousel with click-to-expand lightbox
- **Reviews** — star ratings + link to Google reviews
- **Visit** — address, embedded Google Map, trading hours, Directions/Call buttons
- **Footer** — logo, Instagram, Join the Team, "Site by Groundsite" credit

---

## Updating content

Everything lives in `index.html`.

**Menu items & prices** — search for the item name (e.g. `Cortado`) to find its price block.

**Trading hours** — search for `Trading Hours` / `visit-detail` — each day is listed individually.

**Gallery photos** — search for `galleryTrack` for the carousel markup, and `galleryPhotos` near the bottom of the file for the matching lightbox array. To swap a photo, update both the `<img src>` and its matching array entry.

**Map** — search for `iframe` inside the Visit section. To update the pin, go to Google Maps → search the business → Share → Embed a map → copy the new `src` URL in.

**Contact/social links** — Perks & Points, Locations, and Join the Team links are in both the nav and the hero. Phone, WhatsApp-style Directions link, and Instagram are in the Visit section and footer.

---

## Tech notes

- No build step — open `index.html` directly in a browser to preview, or use a local server (e.g. VS Code's Live Server) to avoid relative-path quirks.
- Styling uses a mix of utility classes and a dedicated stylesheet block for the gallery/lightbox/hero.
- Gallery carousel and lightbox run on vanilla JavaScript — no external libraries.

---

Site by [Groundsite](https://groundsite.github.io/skyline-coffee/#)
