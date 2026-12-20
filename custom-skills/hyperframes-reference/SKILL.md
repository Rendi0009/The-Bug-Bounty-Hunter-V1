---
name: hyperframes-reference
description: HyperFrames HTML-to-video: GSAP animations, captions, voiceover, audio-reactive compositions, render
---

# HyperFrames (reference)
Plugin HeyGen v0.1.2 Apache-2.0. Write HTML, render video: compositions, GSAP animation, captions, voiceover/TTS, audio-reactive visuals, website-to-video capture. Skill: hyperframes, hyperframes-cli (init/lint/inspect/preview/render/transcribe/tts/doctor), hyperframes-registry (blocks/components), gsap, website-to-hyperframes.
## Relevansi
- Paling dekat dengan pipeline kita (HTML scene -> render vertikal): lint/inspect komposisi sebelum render, registry blocks buat title card/overlay/caption, GSAP timeline/easing/stagger.
- Script extract-audio-data.py dibaca sekilas, tidak disalin.
## Guardrail
- CLI install hanya di proyek yang diminta; registry blocks = kode pihak ketiga, vet sebelum wiring. TTS/transcribe bawaan cek biaya/API key dulu (free-only).

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
