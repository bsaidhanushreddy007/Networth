# Net Worth Tracker

Offline-first personal net worth tracker. Upload all files in this folder to the repository root.

## Safe update
1. Open the current app and export a JSON backup using the ↥ button before replacing files.
2. Replace the project files in your GitHub Pages repository root. Keep the existing site URL.
3. Existing browser data remains in local storage on the same origin. The Bank Quick Update page continues sharing the existing storage key.
4. If an installed PWA still shows the old version, close it fully and reopen after the service worker updates.

## Data and privacy
Data is stored locally in the browser under `networth_tracker_data_v1`. No cloud sync is used. Restore replaces the current dataset after confirmation and stores a pre-restore safety copy in this browser.

## Files
`index.html` main tracker; `bank-quick.html` Bank Quick Update; `manifest*.json` PWA manifests; `sw.js` offline cache; `icon-192.png` and `icon-512.png` app icons.
