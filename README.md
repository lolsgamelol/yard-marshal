# Yard Marshal

Mobile-first PWA for tracking vans through holding and launch pads (A/B/C) by wave. Single-file app (`index.html`) with a service worker, works offline, optional Firebase team sync.

## Deploy (GitHub Pages)
Settings → Pages → Deploy from branch → `main` / root. The app is then live at `https://<user>.github.io/<repo>/`. All paths are relative, so no config is needed.

## Updating
1. Edit `index.html`.
2. Bump `VERSION` in `sw.js` and `APP_VER` in `index.html` to the same number (phones use this to auto-update).
3. Commit and push; Pages redeploys in about a minute.
