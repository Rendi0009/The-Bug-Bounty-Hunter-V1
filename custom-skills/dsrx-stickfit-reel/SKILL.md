---
name: dsrx-stickfit-reel
description: A-vs-B comparison reel with two faceless mannequins side by side, rendered locally for $0 with Python + Blender (Deser/DSRX kit). Week counter ticks up, result bars grow, verdict chip lands with source. Use for gym A-vs-B or any two-option comparison format (e.g. account A vs B).
---

# DSRX StickFit Reel (free, local — needs Blender)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/stickfit-reel-skill/stickfit-reel/` — read its `SKILL.md` there for plan schema. Zip kept in `~/workspace/video-kits/dsrx/zips/`.

## Format
- Two pearl-white faceless mannequins under spotlights do the same thing two ways (light vs heavy, full vs half), two-tone headline question, "Week 1 of 8" counter, growing result bars, TIE / X WINS verdict + study source.
- Python poses every frame (IK), Blender renders figures/plates/spotlights, code draws every word (text never breaks). 1080x1920 30fps with sound.
- Examples: `examples/light-vs-heavy/`, `examples/full-vs-half/` with plan.json + sheet/cover.

## Requirements / local notes
- **Blender NOT installed in VM** (checked 14 Dec 2026) — install only with user approval when a render is actually requested; it is heavy. Also Python3 + numpy + Pillow, FFmpeg.
- No AI image/video model, no API key, $0. Music/SFX generated in code (`scripts/music.py`).

## Vet notes (14 Dec 2026)
Text-only vet: no network, env read only `BLENDER` path, subprocess ffmpeg/ffprobe/python/Blender, no hardcoded keys, no binaries (bundled Inter font, OFL). Scripts not run during vet.

## Adaptation
A-vs-B frame fits Detektif 777 evidence format (akun A vs akun B, sebelum vs sesudah fix) even without Blender — reuse headline/counter/bars/verdict layout in our code-drawn pipeline.
