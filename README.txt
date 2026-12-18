COLOUR STUDIO – PALETTE GENERATOR PWA
=====================================

CONTENTS
--------
index.html          Application page
styles.css          Layout and visual design
app.js              Palette generation, editing, saving and export
manifest.json       PWA installation details
service-worker.js   Offline application caching
icons/              Application icons

REQUIREMENTS
------------
No Node.js, Vite, framework, paid software or database is required.
Use Visual Studio 2022 to edit the files.

IMPORTANT: PWA INSTALLATION AND OFFLINE USE
-------------------------------------------
A Progressive Web App service worker requires a secure context:
- HTTPS hosting (recommended), or
- localhost for development.

Opening index.html directly using a file:// URL will display the page,
but service worker registration and PWA offline installation will not work.

TESTING ON WINDOWS
------------------
For a quick visual test, open index.html in Chrome or Edge.

For proper PWA testing, serve the folder from localhost using any
free static local web server that supports localhost. You can also
publish the folder to a free HTTPS static host.

INSTALL ON IPAD
---------------
1. Publish the complete folder to a secure HTTPS web address.
2. Open that address in Safari on the iPad.
3. Tap Share.
4. Choose Add to Home Screen.
5. Confirm Add.
6. Open Colour Studio from its Home Screen icon.
7. Keep the app open online once after installation so the service
   worker can cache the complete application.

After the initial successful load and cache, the core app works offline.

DATA AND BACKUPS
----------------
Saved palettes and theme preference are stored locally in the browser.
They are not automatically synchronised between iPad and iPhone.
Use Export collection to save a JSON backup, and Import to restore it.

UPDATING
--------
When you publish changed files, update CACHE_NAME in service-worker.js
(for example, colour-studio-v2) so devices fetch the new version.
The browser will install the updated cache when it next checks online.

NOTES
-----
- This is a client-side app; it sends no palette data to a server.
- PNG export is generated on-device.
- The app uses no external fonts, libraries, images or APIs.
- Test the installed PWA on the actual target iPad/iPhone before
  relying on it for day-to-day work.
