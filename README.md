# Street Life — 3D Highway Prototype

A mobile-first browser driving prototype built with Three.js.

## Run locally
Open `index.html` through a local web server. The Three.js module is loaded from jsDelivr, so an internet connection is required.

## GitHub Pages
In the repository settings, open **Pages** and set **Deploy from a branch**, branch **main**, folder **/(root)**. Save. The game will be served from the repository's GitHub Pages URL after deployment finishes.

## Current prototype
- Procedural curved highway and roadside scenery
- Third-person, close follow and cockpit-style camera positions
- Touch and keyboard steering, throttle and brake
- Speed display
- Synthesized engine tone and exhaust-pop sound with a brief flame effect

## Known limitations
This is an early prototype, not a full vehicle simulator. Vehicle physics, collision handling, traffic, garage, extra maps and detailed vehicle models are not implemented yet. Audio is synthesized with Web Audio API rather than recorded exhaust samples.
