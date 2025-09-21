
# Macro Calculator — PWA

This bundle includes a Progressive Web App (PWA) version of the Macro Calculator.

## Install (iPhone / iPad)
1. Upload the folder to a web host (any static hosting works: GitHub Pages, Netlify, Vercel, your own server).
2. Open the hosted URL in **Safari**.
3. Tap **Share** → **Add to Home Screen**.

> Note: iOS requires PWA files to be served over HTTPS from a URL for full 'install' behavior. Opening index.html directly from Files app will work, but service worker installation is restricted.

## Install (Desktop)
- Chrome/Edge: Open the URL → click **Install** icon in the address bar (or **⋯ → Install App**).

## Features
- Search foods via OpenFoodFacts API
- Add foods with quantity + unit + meal type
- Totals + daily goals (with progress)
- Barcode scanning (camera permission required)
- Meal templates (save/apply/delete)
- Export log to CSV
- Offline-first shell (index/JS/CSS/icons cached by the service worker)

