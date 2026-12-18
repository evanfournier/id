# Pocket ID

A personal document wallet web app. Add photos or PDFs of your own documents, open them full screen, delete them. Files are stored only on the device (IndexedDB).

Install on iPhone: open the site in Safari, tap Share, then "Add to Home Screen".

Files:
- `index.html`: the whole app (HTML, CSS and JavaScript)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: home-screen install
- `sw.js`: offline cache (bump `VERSION` after changing a file)
