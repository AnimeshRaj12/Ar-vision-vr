AR VISION – VR VIEW + HAND OUTLINE UPDATE

WHAT CHANGED
- VR rendering keeps separate left-eye and right-eye views in a side-by-side layout.
- The projection is sized for one eye per half of the phone display.
- The live camera image is duplicated into the two eye windows; floating 3D screens and objects use stereo eye cameras.
- The hand graphic is now a fine cyan contour around the hand with small fingertip markers. It no longer fills the palm or draws thick finger tubes.
- Hand-outline smoothing is more responsive.
- Camera capture requests 960x540 to reduce processing load on phones.

IMPORTANT VR NOTE
The two side-by-side images are intentional, just like YouTube Cardboard mode. Put the phone in a two-lens phone VR viewer so each eye sees one half. Without a viewer, the screen looks doubled. The rear-camera passthrough is a duplicated 2D camera image; the floating virtual panels and 3D objects have stereo depth. This webpage cannot display the actual Chrome tabs/address bar inside the VR scene.

INSTALL
1. Extract this ZIP.
2. Replace the files in the root of the existing GitHub repository with these files.
3. Commit the changes and wait for GitHub Pages to publish.
4. On the phone, refresh the site. If the old version remains, clear the site's cached data in Chrome and reopen it.
5. Allow camera and motion permissions. For VR mode, use a two-lens phone VR viewer.

PERFORMANCE
The camera resolution request and hand overlay smoothing were adjusted to reduce lag. Actual frame rate and tracking accuracy depend on the phone, lighting, camera, browser, and thermal load. Zero latency cannot be guaranteed.
