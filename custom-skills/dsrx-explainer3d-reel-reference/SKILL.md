---
name: dsrx-explainer3d-reel-reference
description: REFERENCE ONLY (paid APIs) — Zack D Films style 3D explainer reel workflow and beat structure (Deser/DSRX kit, ~$2.60/video via VidLab + ElevenLabs). Use the free story-beat methodology for Detektif 777 scripts; do not run paid generation under free-only rule.
---

# DSRX 3D Explainer Reel (reference only — paid)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/zack-style-explainer-skill/explainer3d-reel/`. Zip in `~/workspace/video-kits/dsrx/zips/`.

## Why reference-only
Needs `VIDLAB_API_KEY` (15–20 3D stills + Seedance clips) and `ELEVENLABS_API_KEY` (narrator with word timings); ~$2.60/min as claimed. Free-only rule: do not run; only with explicit user paid approval, quote cost first.

## Methodology worth keeping (free)
- Beat structure: hook "what happens if…" → neighbor who laughs → "But…" → "You see," → "That's why" → twist. Maps well to Kasus scripts (hook → skeptis → tapi → buktinya → makanya → penutup).
- Cast sheet + matching scenes, word-timed white captions, fast whip cuts, slow camera moves, music/whooshes generated in code for $0 (`scripts/sound.py`, `build.py` local edit reference).
- `story.md` beat rules + `ideas.md` 24 ideas; example bunker plan with prompts/receipt in `examples/shipping-container-bunker/`.
- Do not copy Zack D Films' actual videos/branding; format mechanics only, original art.

## Vet notes (14 Dec 2026)
Network only vidlab.ai/v1 + api.elevenlabs.io with env keys; subprocess ffmpeg/ffprobe; no hardcoded keys/binaries. Scripts not run.
