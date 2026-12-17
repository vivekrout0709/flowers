# Bloom Studio — unified mobile web

This adds a unified mobile-first launcher for the original **Code Sakura**, **Particle Rose Bouquet**, and **Love Words Flower** experiences.

## Run on Windows 11

1. Extract the ZIP.
2. Open `creative-code-reels-main/unified-mobile/`.
3. Double-click `index.html` to open it in Chrome or Edge.

The Sakura scene and both original standalone scenes are included as-is. The launcher adds tabs, responsive controls, replay, pause where supported, fullscreen, and bouquet quality selection. The rose bouquet also exposes its original video export shortcut. The original source folders remain untouched.

For local server use, open a terminal in `unified-mobile` and run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Mobile
Open the same `index.html` from a hosted static site or local web server on your phone. Use touch drag/pinch in the scenes. Balanced bouquet quality is selected by default to reduce mobile GPU load.
