---
name: bebas-render-muse
description: Local vertical 1080x1920 explainer render Python+Pillow+ffmpeg, no external AI video service (dropjoin/bebas-render-muse). Use when AI video region-blocked and fast script video needed.
---
# bebas-render-muse (adaptasi dropjoin/bebas-render-muse, vetted 2026-12-16)
brief.json (channel,duration,audio,character,captions,music,scenes text/sub) -> render.py -> MP4 1080x1920 30fps H264 CRF19. Hook 0-2s anomali, 2-5s pertanyaan, mekanisme inti, payoff+komentar. Teks besar, hindari 250px bawah (UI Shorts). Maskot prosedural + mulut ikut amplitudo narasi.
Jujur: ini renderer prosedural, bukan AI video, tidak membuka blokir region layanan lain. Kualitas visual sederhana — untuk Upin/Web3 pakai pipeline utama; ini fallback cepat. Verifikasi ffprobe + frame tengah.
