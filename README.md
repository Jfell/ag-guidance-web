# Field guidance (web prototype)

Single-page GPS guidance prototype for Safari on iPhone/iPad: phone GPS, AB lines, lightbar (inches), coverage with acres and overlap, implement profiles, and a simulator (Setup > Run demo field).

Phone GPS only. Safari can't reach Bluetooth, so the RTK receiver needs the native app (Jfell/ag-guidance-ios).

Hosting: GitHub Pages from `main` / root. Location and wake lock need HTTPS, which Pages provides.

Double-tap the map to turn painting on or off, same as the **Paint** button.

Drag the map to look around the field. Guidance and painting keep running; tap **Recenter** to follow the tractor again.

## Satellite imagery

Tap **SAT** on the map to show aerial imagery under the coverage and guidance lines. Setup > Satellite imagery picks the source and brightness:

- **USGS The National Map** (`USGSImageryOnly`): public domain, sharp to about zoom 16; zooming past that enlarges those tiles.
- **Esri World Imagery**: often sharper (to zoom 19); free for non-commercial use with the on-map attribution. A commercial App Store release would need an Esri account or a different provider.

Tiles are standard Web Mercator tiles; each is warped onto the job's local plane with an affine fit to its corners, so it lines up with the guidance math. Imagery needs a data connection (viewed tiles stay in the browser cache) and is only accurate to a few feet, so it is a reference picture, not guidance.
