# Development Guide

The current code consists of 66 ES modules. `src/game.js` only performs the one-time initialization imports and calls `startGame()`. The engine version, rendering parameters, shaders, level, physics, input, and gameplay preserve the original behavior.

## Where to Start

| File/Directory | Responsibility and Main Interfaces |
| --- | --- |
| `app/runtime.js` | `startGame`: creates context, initializes systems in order, and drives the main loop |
| `app/boot-screen.js`, `diagnostics.js` | Loading progress, error capture, and fatal-error display |
| `core/config.js` | `WORLD_BOUNDS`, `SUN_LIGHT`, `SKY_COLORS`, `PLAYER_DIMENSIONS`, and `QUALITY_PRESETS` |
| `core/events.js`, `random.js`, `math.js` | `createEventBus`, `createRandom`, `clamp`, `lerp`, `smoothstep`, and `damp` |
| `core/geometry.js` | Shared geometry, beveling, transforms, colors, and static batching |
| `render/renderer.js` | `createRenderer`: scene, camera, lighting, resize, and render passes |
| `render/sky.js`, `shadows.js`, `postprocessing.js` | Sky shaders, soft shadows, and post-processing |
| `render/materials/` | `materials.js` creates materials; `catalog.js` defines material data; `surface-shaders.js` and `textures.js` generate surfaces/textures |
| `world/physics.js` | `createPhysics`: collisions, raycasts, and navigation |
| `world/props/` | Prop dimensions and registry, shared geometry, and basic, detailed, actor, and cargo models |
| `world/level/` | `createLevel` and helpers for building and object placement |
| `world/backdrop/` | `createBackdrop`: distant geometry, cranes, ships, and sky |
| `world/ground/` | `createGround`: ground, asphalt, puddles, and water |
| `input/input.js` | `createInput` and `KEY_BINDINGS`: keyboard/mouse, touch, and controller |
| `player/player.js` | `createPlayer` and `PLAYER_MOVEMENT`: movement, jumping, camera, health, and recoil |
| `combat/combat.js` | `createCombat`: raycast hits, damage, and kill statistics |
| `weapons/` | `weapon.js` manages state, firing, and reloads; `geometry.js` models the weapon; `rig.js` assembles and animates it |
| `enemies/` | `enemies.js` manages spawning/recycling and `ENEMY_TUNING`; `models.js` builds models; `walker.js` and `drone.js` define behavior |
| `effects/` | `effects.js` creates and updates effects; `particles.js` handles textures/particles; `pools.js` provides reusable pools |
| `audio/` | `synthesis.js` synthesizes audio; `music.js` handles music; `library.js` contains the sound library; `audio.js` schedules and mixes audio |
| `ui/hud.js`, `ui/menus.js`, `ui.css` | HUD, captions, menus, settings, controls, and layout |
| `game/flow.js` | `createGameFlow` and `GAME_FLOW`: three-relay mission, waves, extraction, pause, death, and results |

Common changes can be made directly in these locations: movement speed is in `PLAYER_MOVEMENT`, quality presets in `QUALITY_PRESETS`, mission pacing in `GAME_FLOW`, bindings in `KEY_BINDINGS`, and enemy parameters in the corresponding enemy modules.

## Dependencies and Runtime Context

```text
game.js
  ├─ world/props/register.js  → 按原顺序安装道具 builder
  ├─ app/diagnostics.js       → 安装错误捕获
  └─ app/runtime.js           → startGame → context → 各系统 → 主循环

vendor/three-r180.js ← core ← 各系统
```

Module dependencies have no cycles. System factories use explicitly imported functions/constants and access other running systems through `context`; `window.__G` remains as a diagnostics entry point. New logic should communicate through `context` or `context.events` rather than adding more browser globals.

Initialization order is centralized in `app/runtime.js` and follows the original sequence: render, materials, physics/props/input, level, backdrop, ground, effects, audio, player/combat, weapon, enemies, HUD, and game flow. Model construction, random calls, and main-loop update order also follow the original.

Prop registration has an override hierarchy: basic builder → detailed builder → actor builder → cargo builder. `world/props/register.js` preserves this order; the remaining builder files only export implementations. When adding a prop, update `PROP_SIZES` in `registry.js`, then explicitly import and register the builder in `register.js`.

The engine is a verified local r180 implementation in `vendor/three-r180.js` and can be imported with standard names:

```js
import { Vector3, Mesh, Group } from "../vendor/three-r180.js";
```

This example path applies from the first subdirectory below `src/`. Do not install another copy of `three`; continuing to use the local exports avoids mixing versions and instances.

Complex procedural modeling, shaders, and audio synthesis still retain some original short variable names, while major factories and engine types use semantic names. Changing one feature usually only requires editing the corresponding system file.

## Original Diagnostic Interfaces

These interfaces are built into the game and are useful in browser developer tools:

```js
window.__ready;    // 至少完成两帧渲染
window.__fatal;    // 启动错误
window.__errors;   // 捕获的错误
window.__stats();  // 渲染统计、FPS、游戏状态
window.__G;        // 运行中的游戏上下文
```

`__G` contains objects such as `game`, `player`, `weapon`, `enemies`, `level`, `render`, `audio`, `physics`, `input`, and `events`. Do not treat these as a new persistent storage format.

## Original Debug Parameters

| URL | Purpose |
| --- | --- |
| `/?q=low` | Low quality |
| `/?q=high` | High quality |
| `/?seed=4207` | Fixed procedural random seed |
| `/?autostart=1` | Skip title/intro and enter gameplay directly |
| `/?noaudio=1` | Disable the audio module |
| `/?bench=1` | Original flythrough benchmark and frame-time panel |
| `/?shot=1&q=test&seed=4207&dt=0&noaudio=1&cam=-32,1.68,6,0,1.68,6` | Fixed-time, seed, and camera scene used by regression tests |

Initial quality is also affected by saved settings. Acceptance tests should record both the URL and settings. GPU performance should not be compared directly across machines.

## Build Details

Vite writes the entry point, ES modules, CSS, and fonts to `dist/`. Source files are already modularized, and the production build is bundled and optimized by Vite. The complete engine makes the output chunk exceed Vite's default size warning, but this does not affect build success.

```sh
npm run check            # 检查所有模块的语法、导入/导出、循环依赖和归档完整性
npm run build            # 构建生产版本
npm run verify:refactor  # 可选：核对本次拆分与原始归档的代码等价性
```

`verify:refactor` uses `scripts/refactor-map.json` to map module statements back to the original archive, checking expressions, constants, shaders/templates, local bindings, and statement coverage. It permits module-boundary differences, in-scope identifier renames, and empty if wrapper blocks that do not change logic. It is used to prove this migration; **it is expected to fail after intentional gameplay changes**, so it is not included in the regular `check` and should not require rewriting the original archive for continued development.

Dependency versions are locked in `package-lock.json`. The complete restoration record is in `archive/manifest.json`; font download sources and per-file summaries are in `archive/font-manifest.json`.
