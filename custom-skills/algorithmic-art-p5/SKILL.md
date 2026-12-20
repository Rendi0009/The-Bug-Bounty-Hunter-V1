---
name: algorithmic-art-p5
description: Algorithmic art p5.js — generative art seeded randomness, flow field, particle system, parameter interaktif. Parafrase anthropics/skills algorithmic-art (Apache-2.0), vetted 2026-12-18.
---

# Algorithmic Art — filosofi dulu, baru kode

Sumber pola: anthropics/skills `skills/algorithmic-art`, Apache-2.0. Template viewer upstream tidak disalin; branding Anthropic jangan dibawa ke karya user.

## Dua langkah
1. **Filosofi algoritmik** (.md, 4–6 paragraf): beri nama gerakannya (1–2 kata), jelaskan manifestasi lewat proses komputasi, noise, perilaku partikel, evolusi waktu, variasi parametrik. Spesifik arahnya, sisakan ruang interpretasi. Jangan ulangi konsep yang sama.
2. **Ekspresi p5.js** (.html + .js): 90% generasi algoritmik, 10% parameter esensial. Keindahan di proses, bukan frame akhir.

## Benih konsep
Sisipkan referensi topik secara halus ke parameter/perilaku — yang paham merasa, yang tidak tetap menikmati komposisi. Jangan literal/berisik.

## Teknik wajib
- **Seeded randomness selalu**: `randomSeed(seed)` + `noiseSeed(seed)`; seed sama = output identik persis (reproduksibel, bisa di-render ulang buat video).
- Parameter diturunkan dari filosofi: kuantitas, skala, probabilitas, rasio, sudut, ambang — bukan menu pola.
- Keluarga ekspresi: flow field Perlin berlapis + jejak partikel; interferensi fase grid; rekursi/L-system rasio emas; medan gaya tarik/tolak; circle packing/Voronoi relaksasi.
- Warna dari besaran sistem (kecepatan, densitas, jarak), palet harmonis terbatas — bukan RGB acak.
- Seimbang: kompleks tanpa noise visual, teratur tanpa kaku; performa mulus; hierarki komposisi tetap terbaca.

## Output & guardrail
- Viewer interaktif satu file: seed prev/next/random/jump + kontrol parameter + aksi simpan. p5 dari CDN hanya buat viewer; buat render video final bundle lokal, frame = fungsi seed+t deterministik.
- Karya orisinal, jangan meniru karya seniman yang ada. Buat Detektif 777: latar generatif episode, poster, tekstur panel — seed dicatat biar bisa diulang.
