# Colour Fun

A colour-by-number and free-colouring app for young children (ages 3, 4 and 5), with 126 pictures in 7 themes. Works offline once opened and can be installed to a phone's home screen.

Live app (after GitHub Pages is switched on): https://gerhardcvdm.github.io/Colour-Fun/

## How updates and privacy work
- Updates: push to both `main` and `gh-pages`, and bump `VERSION` in `sw.js`. Phones pick up the new version the next time the app opens with signal; offline they use the last saved copy.
- Privacy: the app makes no requests to any other site (fonts are bundled, and a Content-Security-Policy blocks outside connections). Colouring progress is stored only on each phone. There are no accounts, ads, trackers or links out.
- Font: Fredoka, SIL Open Font License (see `fonts/OFL-LICENSE.txt`).

<!-- republish 2026-12-15T15:31:00Z -->
