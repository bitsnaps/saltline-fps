# Saltline

A complete, runnable restoration of the [original Claude Artifact](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp), preserving the original game visuals, levels, enemies, weapons, sounds, controls, and menus.

## Play Online

**[Open Saltline](https://realskyrin.github.io/fps3ademo-saltline/)** and click **DEPLOY** to start.

## Screenshots

![Saltline harbor battle scene](docs/screenshots/saltline-harbor.png)

![Saltline warehouse reload](docs/screenshots/saltline-reload.png)

![Saltline harbor firefight](docs/screenshots/saltline-combat.png)

## Local Development

Requires Node.js 20.19+ or 22.12+. A current LTS release and Chrome/Edge or another browser with WebGL 2 support are recommended.

```sh
git clone https://github.com/realskyrin/fps3ademo-saltline.git
cd fps3ademo-saltline
npm ci
npm run dev
```

Open <http://127.0.0.1:5173/> and click **DEPLOY** to start. Editing scripts or styles reloads the browser and resets the current run.

When dependencies are already installed, run `npm run dev` directly. The game, Three.js, and all fonts are local; it does not need Claude, Google Fonts, or any other online service or API key while running.

### Scene Selection

The main menu has two scene cards above **DEPLOY**. **Saltline Terminal** (the original mission scene) is selected by default. **The Gallery** opens a task-free, enemy-free exhibition area: 38 props and two enemy models are arranged in an 8-column grid for free exploration.

### Asset Inspector

```sh
npm run inspector
```

Open <http://127.0.0.1:5174/>. The standalone asset inspector renders the selected model in the center with drag-to-orbit and wheel zoom controls (pitch is limited to above ground). The right panel has **Browse / Code / Guide** tabs:

- **Browse**: All 94 assets with live-rendered thumbnails (no image files), filterable by category or search. Action buttons below trigger character animations, weapon firing/reloading, or sound previews.
- **Code**: Displays the asset's actual source with line numbers and syntax highlighting, loaded through Vite's static `?raw` import.
- **Guide**: Agent-focused development documentation for adding props, character rigs, weapons, and sounds.

The inspector and game share the same rendering pipeline, materials, and model factories. Changes under `src/` appear immediately through hot reload. Implementation details and lessons learned are recorded in `docs/INSPECTOR.md`.


## Build and Preview

```sh
npm run check
npm run build
npm run preview
```

Build output is in `dist/`; the preview URL is <http://127.0.0.1:4173/>. `dist/` can be served by any static HTTP server. It should be opened over HTTP so ES modules and browser input work correctly.

## GitHub Pages Deployment

The repository has GitHub Pages enabled with **GitHub Actions** as the publishing source. The [deployment workflow](https://github.com/realskyrin/fps3ademo-saltline/actions/workflows/pages.yml) runs automatically on pushes to `main` and can also be started manually through **Run workflow**. The workflow checks the Pages configuration, runs `npm ci`, `npm run check`, and `npm run build`, then publishes `dist/`.

When using this workflow in another repository, first choose **GitHub Actions** under **Settings → Pages → Build and deployment → Source**, or the deployment endpoint will return 404.

## Making Changes

| File | Purpose |
| --- | --- |
| `index.html` | Page entry, canvas, and startup UI |
| `src/game.js` | Six-line startup entry that installs the prop registry and error capture before starting the game |
| `src/app/` | System assembly, main loop, startup UI, diagnostics, and benchmark mode |
| `src/vendor/three-r180.js` | Local copy of Three.js r180 with standard export names |
| `src/core/` | World/quality configuration, events, random numbers, math, common geometry, and fallback implementations |
| `src/render/` | Renderer, sky, shadows, post-processing, materials, textures, and shaders |
| `src/world/` | Physics, prop registry and modeling, levels, backdrop, ground, and water |
| `src/input/`、`src/player/`、`src/combat/` | Input, player, and combat hit detection |
| `src/weapons/`、`src/enemies/` | Weapon/enemy models, animation, and behavior |
| `src/audio/`、`src/effects/` | Sound synthesis, library, mixing, particles, and effects |
| `src/ui/`、`src/game/` | HUD, menus, settings, and mission flow |
| `src/ui.css` | Original HUD, menus, mobile layout, and animation |
| `src/fonts.css`、`public/fonts/` | Local copies of the original three font families |
| `vite.config.js` | Dev server, build, and source map configuration |
| `archive/original.html` | Original single file, byte-verified against the original published manifest |
| `archive/manifest.json` | Source, published version, original size, and SHA-256 |
| `docs/DEVELOPMENT.md` | Code locations and diagnostic entry points |
| `docs/VALIDATION.md` | Acceptance results for this restoration |
| `docs/REFACTOR_VALIDATION.md` | Code, scene, screenshot, and interaction regression results from the module split |
| `licenses/` | Three.js and font licenses |

**Source boundary:** The public link provides only a bundled `index.html`; it does not publish the pre-bundle multi-file source, original variable names, or source map. Locally, the restored artifact was reorganized into 66 ES modules, with readable names added for engine imports, major factory functions, and context parameters. Complex algorithm internals still use the original compressed local variable names. Module boundaries are locally reconstructed; generated source maps correspond to the current local files.

## Controls

| Action | Keys |
| --- | --- |
| Move / look | WASD / mouse |
| Fire / aim | Left mouse / right mouse |
| Reload / melee | R / F |
| Jump / sprint | Space / Shift |
| Crouch | C or Ctrl |
| Cut the relay | Hold E near a relay |
| Pause | Esc or P |

When the browser cannot lock the mouse, the original also supports holding and dragging the mouse to look or using the arrow / IJKL keys to aim and Enter to fire. Touch and controller support are inherited from the original; layouts are available in **CONTROLS**.

Settings are stored in the current browser's `localStorage` (`saltline.settings.v1`). Local-host and original-site browser storage are independent.

## Source Verification

Restoration date: 2026-11-10; published version: `1794242702-61c7`.

```sh
npm run verify:archive
```

Original size: 1,423,413 bytes. SHA-256:

```text
f7081ef7b2fde5880e3c58184c720b2aa3b9115efe58ff71b48f6820d4f16f90
```

The original retains its Google Fonts links; the local development entry uses downloaded fonts. Claude's page shell and injected runtime were not added to the local game.
