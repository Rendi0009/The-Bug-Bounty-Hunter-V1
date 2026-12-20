---
name: game-studio-reference
description: OpenAI Game Studio plugin reference for browser games — stack routing (Phaser 2D default, Three.js, React Three Fiber), sprite and GLB asset pipelines, HUD/UI, and playtest QA. Use when planning or building a browser game.
---

# Game Studio Reference (OpenAI plugins)

Source: https://github.com/openai/plugins/tree/main/plugins/game-studio
Vetted text-only 14 Dec 2026, commit 31d70cc1dabdeb08f4e12e9b2209de4d262e7f96 (2026-12-10), plugin v0.1.2, MIT, author OpenAI. Not installed/run.
Contents: 9 skills, 17 reference docs, 3 local Python/Pillow sprite scripts (build edit canvas, normalize strip, preview sheet — local files only, no network/credentials/env/subprocess found), no package.json or install script. External URLs are documentation links only (Three.js, Rapier, glTF, Babylon, PlayCanvas, Blender).

## Routing (upstream skills)
- `game-studio` — umbrella entrypoint: stack selection + workflow planning. Default 2D Phaser unless user explicitly asks 3D/Three.js/R3F/shader/WebGL-first.
- `web-game-foundations` — architecture first: simulation state owned outside renderer, text UI in DOM not canvas, shipped 3D assets default GLB/glTF 2.0.
- `phaser-2d-game` — main 2D execution: Phaser + TypeScript + Vite, scenes/input/cameras/sprite animation/DOM HUD.
- `three-webgl-game` — non-React 3D: plain Three.js, imperative scene control, GLB, physics (Rapier), WebGL debugging (SpectorJS).
- `react-three-fiber-game` — React-hosted 3D: R3F + Drei + React Rapier/Postprocessing; prefer when app shell already React.
- `web-3d-asset-pipeline` — GLB/glTF shipping: Blender cleanup/export, collision/LOD, compression (glTF Transform), texture packaging, runtime validation. Engine-agnostic.
- `sprite-pipeline` — 2D sprite animation: one approved anchor frame + whole-strip generation (frame-by-frame drifts), anchor/scale normalization, preview sheet.
- `game-ui-frontend` — HUD/menus/overlays: readable thematic UI, protect playfield, canvas/WebGL world + DOM text UI.
- `game-playtest` — playtest/QA: boot, input, scene transitions, HUD readability, screenshot-based verification, structured issue-finding.

## References worth re-reading upstream
engine-selection, phaser-architecture, three-webgl-architecture, threejs-stack/starter, react-three-fiber-stack/starter, rapier-integration-starter, gltf-loading-starter, web-3d-asset-pipeline, sprite-pipeline, three-hud-layout-patterns, frontend-prompts, playtest-checklist, webgl-debugging-and-performance, alternative-3d-engines (Babylon/PlayCanvas).

## Guardrails
- Reference methodology only in this workspace; upstream scripts were not run. If sprite scripts are ever needed, re-vet the exact files first and run only on local user assets.
- No paid assets/services assumed; keep free-only unless user approves.
