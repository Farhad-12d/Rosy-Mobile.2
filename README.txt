NEW ROSY MOBILE — PHASE 1
========================

Files
-----
index.html             Main app interface
app.js                 PIN security, IndexedDB, dashboard, backup/restore
manifest.webmanifest   PWA installation metadata
sw.js                  Offline service worker and app-shell cache
icon.svg               App icon

Run / install
-------------
A PWA service worker requires HTTPS (or localhost). For a quick test on a computer,
serve this folder from localhost. For installation on an Android phone, publish the
folder to an HTTPS static host, then open the HTTPS address in Chrome and choose
Install app / Add to Home screen.

This project is offline-first. After the first successful load and service-worker
cache, the app shell opens without internet. The IndexedDB data is stored locally
in the browser profile on that device.

First launch
------------
Create a 4–8 digit PIN. This is a local device PIN, not a cloud account. If it is
forgotten, there is no remote reset. Erasing site data may erase the local database.
Keep regular exported backups in a safe place.

Phase 1 functionality
---------------------
- Premium Navy & Gold responsive dashboard
- Bottom navigation
- Father / Farhad local profiles
- PIN setup, unlock and change (PBKDF2 salted hash using Web Crypto)
- IndexedDB database with stores reserved for products, sales, expenses, cash,
  customers, suppliers, repairs, reloads and audit history
- Shop settings
- Full JSON backup and validated restore
- Offline app-shell caching and PWA manifest

Not yet implemented (later phases)
----------------------------------
Live sales, stock, repair, reload and accounting workflows; Bluetooth printing;
barcode scanning; multi-device synchronization; cloud backup.

Important
---------
Use HTTPS for deployment. Test export and restore before entering real shop data.
The two profiles are profile labels on the same local device database, not separate
remote user accounts. Manual backup/restore is the Phase 1 device-transfer method.
