---
name: gemini-api-skills-reference
description: Gemini API skills reference (google-gemini/gemini-skills) — pola pakai Gemini API/SDK/CLI untuk teks, chat, gambar, video Omni, musik Lyria, TTS/transkripsi, Live API, dan Genie 4 world. Use when user asks to build/call Gemini API, generate media with Gemini models, or compare Gemini model routing. Reference-only until user provides API key via Secure Vault and approves cost.
---
# Gemini API skills (reference adaptation, vetted 2026-12-17)

Source: https://github.com/google-gemini/gemini-skills — Apache-2.0, official google-gemini org (disclaimer: not an officially supported Google product), commit 657b8b7 at vet time. Vetted by reading README + all 5 SKILL.md as text only; no upstream code was installed or run, no API key entered. Paraphrased pattern, not a verbatim copy.

## Isi repo (5 skill)
- `gemini-api-dev` — SDK Python/TypeScript: teks, multi-turn chat, streaming, function calling, structured output, keputusan terkalibrasi, generate/edit gambar (Nano Banana), musik (Lyria), transkripsi, TTS/voice design, Deep Research, managed agents, guardrail model deprecated.
- `gemini-api-cli` — panggil Gemini API dari shell untuk generate media, analisis file/YouTube, transkripsi, Deep Research, sandbox agent, scripting JSON.
- `gemini-live-api-dev` — real-time audio/video dua arah (Live Interactions WebRTC/WebSocket + BidiGenerateContent), token ephemeral, VAD, terjemahan/transkripsi live.
- `gemini-omni-flash-api` — video generatif Omni Flash: text-to-video, first/last frame, ekstensi, edit video, reference-to-video; ada script Python + ffmpeg di upstream (jangan jalankan tanpa vet ulang + izin).
- `genie-4-live-world` — dunia 3D/video interaktif real-time Genie 4 via Live Interactions, kontrol keyboard, steering di tengah sesi.

## Pola yang berguna
- Routing dulu: kerja shell/script sekali jalan → CLI; kode aplikasi → SDK; suara/video real-time → Live; klip video offline → Omni; dunia interaktif live → Genie. Jangan campur permukaan API.
- Model ID dan ketersediaan berubah cepat — selalu verifikasi model/tier/harga terkini di docs resmi sebelum menulis kode atau menjanjikan hasil; jangan percaya daftar model dari ingatan/skill ini.
- Klien browser/mobile tidak boleh memegang API key utama: backend yang mint token ephemeral berumur pendek dan terikat sesi.
- Sesi live berbayar harus ditutup eksplisit agar billing berhenti; disconnect saja belum tentu menghentikan sesi server.
- Media besar: siapkan/kompres dulu (ffmpeg lokal), perhatikan batas ukuran payload dan batasan regional untuk upload video.
- Output media bisa membawa watermark/provenance (SynthID/C2PA) — jangan janjikan bisa dihilangkan.

## Guardrails (do not cross)
- Reference-only untuk Cartiman: butuh GEMINI_API_KEY dan banyak model paid-tier only (mis. Nano Banana 3, Lyria 4, Live 1/Duplex, Genie 4 ~$6/menit menurut upstream). Free-only rule berlaku: cek tier gratis + kuota + biaya dulu, jangan pernah jalan berbayar tanpa keputusan eksplisit user.
- API key hanya lewat Secure Vault, tidak pernah di chat/file/env yang dicetak. Waspada env var yang menimpa kredensial tersimpan dan membilling project lain — verifikasi sumber auth aktif sebelum call.
- Jangan install CLI/SDK/script upstream (termasuk pola install script dari internet) tanpa vet ulang + izin eksplisit; jangan jalankan script video upstream apa adanya.
- Voice replication/design hanya dengan consent pemilik suara; jangan kloning suara selebriti/orang lain.
- Prompt/file yang dikirim ke Gemini API = data keluar ke Google: jangan kirim data pribadi/rahasia user tanpa kebutuhan jelas + izin; ingat retensi interaksi berbeda per tier.
- Sesi AV live selalu-on bisa merekam orang sekitar: beri tahu dan minta consent sesuai hukum.
