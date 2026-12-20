---
name: dsrx-ai-ugc-reference
description: REFERENCE ONLY (paid APIs) — AI UGC talking-head/reaction/persona workflow measured against real creators (Deser/DSRX kit, VidLab + ElevenLabs). Use real-creator-numbers methodology only; never impersonate real people; do not run paid generation under free-only rule.
---

# DSRX AI UGC (reference only — paid)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/ai-ugc-skill/ai-ugc/`. Zip in `~/workspace/video-kits/dsrx/zips/`.

## Why reference-only
Needs `VIDLAB_API_KEY` + `ELEVENLABS_API_KEY`, heavy unpinned Python deps (`scripts/requirements.txt`: numpy/scipy/soundfile/Pillow/opencv-contrib/praat-parselmouth/mediapipe) and a MediaPipe face-model download from storage.googleapis.com. Free-only: do not install/run; explicit user paid approval first.

## Guardrails
- Personas must be original/fictional or the user's own likeness with consent. Never face-swap or voice-swap a real creator/idol to imply they said something (user's roleplayer ethics: don't claim to be the real idol).
- AI-generated talking people must not be presented as real testimonials.

## Methodology worth keeping (free)
- `references/real-creator-numbers.md`: measured speed, pauses, pitch, head tilt, blinks — targets that make narration/talking-head feel human; apply to narrator pacing.
- Talking-head recipe order: start frame → script → word-by-word direction → takes → voice → pause cuts → dry phone-mic sound → iPhone filter (`scripts/iphone/iphone_pass.py` local reference).
- Quote price before anything paid runs.

## Vet notes (14 Dec 2026)
Network only vidlab.ai/v1, api.elevenlabs.io, one Google storage model URL; env keys only; one `eval()` on ffprobe frame-rate string in talking/build.py (local probe output, note if ever run); no hardcoded keys/binaries. Scripts not run.
