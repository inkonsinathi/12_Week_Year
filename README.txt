12 WEEK YEAR PWA
================

Files
-----
index.html            Main tracker
manifest.webmanifest  PWA metadata
sw.js                 Offline service worker
icons/                 App icons

IMPORTANT
---------
A PWA cannot be installed from a file:// or content:// URL. Chrome requires the app
to be served from HTTPS (or localhost). Once installed, this version works offline.

QUICK INSTALL
-------------
1. Upload the contents of this folder to any HTTPS static host (for example GitHub
   Pages, Netlify, Cloudflare Pages, or your own website). Keep the same folder layout.
2. Open the HTTPS address in Chrome on your Android phone.
3. Tap the "Install app" button in the tracker if it appears, or Chrome menu >
   Add to Home screen / Install app.
4. The 12 Week Year icon will appear on your phone and launch in standalone mode.
5. After the first successful load, it can be opened without internet access.

DATA
----
Tracker state is stored in localStorage on the phone under the installed site's origin.
The existing Export data button still creates a JSON backup.
