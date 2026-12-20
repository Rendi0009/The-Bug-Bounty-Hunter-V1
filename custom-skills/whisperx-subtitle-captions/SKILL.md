---
name: whisperx-subtitle-captions
description: Word-level subtitles/captions for shorts using Whisper/WhisperX alignment + FFmpeg burn-in. Use when making captioned vertical video.
---
# WhisperX subtitles
Pipeline: extract audio (ffmpeg 16kHz mono) -> transcribe (Whisper, language id/en) -> forced alignment for word timestamps -> group 2-4 words, max 2 lines, safe-area for 1080x1920 -> style bold sans, stroke/shadow, keyword highlight -> burn via ASS/libass or draw in renderer deterministically per frame.
QA: check sync at start/middle/end frames, no caption covering face/hands, spelling of names/terms fixed manually. Local/free only; do not upload user voice to public demos without explicit permission. Paid caption APIs skipped.
