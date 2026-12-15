# Sonic DNA (installable app)

Host these files at an HTTPS address (for example GitHub Pages), then on an Android phone open the address in Chrome.
Tap the menu (three dots) and choose "Install app" or "Add to Home screen". It gets its own icon and opens full screen.
After the first load it works offline.

## GitHub Pages setup
1. Create a repository and upload all files in this folder to its root (index.html, manifest.webmanifest, sw.js, icons/, README.md).
2. Repository Settings, then Pages. Source: Deploy from a branch, Branch: main, Folder: / (root). Save.
3. Open https://<your-user>.github.io/<repo>/ on the phone and install.

Note: the service worker caches the app on the first visit. After you update the files, open the app once while online to pick up the new version.
