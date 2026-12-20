---
name: dsrx-in-this-town
description: "In this town" vertical 3D cartoon story short rendered locally in code for $0 (Deser/DSRX kit). Block characters, animal reveals, coins, one-word captions, narration, Three.js town in Chrome + FFmpeg. Use for game-style story shorts or one-strange-rule narrated explainers.
---

# DSRX In This Town (free, local)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/in-this-town-skill/in-this-town/` — read its `SKILL.md` there for the episode JSON schema. Zip kept in `~/workspace/video-kits/dsrx/zips/`.

## Format
- One strange town rule → narrated 3D cartoon (examples: `examples/animals.json` 45s food-throwing, `examples/payday.json` penguins paying rent).
- All models, poses, lighting, camera moves, particles, captions, music built in code. Deliver MP4 + editable story JSON.
- Vertical 1080p output, one-word captions synced to narration.

## Requirements / local notes
- Node 20+ (VM v24), Chrome/Chromium (`CHROME_PATH=~/workspace/tools/chrome-headless/chrome-wrap.sh`), FFmpeg. Deps pinned: puppeteer-core 24.25.0, three 0.180.0 — `npm ci --ignore-scripts` in a working copy only when user asks to render.
- Local narration in `scripts/sound.mjs`; if its voice path needs espeak-ng (not in VM), render silent/own-audio and mix our Indonesian narrator TTS, consistent with Kasus series. No fake mouth-flap animation (user rejected it).
- Preview shots/stills before full render; headless WebGL can be slow (Astra lesson) — test one still first.

## Vet notes (14 Dec 2026)
Text-only vet: no network/API keys, no credential env reads, local Chrome/FFmpeg subprocess only, no binaries. Scripts not run during vet.

## Adaptation
One-rule town = strong Detektif 777 explainer frame ("Di kota ini, siapa pun bisa ganti nomor rumah orang lain…" for IDOR) with consistent code-drawn scenes; keep visual style consistent across scenes (user rejected mixed styles).
