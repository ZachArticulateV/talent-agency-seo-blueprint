# The Talent Agency SEO Blueprint

A pre-launch SEO playbook for clean entertainment booking agencies, prepared by [Articulate Vision](https://articulatevision.net).

**Live page:** (deploy via GitHub Pages — see below)
**Download PDF:** [`pdf/talent-agency-seo-blueprint.pdf`](pdf/talent-agency-seo-blueprint.pdf)

---

## What this is

A 10-section blueprint covering:

1. Executive summary
2. Plain-English glossary (so anyone can read the rest)
3. Competitive landscape (3 tiers: marketplaces, niche players, boutique bureaus)
4. Keyword opportunities (national + Salt Lake City)
5. How buyers search now (traditional, AI Overviews, ChatGPT/Perplexity/Claude)
6. Trust signals that win (E-E-A-T translated)
7. Content moats no one in the niche owns
8. Site architecture (hub-and-spoke with full page map)
9. 90-day launch roadmap
10. Closing

It is intentionally general. Use it as a leave-behind for talent-agency prospects, a reference for client kickoffs, or a marketing asset for inbound discovery.

---

## How to view it

**On the web:** Open [`index.html`](index.html) in any browser, or deploy this repo to GitHub Pages and share the URL.

**As a PDF:** Download [`pdf/talent-agency-seo-blueprint.pdf`](pdf/talent-agency-seo-blueprint.pdf). The PDF is light-themed for legibility and print friendliness, while the web page uses the full dark Articulate Vision design.

**To print your own copy:** Open `index.html` in a browser and choose Print. The print stylesheet at [`assets/print.css`](assets/print.css) handles the rest.

---

## Deploying to GitHub Pages

1. Push this folder to a public GitHub repo (suggested name: `talent-agency-seo-blueprint`).
2. In repo Settings → Pages, set **Source** to "Deploy from a branch", **Branch** to `main` / `(root)`.
3. The page goes live at `https://<your-username>.github.io/talent-agency-seo-blueprint/`.

The included `.nojekyll` file tells Pages to serve files as-is without Jekyll processing.

---

## File map

```
.
├── index.html                              The blueprint page (deployed to GH Pages)
├── README.md                               This file
├── .nojekyll                               Tells GH Pages to skip Jekyll processing
│
├── assets/
│   ├── style.css                           AV design system, scoped to this page
│   ├── print.css                           Print stylesheet for clean PDF output
│   └── logo.svg                            Articulate Vision hexagon mark
│
└── pdf/
    └── talent-agency-seo-blueprint.pdf     Pre-generated PDF for direct download
```

> The underlying research (the full Markdown outline and raw Semrush data CSVs) is kept in the working copy but excluded from this repo, since it is not needed to render the published page.

---

## Regenerating the PDF

The PDF is generated from `index.html` via headless Chromium. On Windows:

```powershell
$html = "G:\Articulate Vision\Business\Assets\Talent-Agency-SEO-Blueprint\index.html"
$pdf  = "G:\Articulate Vision\Business\Assets\Talent-Agency-SEO-Blueprint\pdf\talent-agency-seo-blueprint.pdf"
$url  = ([System.Uri](Get-Item $html).FullName).AbsoluteUri
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" `
  --headless=new --disable-gpu --no-pdf-header-footer `
  --print-to-pdf=$pdf --no-margins `
  --virtual-time-budget=15000 $url
```

On macOS / Linux, swap in `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` or `google-chrome` respectively.

---

## Design system

The page uses Articulate Vision's live design language, extracted directly from [`av-next/app/globals.css`](https://articulatevision.net). Key tokens:

| Token | Value | Purpose |
|---|---|---|
| `--ink` | `#08080A` | Primary dark background |
| `--paper` | `#F5F1E8` | Warm cream text on dark, background in print |
| `--magenta` | `#C946C1` | Brand gradient start |
| `--violet` | `#7B3FBF` | Brand gradient middle, accent |
| `--cyan` | `#34B7EE` | Brand gradient end, secondary accent |
| `--brand-gradient` | `linear-gradient(135deg, magenta → violet → cyan)` | Signature gradient |
| `--sans` | Inter | Body type |
| `--mono` | Roboto Mono | Eyebrows, labels, code |

Headlines use `font-weight: 330-380` (variable-font luxury, between the named weights). Body sits at 400.

---

## License and reuse

The content of this blueprint is published as a public-interest resource. The design system is © Articulate Vision and is shown here as it appears on the production site.

For questions or to discuss execution help, contact [Zachary Wise](mailto:zachary@articulatevision.net) at Articulate Vision.

---

*Generated May 2026 · v1 · Articulate Vision · Salt Lake City, UT*
