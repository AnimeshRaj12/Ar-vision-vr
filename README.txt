SK VISION — ANDROID INSTALLABLE WEB APP

1. Upload ALL files and folders in this package to the ROOT of a GitHub repository.
   Keep this structure:
     index.html
     manifest.json
     sw.js
     icons/icon-192.png
     icons/icon-512.png

2. In GitHub, open repository Settings > Pages.
   Choose Deploy from a branch, branch main, folder /(root), then Save.

3. Wait for GitHub Pages to publish. Open the published HTTPS address on your Android
   phone using Google Chrome.

4. Tap Chrome's three-dot menu. Choose Install app (or Add to Home screen), then confirm.
   SK Vision will appear as an app icon and open in a standalone window.

5. Launch SK Vision from that icon and tap Start. Allow camera permission. Location is
   optional and is used for weather.

NOTES
- The app needs HTTPS for camera access; GitHub Pages provides HTTPS.
- The installable shell can be cached, but camera-based mixed reality, hand tracking,
  Three.js and other external services still need an internet connection.
- This is a web app, not an APK from the Play Store.
