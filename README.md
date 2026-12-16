# Lura landing page

The landing page for [Lura](https://github.com/mohamedjs/lura), a voice-first desktop assistant, served on GitHub Pages.

Live: https://mohamedjs.github.io/lura-landing/

- `site/` is the static page (no build step). It is a copy of the page assembled by `site/build.sh` in the Lura repo.
- The workflow adds `release.json` (the latest Lura release) on each deploy and once a day, so the download buttons point at the newest version.

Fonts are under the SIL Open Font License (`site/fonts/OFL.txt`).
