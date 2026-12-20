---
name: clipyyy-reference
description: clipyyy open-source AI video clipper — long video/podcast to vertical Shorts/Reels/TikTok with Whisper transcription, LLM moment selection, face-tracking reframe, animated word captions. Use when clipping long footage into shorts.
---

# clipyyy (reference adaptation)

Source: github.com/T3-Venture-Labs-Limited/clipyyy, MIT, commit fb45e2b (2026-11-05). Upstream code not copied/run; install only on explicit user instruction.

## Pipeline
1. Source: local file or yt-dlp URL (1080p max).
2. Transcribe locally: faster-whisper, word timestamps, 90+ languages, CPU ok.
3. Select: LLM ranks standalone moments by hook/value/clarity, snapped to sentence boundaries; returns title/caption/hashtags/B-roll ideas, length-checked.
4. Edit plan: split into shots, optional Pexels B-roll.
5. Reframe: MediaPipe face tracking crop to 9:16 / 4:5 / 1:1.
6. Render: ffmpeg, original audio, burned animated word-by-word captions (bold/highlight/minimal).
Steps checkpoint; failed runs resume (`retry --from select` keeps transcript). JSON CLI (`clip --count --min --max --aspect --style --instructions --json`) + local web UI.

## Guardrails (ours, override upstream)
- Free-only: tool is MIT/no watermark, but clip selection needs an OpenRouter API key (~$0.01/hour video with fast model). Paid API = only with explicit user approval and key via Secure Vault, never pasted in chat, never printed/logged. Prefer free models if available.
- NEVER use `ytdlp_cookies_from_browser` — browser session cookies are credentials; do not export/feed them to yt-dlp. If YouTube bot-blocks, wait/retry or use own local file.
- Copyright: clip only own/licensed footage. Clipping others' videos risks copyright strikes and monetization rejection.
- Publish (Buffer/S3 auto-post) only when user explicitly asks to post that clip to those channels. Buffer/Pexels/S3 keys are credentials in local SQLite — protect data folder, never expose web UI (no login) beyond localhost.
- Transcript text + video title go to the chosen model provider; video stays local. No sensitive/private recordings to cloud LLM without user OK.
- Relevant for Detektif 777: turn own long recordings into Shorts; caption style + hook ranking; batch queue.
