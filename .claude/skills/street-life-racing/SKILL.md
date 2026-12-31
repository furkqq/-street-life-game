---
name: street-life-racing
description: Project skill for building and validating the Street Life mobile 3D driving simulator.
---
# Street Life Racing Project Skill

## Target
A Turkish-language, mobile-first 3D browser driving game, playable in Android Chrome and designed for landscape touch play.

## Required practices
- Inspect the existing repository before editing; preserve the project identity and working features.
- Build recognizable sports-car silhouettes with tapered bodywork, cabin/glazing, tires, lights, mirrors, exhaust outlets and optional aero. Never use box-only cars as the main player vehicle.
- Keep touch controls large and pointer-event based. Support steering, throttle, brake, camera, pause and garage.
- Expose meaningful tuning: steering sensitivity, grip, drift assistance, ride height, paint, rims and spoiler.
- Graphics presets must change renderer costs such as pixel ratio, shadows and effects.
- Initialize Web Audio only after a user gesture. Make engine pitch and loudness respond to speed/throttle. Make exhaust pops/flames optional and rate-limited.
- Use delta time for all motion. Separate acceleration, braking, lateral response, grip and collision response.
- Optimize for phones: cap pixel ratio, limit shadows and draw calls, reuse materials/geometries and avoid excessive per-frame allocations.
- Test syntax and runtime where possible. Distinguish static inspection from actual Android device testing.
- Keep all UI text in Turkish. Do not claim professional simulator accuracy or Assetto Corsa-level fidelity.

## Quality gate
- No missing DOM IDs or broken module imports.
- Start button starts the game and unlocks audio.
- Car selection removes the previous car and displays the new one.
- Paint, ride height, spoiler, rims, physics and quality settings have real effects.
- Touch inputs release on pointer-up, pointer-cancel and lost pointer capture.
- Garage and pause stop simulation updates.
- Resize works in portrait and landscape.

## Preservation and release rules
- Treat the existing `stepPhysics()`, `stepGame()`, `keyMap`, `setKey()`, vehicle specifications, map definitions, garage settings, and saved configuration keys as protected systems. Do not replace or remove them during visual or asset work.
- Before touching protected systems, create a backup and document the exact reason. Prefer additive adapters and render-only changes.
- Preserve the three existing maps and all five vehicle selections. New GLB assets must have a procedural fallback so missing/failed downloads never remove a playable vehicle.
- Enforce the 600 MB ceiling using actual transferred and cached byte counts, not only manifest estimates. Stop optional downloads before the cap; reserve 2 MB for the core runtime.
- A syntax workflow passing is not equivalent to a browser playtest. Report static checks, browser checks and real-device checks separately.
- The original root prototype is preserved under `backups/`; the root `index.html` is now the canonical Pages entry point.
