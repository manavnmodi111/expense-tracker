# Ledger: offline expense and investment tracker

A single-page app for logging expenses (with custom icon categories) and tracking investments. No backend, no accounts, no network calls.

Live: https://manavnmodi111.github.io/expense-tracker/

## Install on iPhone
Open the live URL in Safari, then Share, Add to Home Screen. It works offline after the first load.

## Where is my data?
In your browser's `localStorage` on your device, under the key `ledger.v1`. Nothing is sent anywhere. Data is per browser and per origin: Safari and the Home Screen app keep separate copies. Clearing Safari website data or deleting the Home Screen app erases it, so use More, Export JSON regularly and keep the copy somewhere safe. Restore pastes it back in.

## Files
- `index.html`: the whole app
- `sw.js`: service worker for offline use
- `manifest.webmanifest`: Home Screen install metadata
