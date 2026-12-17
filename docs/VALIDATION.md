# Local Restoration Validation

Date: 2026-11-10. Source: [Saltline Artifact](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp), published version `1794242702-61c7`.

## Completeness

- The published manifest contains only `index.html`, totaling 1,423,413 bytes.
- After removing Claude's injected 40,960-byte frame runtime from the downloaded page, the source SHA-256 matches the published manifest: `f7081ef7b2fde5880e3c58184c720b2aa3b9115efe58ff71b48f6820d4f16f90`.
- The source JS/CSS and current files were formatted separately with the same Prettier version and then compared; their contents match exactly.
- All 22 font files passed size and SHA-256 checks.
- Three.js remains r180; the engine was not upgraded, assets were not replaced, and gameplay was not changed.

## Build

- Node.js 26.8.2, npm 11.19.1, Vite 8.3.7, and Prettier 3.9.10.
- `npm run check` passed: game script syntax checks, source verification, and font verification.
- `npm run build` passed and generated `dist/` with HTML, JS, CSS, source maps, and all 22 font files.
- The original engine and game remain in one bundle. Production JS is approximately 1.38 MB (429 KB gzip); Vite reports a large-chunk warning, but the build succeeds.

## Browser Validation

The local Codex-embedded Chromium browser was used to visit the development server at `http://127.0.0.1:5173/` and the production preview at `http://127.0.0.1:4173/`.

| Item | Result |
| --- | --- |
| Startup and 3D scene | Both the development and production builds reached `window.__ready === true`, and the title scene rendered correctly |
| Fonts and assets | All three font groups passed; all HTTP asset requests in both runs targeted their respective `127.0.0.1` service, with no external requests |
| Settings menu | Opened and closed correctly, displaying original options for quality, sensitivity, volume, FOV, and so on |
| Deployment | Clicking Deploy enters the intro, then playing |
| Movement | Pressing W moved the player from `[-32, 0, 6]` to approximately `[-29.30, 0, 6]` |
| Turning and firing | Arrow-key turning worked; firing with Enter reduced the magazine from 30 to 27 |
| Reloading | R triggered reloading; completion restored the magazine to 30 and reduced reserve ammo from 150 to 147 |
| Pause/resume | P entered paused; Resume returned to playing |
| Audio startup | After user interaction, the original WebAudio AudioContext entered running |
| Runtime errors | The development and production builds both had empty `__fatal` values and empty `__errors` arrays |

Structured records are in `runtime-dev.json` and `runtime-production.json`. Recorded FPS values are instant samples, not performance benchmarks.

## Screenshots

Development title:

![开发版标题](local-title.jpg)

Development gameplay:

![开发版战斗](local-gameplay.jpg)

Production title:

![构建版标题](production-title.jpg)

## Validation Scope

Startup, basic keyboard controls, UI, and build smoke tests passed. The full three-relay mission was not completed, and mobile devices, physical controllers, and additional browsers were not validated. The embedded test browser did not provide mouse capture, so the original arrow-key/Enter controls were used to validate turning and firing. Pointer Lock was not tested separately in standalone Chrome. Audio validation covered AudioContext startup, not subjective sound quality.
