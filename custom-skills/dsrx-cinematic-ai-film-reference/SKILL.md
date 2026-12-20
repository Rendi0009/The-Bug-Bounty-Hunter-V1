---
name: dsrx-cinematic-ai-film-reference
description: REFERENCE ONLY (paid APIs) — photoreal cinematic AI short film workflow, twist ending, cast sheet, film-look edit (Deser/DSRX kit, ~$1.40/film via VidLab + ElevenLabs). Use only for story/format methodology; do not run paid generation under free-only rule.
---

# DSRX Cinematic AI Film (reference only — paid)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/cinematic-ai-film-skill/cinematic-ai-film/`. Zip in `~/workspace/video-kits/dsrx/zips/`.

## Why reference-only
Needs `VIDLAB_API_KEY` (stills/clips, gpt-image-2 + Seedance) and `ELEVENLABS_API_KEY` (voices); ~$1.40 per 50s film as claimed. User rule: free-only — never run, never ask user to paste keys in chat. Run only if user explicitly approves paid spend in plain words.

## Methodology worth keeping (free to apply)
- Micro-story: one place, 2–4 people, one small kindness/conflict, last line flips it; no intro, hook immediately.
- Cast sheet first so the same faces hold across ages/scenes; shot list before generation; cost quote before spend + receipt ledger after (good discipline for any paid work).
- Film look in code: soft blacks, warm halation, grain, vignette, small serif subtitles, score ducked under dialogue (`scripts/build.py`, `sound.py` are local FFmpeg/Pillow/numpy — readable as reference).
- Example plan/prompts/receipt in `examples/first-ones-free/`.

## Vet notes (14 Dec 2026)
Network only to vidlab.ai/v1 and api.elevenlabs.io with env keys; subprocess ffmpeg/ffprobe; no hardcoded keys; no binaries. Scripts not run.
