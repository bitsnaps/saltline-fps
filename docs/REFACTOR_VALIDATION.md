# Module-Split Regression Record

Date: 2026-11-10. The restored local version with gameplay unchanged is used as the pre-refactor baseline; the original published file remains at `archive/original.html`.

## Changes

- Split the original 72,964-line `src/game.js` into 66 ES modules; the startup entry is now six lines.
- Moved the original Three.js r180 implementation to `src/vendor/three-r180.js` with standard type names and retained its license text.
- Moved rendering, procedural materials, props/levels/backdrop/ground, audio, effects, input, player, weapons, enemies, HUD/menus, and game flow into corresponding directories.
- Renamed major factory functions, engine imports, and context parameters for readability; the engine and gameplay values, animations, shaders, physics, and levels were not changed.
- Preserved the original prop-builder override order explicitly in `world/props/register.js`.
- Added module import/export, cycle, and imported-binding assignment checks, plus an optional source-archive structure audit.

Module and interface documentation is in [DEVELOPMENT.md](DEVELOPMENT.md).

## Code and Build Checks

Passed `npm run check`, `npm run verify:refactor`, and `npm run build`.

The structure audit mapped **2,069 original statements** across all 66 modules back to the immutable original archive, confirming that expressions, constants, shader/template strings, and lexical bindings remain consistent. Only module boundaries, in-scope identifier renames, and empty scope wrappers added by code generation to establish explicit else ownership are accepted.

Every original statement is covered exactly once, with no cycles, missing named exports, new unresolved references, or cross-module variable assignments. Results are in `refactor-structure.json`; mappings are in `scripts/refactor-map.json`.

The build passed. Vite processed 71 modules (including styles and build-helper modules) and produced approximately 1.38 MB of JS (429 KB gzip), while preserving CSS and local fonts. The production build continues to show the default large-chunk warning.

## Fixed-Scene Comparison

The pre-refactor and post-refactor builds both used a 960 × 640 viewport and the following parameters:

```text
?shot=1&q=test&seed=4207&dt=0&noaudio=1&cam=-32,1.68,6,0,1.68,6
```

Fixed time was 0, the seed was 4207, the camera was at `[-32, 1.68, 6]`, and it looked toward `[0, 1.68, 6]`.

| Item | Comparison |
| --- | --- |
| Types, names, visibility, and transforms for 579 scene nodes | SHA-256 matched exactly |
| Attribute buffers, indices, and groups for 206 geometry objects | SHA-256 matched exactly |
| Types, names, colors, surface parameters, and explicit shader strings for 178 materials | SHA-256 matched exactly |
| Positions and identifiers for all three objectives | Matched |
| Player position, health, and camera | Matched |
| Weapon | 30 rounds, 150 reserve ammo, damage 26, and fire rate 720 in both builds |
| Engine, state, quality, and errors | Matched: r180 / playing / test / empty error array |

`refactor-baseline.json`, `refactor-after.json`, and `refactor-comparison.json` contain the actual samples and comparison results. The baseline also underwent cross-frame stability checks.

Before refactor:

![重构前固定场景](refactor-before.jpg)

After refactor:

![重构后固定场景](refactor-after.jpg)

The JPEG screenshots are not byte-identical. Per-pixel RGB mean channel differences were approximately **0.00772 / 0.00746 / 0.00953** (0–255), and the maximum difference in each channel was 9. Measurements are in `refactor-image-comparison.json`.

## Production Live Interaction

The actual `dist/` build was run at `http://127.0.0.1:4173/` with no frozen-time parameters.

- Successfully reached the title, deployed, entered the intro, and reached playing with fonts loaded.
- W movement, arrow-key turning, and Enter firing worked; the magazine changed from 30 to 23.
- R entered reloading; completion restored the magazine to 30 and reduced reserve ammo from 150 to 143.
- P paused and Resume returned to gameplay.
- Controls and Settings panels opened, switched, and closed correctly, displaying keyboard/mouse, touch, controller, and original settings.
- The WebAudio AudioContext entered running.
- After restoring playing, `__ready === true` and `__errors` was empty; all asset requests targeted the local preview service.

Samples are in `refactor-live-check.json`. The test ended in the paused state, and browser test dimensions restored the default viewport.

![模块化构建版实际游戏](refactor-gameplay.jpg)

## Scope

This validation included a structural-equivalence audit, fixed-scene comparison, and live keyboard/UI regression. It did not complete the entire mission or add mobile-device or physical-controller acceptance coverage. The embedded browser still did not provide mouse capture, so turning and firing used the original arrow-key/Enter substitutes. Pointer Lock and subjective audio quality were not evaluated separately in a standalone browser.

`verify:refactor` proves that the migration matches the original artifact; intentional gameplay changes may cause it to fail, so it is not part of the regular `check`. The original archive and this baseline should be retained as historical evidence.
