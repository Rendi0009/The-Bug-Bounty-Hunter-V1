---
name: deepfacelive
description: Reference for DeepFaceLive (iperov) — real-time face swap for PC streaming/video calls. Use only to understand how real-time face swaps work (e.g. when evaluating liveness/KYC verification); not a bounty tool.
---

# DeepFaceLive (iperov)

https://github.com/iperov/DeepFaceLive — real-time face swap for PC streaming or video calls. GPL-3.0, created Dec 2020, 31,017 stars, 1,443 forks, 328 commits, 35 releases. **Archived — no longer maintained.** Local clone: `~/workspace/bug-bounty-reports/deepfacelive/` (2.5 GB, 696 files, cloned 6 Dec 2026; 1.2 GB of that is `modelhub/` ONNX/torch models).

## What it does

- **Face Swap (DFM)** — swap your face from a webcam or video using trained face models. Public model library ships with fictional people plus real celebrities (Keanu Reeves, Jackie Chan, Mr. Bean, Joker, etc.).
- **Face Swap (Insight)** — swap a face using a single photo.
- **Face Animator** — control a static face picture using video or your own face from the camera; ~25 fps needs ~35 TFLOPS GPU. Quality is not the best and needs fine face matching/tuning per face pair.
- Train your own face model with DeepFaceLab (sister project by the same author).

## System requirements

DirectX12-compatible GPU (RTX 2070+ / Radeon RX 5700 XT+ recommended), modern CPU with AVX, 4 GB RAM, 32 GB+ paging file, Windows 10 (Linux build info exists). Standalone portable builds were distributed via Yandex Disk / Mega (DirectX12 build for NVIDIA/AMD/Intel, NVIDIA build for NVIDIA only).

## Red-flag check (6 Dec 2026)

CLEAN: no webhooks, no Discord/Telegram callbacks, no ngrok/pastebin exfiltration across 305 Python files. Standard open-source ML app — it processes webcam/video locally.

## Rules — hard limits

- **Not a bounty tool.** The only legitimate security use is understanding how real-time face swaps work — e.g. when a target relies on video-based identity verification (liveness checks, KYC), knowing that tools like this exist shapes what counts as a finding.
- **Never use it to impersonate a real person** — video-call impersonation, fraud, or non-consensual imagery of real people is abuse, not research. The repo's own disclaimer says its public models are fictional people (similarities accidental) except Keanu Reeves.
- Archived and unmaintained: expect bit-rot, no security fixes, and stale dependencies if you ever run it.
