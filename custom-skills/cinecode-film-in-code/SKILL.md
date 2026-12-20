---
name: cinecode-film-in-code
description: Cinecode (sarpstar/cinecode) films written in code — Quick/Film mode, beat sheet + director card, deterministic frame functions, camera vocabulary, sound design -14 LUFS, QC gates for smooth 9:16 video
---

# Cinecode — film ditulis pakai kode (adaptasi sarpstar/cinecode)

Sumber: github.com/sarpstar/cinecode (link user "sarpstar/cinec" terpotong; repo aslinya cinecode), MIT, dicek 15 Des 2026. Script/installer upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Inti: bukan model video generatif — agen menulis naskah, membangun tiap frame pakai kode (Canvas 2D / three.js WebGL di headless Chrome), mendesain suara, menyerahkan MP4 jadi. Render lokal, tanpa layanan berbayar wajib.

## Dua mode × dua tujuan (tanya dulu, rekomendasikan satu)
- **Quick mode** (≤~3 menit, default buat Shorts/X kita): satu file `film.html` mandiri, scene = fungsi murni dari waktu, kamera 2.5D depth planes, transisi, satu cue table bersama gambar+suara, seeded randomness. Draft setengah ukuran → revisi maks 2 ronde → final.
- **Film mode** (panjang/dokumenter): roadmap → script → style frame → animatic → render per shot, three.js + 8 look preset, riset arsip terbuka, approval per tahap.
- Tujuan **cinematic** (cerita/mood: shallow focus, grain, inersia operator, tonality film) vs **ad & product** (spesifik brand, UI hero shot, end card CTA, varian 9:16/1:1/16:9 safe area). Explainer sosial = ad-purpose: pertanyaan di detik pertama, kinetic type, diagram bangun baris demi baris, kata terbaca di ukuran HP.

## Alur kerja (gate, jangan lompat)
1. Ide satu kalimat cukup. Tanya sedikit: medium, durasi/format, look, suara/musik, referensi — tiap pertanyaan ada jawaban rekomendasi ★. Brief lengkap langsung kerja tanpa tanya.
2. **Plan satu gate teks**: logline, turn, tabel beat per detik dengan camera line tiap shot, teks/dialog, **director card** (look, kamera, motion, tempo, transisi, type, suara, finishing) yang bisa diubah baris demi baris.
3. **Dua scene dulu sebagai still** (pembuka + yang paling beda) sebelum sisanya dibangun. User approve / satu catatan.
4. Draft setengah ukuran tanpa finishing, master −14 LUFS, hook dicek. **Independent viewer** nonton dingin.
5. Revisi: catatan user disimpan verbatim, hanya shot yang disentuh yang diubah, tiap ronde versi baru. Maks 2 ronde draft (Quick).
6. Final full size + finishing yang diaktifkan (motion blur 180°, print tone, gate weave — semua OFF default), cek lagi, serahkan + credits file.

## Aturan keras (anti-patah, anti-ngawur)
- **Tiap frame fungsi murni dari waktu** — re-render identik. Dilarang wall-clock/timer jalan sendiri. Ini obat penyakit putaran Upin v6–v11: gerak dihitung dari t.
- **2 detik pertama bergerak dari frame 1**, diukur, bukan diklaim.
- Satu aksi per shot. Kamera satu baris: "dolly in, 3s, slow ease-in-out, toward the figure" — kosakata bernama (dolly/orbit/dolly-zoom/FPV/handheld/speed-ramp/rack-focus/match-cut/whip-pan/J-cut) masing-masing dengan rasa, durasi, easing default; diimplementasikan fungsi murni t di kedua engine.
- Tiap file luar dapat baris lisensi saat diunduh (LICENSES.csv). Aset open-licence saja (Wikimedia/Archive/NASA/museum), kredit dicatat.
- Render panjang jalan background + status file; agen lihat contact sheet kecil, bukan frame full-size (hemat + bukti visual).
- Guard: tidak menanyakan hal yang belum dilihat user, tidak berhenti habis approval, file kunci tertutup, helper maks 25 langkah, STATE.md buat lanjut chat baru ("Continue from STATE.md").

## Menulis & look
- Script: diverge lalu converge (silangkan ide dengan hal nyata acak: benda museum/hewan/foto luar angkasa/penemuan lama — anti film yang semua orang bikin), cek anti-pengulangan lawan film sebelumnya, turn jelas, **ending dulu**, budget kata, daftar klise terlarang, baca keras-keras + potong 30%, first-time-viewer check, prediction test.
- Medium dipilih user dari board still film asli: 3D cahaya nyata / 2D / cat / tinta / kertas / clay / motion graphics / pixel. 8 look preset: cinematic realistic, anime/cel, pastel storybook, claymation, papercut/collage, retro/synthwave/VHS, glossy commercial, hand-made ink + 58 style recipe (woodcut, risograph, dll) sebagai kosakata — hanya yang dipilih yang dibaca.
- Direction board: 3 arah visual satu gambar + palet terukur; style frame dicek lawan board.
- Tipografi: font open licence-clean, pairing terverifikasi, specimen card dalam look film, legibility ukuran HP + kontras + diakritik dicek, caption word-locked opsional. Taste log belajar pilihan user antar film.
- Referensi video kesayangan: **bentuknya diukur** (cut, tempo, cahaya, warna, BPM, cut di beat), film dibuat baru di atas bentuk itu — tidak pernah dari frame/musiknya. Lagu sendiri: beat grid diukur, cut di bar, hit di beat, satu gambar per baris lirik, ducking otomatis.

## Suara
- Didesain dari versi 1 di file yang sama (Web Audio render offline): ambience bed per scene, efek di cue table gambar, satu reverb bersama hasil generate, musik dari arrangement table yang dicek sebelum render. Voice kecil bawaan: pad/kick/tick/hit/riser/whoosh/pluck/lead lembut/foley.
- Narator tidak pernah keluar mentah: tiap film pilih perlakuan suara (close/tape/radio/chorus/underwater/machine) + ruangnya + signature sound; level dialog konsisten. Master **−14 LUFS**.
- Narasi berbayar (Gemini key/ElevenLabs) = free-only: ganti ArdiNeural lokal kita / suara sistem; jangan masukin API key tanpa perintah user.

## QC (diukur, bukan perasaan)
- Hook check terukur, aksi subjek per scene setelah gerak kamera dicabut, loudness + harshness per scene, legibility teks, pengulangan, motion dari frame pertama. Draft dicek sebelum ditunjukkan; independent viewer dingin.
- Tools kecil tanpa dependensi: capture frame→MP4 + soundtrack→WAV, animatic builder, mixer, mastering, asset search berlisensi.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3 9:16 = Quick mode ad-purpose: beat per detik + director card dulu, dua still scene (hook + bukti), draft setengah ukuran, revisi hanya shot disentuh, final −14 LUFS. Berhenti ngerender buta berkali-kali kayak v1–v11 Upin.
- Putaran Upin: mesh GLB (Finn+Voxa3D) diputar fungsi murni sudut(t), camera line orbit tertulis, hook bergerak frame 1, QC contact sheet + jerk sebelum klaim mulus.
- Kasus explainer: pertanyaan detik pertama, diagram bangun baris demi baris, klaim fakta pakai sumber, curiosity map sampai akhir, chapter card bila perlu.
- Nyambung: motion-lab-video (Remotion deterministik), threejs-game-skills (evaluateAt(t), motion evidence), 21st/Aceternity/MagicUI (efek), scrolltide/awwwards (referensi look).
