# CDP page: review preview

**Web page:** https://lakshaypahuja21.github.io/cdp-page/

- New flow (v2 - 3/12 - 9:30 pm): https://lakshaypahuja21.github.io/cdp-page/new/
- Old flow: https://lakshaypahuja21.github.io/cdp-page/old/

Static preview of the Customer Data Platform (CDP) transformation pages, for internal review. The site address opens a page with two big buttons.

- `index.html`: the chooser with the two buttons (Old flow, New flow)
- `old/`: the earlier version of the pages, frozen at commit 4647995 (before the 2 Dec 2026 redesign)
- `new/`: the redesigned pages, v2 - 3/12 - 9:30 pm (previous version: updated 2 Dec 2026, 3 am). Edit the pages here from now on
- each folder is self-contained: its own `index.html` (the CDP Transformation page), the four service pages, the Benchmark page, `tile-preview.html` and `assets/`
- `.nojekyll`: tells GitHub Pages to serve the files as they are (no Jekyll build)
- `robots.txt` and a noindex tag on every page: asks search engines not to list it. This does not make the site private.

Old addresses such as `/cdp-health-checkup.html` now live under `/new/`.

This is a draft. It is not the live xponent.ai site, and the final page goes into the WordPress site.
