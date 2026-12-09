# CYBER OPS: MISSION ZERO

**THINK FIRST. VERIFY ALWAYS. PROTECT YOUR DIGITAL WORLD.**

An offline-first cybersecurity awareness training experience. The application is a static Progressive Web App (PWA): no accounts, backend, analytics, tracking, or runtime third-party dependencies are required.

## Deploy with GitHub Pages

1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish. The site URL will be `https://theunknownpanda.github.io/cyber-ops-mission-zero/`.

## Install on iPhone or iPad

1. Open the published URL in **Safari** while online.
2. Wait for the app to finish loading once.
3. Tap **Share → Add to Home Screen**. If offered, enable **Open as Web App**.
4. Launch Mission Zero from its Home Screen icon. After the first successful load and service-worker cache installation, the app shell is available offline.

## Install on Windows 11

Open the published URL in Microsoft Edge or Chrome and use the browser's **Install app** option. The same offline cache is used.

## Offline and progress behavior

- The service worker precaches the app shell and icons.
- All mission logic runs locally in the browser.
- Progress is stored in that browser profile using local storage.
- Parent mode provides JSON export/import and a printable assessment report. Export backups periodically, especially on iOS. Browser/site-data clearing or storage eviction can remove local progress.
- Internet is needed for the first hosted visit/install and for receiving future app updates. Normal training can run offline after caching.

## Updating

Change `CACHE_NAME` in `sw.js` whenever a release changes the app shell, for example `mission-zero-shell-v2`. Commit the updated files. The browser downloads the new shell on a subsequent online visit and activates the new cache.

## Project structure

- `index.html` - complete application and mission content
- `manifest.webmanifest` - install metadata
- `sw.js` - offline caching and update behavior
- `icons/` - PWA and iOS icons

## Important limitations

The parent PIN is a household-level gate, not secure authentication. This is an educational simulation, not an operational security tool. iOS may clear site storage under device/browser storage pressure or when the user removes site data; keep JSON backups.