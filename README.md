# Haozhe (Steven) Liu — Personal Website

A brand-new, single-page portfolio site built from scratch. Static HTML/CSS/JS —
no build step, no dependencies — so it drops straight into GitHub Pages.

## Structure
```
personal-website/
├── index.html            # all content & markup
├── css/styles.css        # design system, light/dark themes, components
├── js/main.js            # theme toggle, scroll-spy, reveal, counters, pub filter
├── assets/
│   └── Haozhe_Liu_Resume.pdf
└── README.md
```

## Sections
Hero · About (animated stats) · Experience (timeline) · Research · Publications
(filterable) · Skills · Education · Honors · Contact — all sourced from the résumé.

## Features
- Light / dark theme toggle (remembers your choice, respects OS setting)
- Sticky nav with scroll-spy, scroll progress bar, mobile menu
- Scroll-reveal animations + animated stat counters (disabled for `prefers-reduced-motion`)
- Filterable publications (All / Published / Under Review)
- Fully responsive; downloadable résumé PDF

## Preview locally
```bash
cd personal-website
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages
This site is designed to replace the old `lhz98.github.io/Steven.github.io`.

1. Copy the contents of `personal-website/` into the root of your GitHub Pages repo.
2. Commit & push to the `main` (or `gh-pages`) branch.
3. In the repo → **Settings → Pages**, set the source to that branch / root.
4. Your site goes live at your GitHub Pages URL in ~1 minute.

## Customize
- **Profile photo:** save your headshot as **`assets/profile.jpg`** — it appears in the
  hero automatically. Until then, a styled "HL" monogram is shown as a fallback.
  A roughly square image (≥ 600×600) looks best.
- **Research figures:** live in `assets/research/` (pulled from the thesis). Each research
  card image is clickable → opens a full-size lightbox.
- **Google Scholar / ORCID:** not on the résumé — send me the links to add them.
- **Résumé:** replace `assets/Haozhe_Liu_Resume.pdf` with an updated file (keep the name).
