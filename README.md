<img src="./assets/branding/logo-readme.svg" alt="CrucibleVM (alpha)" width="352" align="right">

# cruciblevm.github.io

Source for [cruciblevm.org](https://cruciblevm.org/) — the landing page for
[CrucibleVM](https://github.com/SiteNetSoft/crucible), open-source profile-guided optimization
for GraalVM Community Edition `native-image`.

- Static HTML/CSS with a small vanilla-JS color-scheme toggle, no build step. Five pages:
  `index.html` (the headline comparison and the one-command start), `usage.html`, `features.html`,
  `benchmarks.html` (every measurement, the method and the machine) and `involved.html`; each
  carries the same navigation, so a new page is added to all five and to `sitemap.xml`. Edit the
  pages, `assets/css/main.css`, and `assets/js/theme.js` directly.
- `tools/programs-chart.py` draws the twenty-one-programs chart from `tools/programs.json` into
  `index.html` (the chart) and `benchmarks.html` (the chart and the table of every time).
- The color-scheme toggle is adapted from [sitenetsoft.org](https://sitenetsoft.org/). The choice
  persists in localStorage under `cruciblevm-color-scheme` (values `system | light | dark`).
- `assets/branding/` is a copy of `crucible/branding/` from the main repository; update it there
  first. Favicons and `assets/og-banner.png` are rendered from those SVGs with Inkscape.
- Benchmark figures on the page come from `crucible/README.md` and `crucible/ROADMAP.md`; keep
  them in step when those change.
- Served by GitHub Pages from the `main` branch root, at `cruciblevm.org`; the `CNAME` file names
  the domain, and its DNS is at GoDaddy.
