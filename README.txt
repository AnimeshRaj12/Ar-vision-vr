SK VISION - VISIBLE FULLSCREEN BUTTON FIX

Upload ALL files in this ZIP to the ROOT of your GitHub repository and replace existing files. Keep these files together: index.html, manifest.json, sw.js, icon-192.png, icon-512.png.

This build places the Fullscreen button immediately after the BODY starts, above all app layers, and forces a new service-worker cache version.

After committing, wait for GitHub Pages deployment. On Android Chrome, open the site, refresh it, and if an old version remains, open Chrome Settings > Site settings > All sites > animeshraj12.github.io > Clear & reset, then reopen the page.

Fullscreen API support varies by browser. If unsupported, the button will say so; Chrome's own UI may still need to be hidden using the installed-app display mode.
