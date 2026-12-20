---
name: dsrx-self-install-reel-reference
description: REFERENCE ONLY (paid APIs) — "job installs itself" reel from step photos animated start/end-frame (Deser/DSRX kit, ~$2/reel via Higgsfield/VidLab). Use free parts (photo prep, frame check, stitch, hook box) as methodology; do not run paid generation under free-only rule.
---

# DSRX Self-Install Reel (reference only — paid)

Source kit (downloaded + vetted 14 Dec 2026, user-approved): `~/workspace/video-kits/dsrx/extracted/self-install-reel-skill/self-install-reel/`. Zip in `~/workspace/video-kits/dsrx/zips/`.

## Why reference-only
Generation needs Higgsfield MCP/CLI or `VIDLAB_API_KEY`; ~$2/reel as claimed. Free-only: do not run generation; explicit user paid approval + cost quote first if ever.

## Methodology worth keeping (free/local parts)
- Ordered step photos → animate each pair (start+end frame) → stitch gapless → black "How to install / A ___" hook box → 1080x1920.
- Local scripts as reference: `prep.py` (order/upright/9:16 photos), `check.py` (frame-by-frame start/end match, jumps, dead time), `stitch.py`, `zoom.py` (close-up true to wide shot), `cost.py` (price every model before spending + receipt).
- Price-table-before-spend discipline applies to any future paid tool.

## Vet notes (14 Dec 2026)
Network only vidlab.ai/v1 (+ redirect fetch of generated content) with env key; subprocess ffmpeg/ffprobe/higgsfield CLI; no hardcoded keys/binaries (bundled TikTokSans font, OFL). Scripts not run.
