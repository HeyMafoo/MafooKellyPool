# Kelly Pool Dealer — GitHub Pages / offline package

## Deploy to GitHub Pages

1. Extract this ZIP.
2. Create a GitHub repository (or open the repository you want to use).
3. Upload **all four files** from this folder to the repository's root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon.svg`
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select your branch (usually `main`) and folder `/ (root)`, then save.
7. Open the published HTTPS URL once while online and wait for it to load.

## Using it offline

The first online visit installs the service worker and caches the app files. After that, revisit the site once it has finished loading; the app shell should open without an internet connection. On iPhone, use **Share → Add to Home Screen** to make it feel like an app.

Player names, settings and scores are stored in that browser's local storage. They are not synced between devices or browsers. Clearing website data can erase them, so keep using the app's own export/backup option if one is available in your workflow.

## Notes

- Google Fonts were removed so the app does not need an internet connection for fonts; it uses the included system-font fallbacks.
- GitHub Pages serves the app over HTTPS, which is required for service workers.
- The offline cache is updated when the service worker version changes. To force a fresh cache after editing, change `kelly-pool-v1` in `sw.js` to a new version.


The app icon uses a black 8-ball (with a white number circle) alongside two
coloured numbered balls on a dark green pool-table background.
