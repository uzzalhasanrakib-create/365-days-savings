365 Days Savings Challenge — Installable PWA

FILES
- index.html: the savings challenge app
- manifest.webmanifest: app name, icon and install settings
- sw.js: offline cache / service worker
- icons/: app icons

IMPORTANT
A service worker and installable PWA require HTTPS (or localhost).
Opening index.html directly as a file will still run the tracker, but it will
not enable full PWA installation/offline support.

EASY HOSTING
1. Create a free GitHub account and a new public repository.
2. Upload all files and folders from this package to the repository root.
3. In repository Settings -> Pages, choose Deploy from a branch,
   select main and /(root), then Save.
4. Wait for GitHub Pages to publish the site. Open the HTTPS URL it provides.
5. On Android Chrome, tap ⋮ -> Install app (or Add to Home screen).

DATA
Savings are stored in browser LocalStorage. Keep using the same installed app
and browser profile. Clearing site data can erase progress. Export CSV regularly
from the app as a backup. LocalStorage does not automatically sync between devices.
