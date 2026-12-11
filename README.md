# Lingua LAB

A bilingual (Persian/English), responsive, static learning platform.

## Run locally
Open `index.html` in a modern browser. For best compatibility with browser storage and nested workbook content, serve this folder through a local static server (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Included catalogue
- Oxford English for IT is the only currently released book.
- The library includes three planned titles for each of the six categories. Planned titles are intentionally shown in grayscale with a “Coming soon / به‌زودی” label and cannot be opened yet.
- The language switch stays in the same header position in Persian RTL and English LTR.
- Light and dark themes use separate high-contrast color tokens for readable text, controls, and cards.

## Structure
- `index.html`: platform shell and entry point
- `assets/css/styles.css`: responsive visual system
- `assets/js/app.js`: navigation, bilingual UI, local preferences, favorites, and dashboard
- `books/oxford-it/index.html`: original Oxford English for IT interactive workbook, preserved as supplied

No account or backend is required. Platform preferences and favorites are stored in browser localStorage. The original workbook uses its own `oefit_` localStorage keys. Data is not synchronized between devices.

## Brand assets
- `assets/images/lingua-lab-logo.png`: the supplied Lingua LAB logo, cropped to its transparent bounds and used in the header/footer.
- `assets/images/favicon.png`: matching browser/app icon derived from the logo mark.

For GitHub Pages, upload the contents of this folder to the repository root and select `main` / `/(root)` in Settings → Pages.
