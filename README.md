# Street Life — Otoyol Sim V2

Mobile-first 3D browser driving game built with Three.js.

## Main game
- `index.html` is the GitHub Pages entry point.
- The previous root prototype is preserved at `backups/2026-12-31-index-before-upgrade.html`.
- The detailed Otoyol Sim V2 source remains at `otoyol-sim-v2/index.html`.

## Current gameplay
- Three selectable maps: bridge/city, forest/mountain, and coast.
- Five logo-free procedural vehicle designs with different tuning and synthesized engine profiles.
- Preserved vehicle handling, drift, traffic, collision, lap gates, nitro, garage tuning, weather, day/night, five camera views, touch and keyboard controls.
- Engine, turbo, wind, tire, shift, exhaust and impact sound synthesis.
- Mobile graphics presets and a 600 MB hard cap for optional external assets.

## Offline and asset budget
The service worker caches the game shell and the Three.js runtime after a successful online visit. Optional models/audio must be declared in `assets/asset-manifest.json` with verified byte sizes. Keep the total below 600 MB; the loader reserves 2 MB for the core runtime. The manifest is currently empty, so no external vehicle model pack is claimed as installed.

## Development checks
A GitHub Actions workflow extracts the inline game script and runs `node --check`, and also checks the service worker syntax. This is static syntax validation, not a claim of full Android device playtesting.

## Run locally
Serve the repository root with any static HTTP server; do not open the page as a file URL because ES modules/service workers and browser caching require an HTTP(S) origin.
