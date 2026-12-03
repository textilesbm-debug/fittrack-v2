DARK PURPLE — EARLY WORKING PWA PROTOTYPE

Files:
- index.html: app prototype
- manifest.json: installable web app metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT LIMITATIONS:
- This is an early prototype, not a native Android APK.
- Fitness records are stored in this browser/device using localStorage.
- Google sign-in, cloud sync, Health Connect, automatic steps, push notifications,
  advanced 3D anatomy, and production-grade analytics are NOT implemented.
- Muscle data is a basic logged-set summary, not a scientifically measured activation score.
- Export your data regularly; clearing browser data may remove local records.

TO PREVIEW:
Open index.html in a browser.

TO PUBLISH:
Upload all files to the root of your existing GitHub Pages repository.
Then open the published HTTPS site in Chrome on Android and use
Chrome menu > Install app (or Add to Home screen if Install app is unavailable).

This creates an app-like PWA installation, not an APK.
