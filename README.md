# wRVU Log

Logs wRVUs from clinic and interventional pain procedure days, converts them to dollars at your $/wRVU rate, and projects annual compensation from your weekly pace.

## Setup on your phone

Open the GitHub Pages link in Chrome and tap **Install app**. Data stays on the device (localStorage); use **Codes › Backup** now and then.

## Updates

Push a new `index.html` and bump `C` in `sw.js` (wrvu-v1 → wrvu-v2). The app loads the network copy first, so phones pick up the change the next time it opens online.

## Files

- `index.html`: the app.
- `sw.js`, `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: install and offline support.
