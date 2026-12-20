---
name: motion-design-studio-free-tools
description: Motion design studio pakai tools lokal gratis (ModernGL, NumPy, SciPy, Pillow, OpenCV, FFmpeg) — kinetic typography, easing, stagger, shape system, render deterministik per frame. Parafrase pola post Ethan (17 Des 2026), vetted pure-text, tidak ada script upstream dijalankan.
---

# Motion Design Studio — Free Tools

## Stack
- **Pillow**: gambar 2D per frame (teks, shape, panel, mask rounded).
- **NumPy/SciPy**: easing curve, noise, interpolasi, audio synth sederhana.
- **OpenCV**: efek gambar (blur, warp, edge) bila perlu.
- **ModernGL**: shader/GPU bila efek berat; opsional, CPU cukup untuk explainer.
- **FFmpeg**: encode akhir, audio mix, verifikasi stream (ffprobe).

## Prinsip gaya studio
1. **Satu sistem bentuk**: grid, lingkaran, bar, panel rounded — diulang konsisten, warna terbatas (2–3 aksen).
2. **Kinetic typography**: judul besar masuk per kata/baris dengan stagger 80–150ms, bukan fade polos.
3. **Easing selalu**: ease-out cubic untuk masuk, ease-in-out untuk pindah, overshoot kecil untuk pop. Gerakan linear = terasa murah.
4. **Stagger & ritme**: elemen sekelompok masuk berurutan mengikuti beat; tahan (hold) cukup lama untuk dibaca.
5. **Mask & reveal**: teks/panel terungkap lewat clip rectangle yang bergerak, bukan muncul tiba-tiba.
6. **Counter & bar**: angka menghitung naik, progress bar mengisi — bukti visual, bukan dekorasi.
7. **Transisi menyapu**: wipe panel warna aksen antar scene, konsisten arahnya.

## Workflow deterministik
- Frame = fungsi murni dari waktu `t` (detik). Tanpa wall-clock, tanpa random tak ber-seed.
- Render frame PNG/pipe ke FFmpeg: `-framerate 30 -c:v libx264 -pix_fmt yuv420p -r 30`.
- Native 1080×1920 untuk X vertikal, audio AAC-LC 48kHz stereo, bitrate tinggi.
- Verifikasi: ekstrak frame di beberapa titik (awal/tengah/akhir), buat contact sheet, lihat sendiri sebelum klaim bagus. Cek teks tidak terpotong, tangan/karakter utuh, subtitle terbaca.

## Guardrail lokal
- Free-only: semua tools di atas gratis/lokal, jangan install paket besar tanpa izin.
- Gaya explainer Detektif 777 tetap berlaku: Upin besar menghadap penonton, tidak muter, tangan lengkap, subtitle bilingual ID besar + EN kecil, hook risiko di 3 detik pertama.
- Jangan upload tanpa perintah user. Tampilkan file + frame verifikasi dulu.
