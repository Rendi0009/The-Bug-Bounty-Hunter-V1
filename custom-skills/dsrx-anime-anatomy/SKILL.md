---
name: dsrx-anime-anatomy
description: Anime anatomy muscle explainer video rendered 100% in code locally for $0 (Deser/DSRX kit). Canvas athlete in Chrome, muscles light up in color as narrator names them, leader-line labels, word-by-word captions, camera moves, FFmpeg MP4. Use for gym/fitness explainers or adapting the light-up-label format to other labeled-diagram explainers.
---

# DSRX Anime Anatomy (free, local)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/anime-anatomy-skill/anime-anatomy/` — read its `SKILL.md` there for full plan schema before rendering. Zip kept in `~/workspace/video-kits/dsrx/zips/`.

## Format
- One episode = one JSON plan (`examples/shoulders.json`, `examples/arms.json`). Beats = spoken line + shot; voice timing drives captions and shot cuts, never type seconds.
- Output 1920x1080 30fps (horizontal format; pad to 9:16 with ffmpeg if needed). 20–30s per example, longer = more beats.
- Hook in first second, one muscle group per video numbered as a series, one fixed color per muscle, light it on the spoken word, name-then-split labels, picture changes every 1–2s, captions all-caps word-by-word (gold key word, red for "not/stop"), end on a 3-word rule title card.

## Requirements / local notes
- Node 20+ (VM has v24), Chrome/Chromium (use `CHROME_PATH=~/workspace/tools/chrome-headless/chrome-wrap.sh` like reel-skills), FFmpeg with libx264.
- Voice: `say` (Mac) or `espeak-ng` (NOT installed in VM) — use `--audio <own recording/TTS>` or `--silent` + mix our usual Indonesian narrator TTS in post. Keep narrator voice consistent with Kasus series.
- One pinned dep: playwright-core 1.66.0. Install only when user asks to render: `npm ci --ignore-scripts --no-audit --no-fund` inside a copy of the kit, not in custom-skills.
- Preview first: `--sheet` contact sheet, `--still <sec>`, half-size silent draft, then final.

## Vet notes (14 Dec 2026)
Text-only vet: no network calls, no env/credential reads except `CHROME_PATH`, subprocess only local Chrome/FFmpeg/voice, no hardcoded keys, no binaries (bundled Bebas Neue font, OFL). Scripts not run during vet.

## Adaptation
The light-up-on-the-word + leader label mechanic transfers to Detektif 777 labeled diagrams (e.g. anatomy of an IDOR request, parts of a URL lighting up as named) — original code-drawn art only, no copied footage.
