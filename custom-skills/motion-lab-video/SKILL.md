---
name: motion-lab-video
description: Motion Lab (berlinify/motion-lab) video-in-code — Remotion + Motion Canvas + Satori pipelines, footage analyze/transcribe/highlights, raster-to-svg, deterministic frame rules for smooth 9:16 video
---

# Motion Lab — video in code (adaptasi berlinify/motion-lab)

Sumber: github.com/berlinify/motion-lab (link user "berlinify/moti" terpotong; repo aslinya motion-lab), dicek 15 Des 2026. Repo kena execution-risk check: script/installer upstream TIDAK dijalankan/disalin; ini adaptasi pola parafrase orisinal. 16 skill di dalamnya: 4 custom (video-analyze, video-transcribe, video-highlights, raster-to-svg) + 12 resmi Remotion (sudah ada ringkasannya di skill remotion-reference).

## Tiga pipeline, satu package.json
- **Remotion** (React → MP4): output utama — promo branded, ikon animasi loop, video caption, highlight reel sosial. GSAP + three.js/React Three Fiber jalan di dalam komposisi Remotion.
- **Motion Canvas** (generator scene → frame/MP4): animasi 2D explainer code-driven, editor sendiri (Vite). JSX runtime beda dari React — jangan import komponen React ke scene Motion Canvas.
- **Satori + resvg** (JSX → SVG → PNG): thumbnail/title card/overlay statis buat dimasukkan ke pipeline video. Satori cuma subset flexbox: tiap div multi-child wajib `display:flex`; font ttf/otf/woff, BUKAN woff2.

## Aturan deterministik (inti anti-patah/jitter)
Remotion render frame tidak berurutan, paralel di banyak tab headless. Maka:
1. **Tiap frame fungsi murni dari nomor frame** (`useCurrentFrame()` / `renderAt(t)` kita). Dilarang: wall-clock, requestAnimationFrame, CSS transition/animation, timer jalan sendiri. Di preview kelihatan benar, di render final rusak/jitter. Ini persis penyakit putaran Upin v6–v11 versi lain: gerak harus dihitung dari t, bukan dari state yang jalan sendiri.
2. **GSAP di Remotion**: timeline `paused`, tween dibangun di layout-effect pertama, `tl.seek(frame/fps)` di layout-effect KEDUA sesudahnya. Seek saat render = frame kosong.
3. **three.js/R3F di Remotion**: pakai ThreeCanvas khusus Remotion, gerak dari interpolasi frame, bukan useFrame. Headless WebGL butuh renderer ANGLE. Environment preset HDRI = download CDN saat render (offline = hitam) — hindari, pakai lighting lokal.
4. Aset di folder public, referensi staticFile. Verifikasi: render still di frame yang perubahannya kelihatan lalu LIHAT PNG-nya (tidak ada test suite); typecheck sebelum commit.

## Bentuk promo (pola komposisi)
- Backdrop kontinu di LUAR TransitionSeries scene, jadi background tidak pernah cut saat transisi.
- Transisi blur-zoom spring ~0,4 detik antar scene.
- Matematika durasi: jumlah panjang scene dikurangi overlap transisi = durationInFrames komposisi. Cek ini tiap nambah scene.
- RevealText: teks muncul per-glyph spring/blur. Captions: highlight per kata, halaman caption sadar RTL/LTR.
- Ikon garis loop seamless 512×512; render transparan WebM alpha (vp9 + yuva420p) buat overlay.
- calculateMetadata: ukuran/fps/durasi komposisi diturunkan dari file input (video caption, EDL highlights).

## Workflow footage (4 skill custom)
- **video-analyze**: probe teknis, shot/scene cut, gerak+brightness per shot, loudness, peak/silence audio, transkrip opsional dipetakan ke shot → summary + timeline chart + contact sheet berlabel + JSON. Script bikin bukti yang bisa DILIHAT; keputusan editorial tetap manusia/agent. Proxy H.264 30fps konstan biar seek frame-accurate. Butuh ffmpeg full build (scdet/silencedetect/ebur128/drawtext), bukan ffmpeg mini bawaan Remotion.
- **video-transcribe**: whisper.cpp lokal CPU, tidak upload, tanpa API key. Output caption per kata (JSON Remotion/SRT/VTT/TXT/MD bertimestamp), VAD Silero, filter halusinasi, normalisasi huruf. Model besar ~2,7× realtime di 8 core — tes range 60 detik dulu. Buat kita: ganti bahasa ke id, prompt berisi nama brand/istilah (Detektif 777, Web3) biar ejaan benar.
- **video-highlights**: analyze → look → plan → fit → check → render. Plan JSON: format (9:16 default), target detik EXACT, klip in/out + focus point, narasi/musik/judul/transisi opsional. Fitter: regangkan foto dulu, lalu trim/extend klip dalam batas sumber, lalu buang klip prioritas rendah — hasil tepat targetSeconds sampai frame. Render EDL: reframe cover/blur, Ken Burns foto, judul RTL-aware, ducking narasi, caption. Cek still sebelum render penuh.
- **raster-to-svg**: kuantisasi warna → trace tiap layer warna (potrace, mask upscale+smooth) → skor akurasi lawan sumber (diff struktural + ΔE) + preview diff. Output SVG berlapis satu path per warna + modul TS {VIEWBOX, LAYERS} yang bisa dianimasi per layer. Buat kita: logo/ikon Upin jadi path animatable, bukan gambar tempel. Akurasi itu angka + gambar diff, bukan tebakan.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3 9:16: backdrop marun/cream kontinu di luar scene, transisi blur-zoom, caption highlight per kata sinkron narasi Ardi, still-check tiap scene sebelum render penuh.
- Putaran Upin: mesh GLB diputar fungsi murni sudut(t) di ThreeCanvas/Three.js lokal (nyambung skill Finn + Voxa3D + threejs-game-skills) — bukan morph 2D, bukan timer.
- Highlight dari footage asli (mis. rekaman layar kasus): pipeline analyze→plan→fit exact-length 9:16.
- Thumbnail/title card: Satori JSX→PNG 1280×720 (atau 720×1280), ingat aturan flex + font woff.
- Version pin: semua paket remotion/@remotion/* versi exact sama; React ~19.2 (R3F v9); Vite ^5 buat Motion Canvas. Upgrade Remotion = bump semua bareng.
- Free-only: render lokal saja; Remotion SaaS/Lambda berbayar dan API transkripsi berbayar jangan dipakai tanpa izin user (whisper lokal gratis). Cek lisensi Remotion sebelum komersial.
