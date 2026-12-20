---
name: scrolltide-free-templates
description: Referensi template hero/landing page sinematik berbasis scroll dari halaman gratis Scrolltide (scrolltide.co/free). Gunakan saat bikin website/landing page modern dengan animasi scroll, parallax, hero sinematik, atau saat user minta gaya seperti Scrolltide. Berisi katalog 8 template gratis per 15 Des 2026 dan pola implementasi orisinalnya.
---

# Scrolltide Free Templates

Sumber: https://www.scrolltide.co/free — halaman template gratis Scrolltide,
perpustakaan prompt/template website sinematik berbasis scroll untuk AI builder.
Template di halaman ini gratis dan prompt-nya bisa disalin dari situsnya tanpa
daftar. Library penuhnya berbayar — jangan ambil/salin template berbayar.
Skill ini hanya menyimpan katalog + pola geraknya (parafrase), bukan teks prompt
aslinya; kalau mau pakai persis, buka sumbernya dan salin dari sana.

Dicek: 15 Des 2026. Isi halaman bisa berubah; verifikasi ulang ke sumber
sebelum menjanjikan template tertentu masih gratis.

## Katalog template gratis

1. **Otis** (Hero Section) — portfolio desainer karakter; wajah kartun bisa
   ditarik seperti permen karet: memanjang, membal balik, ganti ekspresi, dan
   memerah saat "patience bar" habis. Pola: drag-interaction elastis (spring
   physics) + meteran yang berubah karena interaksi.
2. **SELENE** (Landing Page) — ekspedisi Bulan; debu menyingkap permukaan
   Bulan, Bumi terbit di horizon, enam layer parallax, garis trayektori
   tergambar sendiri sampai 384.400 km, reel misi bergeser mengikuti scroll.
   Pola: multi-layer parallax + SVG path draw-on-scroll + horizontal reel.
3. **NAÏADE** (Landing Page) — etalase perhiasan mewah sebagai satu gerakan
   kamera di scrollbar: dari perempuan di kolam malam masuk ke makro anting,
   liontin, cincin, tiap produk mendarat dengan kartunya, lalu rewind cepat.
   Pola: scroll = kamera (zoom/pan berurutan) + product card per titik fokus.
4. **Glacier** (Hero Section) — gerak lambat dan monumental; buat brand yang
   bergerak sengaja dan ingin terlihat kokoh. Pola: animasi sangat pelan,
   skala besar, sedikit elemen.
5. **Fluxora** (Landing Page) — cahaya amber menyapu visor, headline patah ke
   serif italic pada kata kuncinya, bukti-bukti ditumpuk di bawahnya; halaman
   agensi yang mengedepankan manusia di atas mesin. Pola: tipografi campuran
   sans tebal + serif italic aksen + tumpukan proof.
6. **Visor** (Hero Section) — versi terang yang langka: foto headset dalam
   frame 16:9 membulat, teks raksasa mengelilingi kepala pemakai, tiga kartu
   terkembang miring berlawanan di bawahnya. Pola: teks oversized di belakang/
   sekitar subjek + kartu miring (fan).
7. **Monsoon** (Hero Section) — gerak menumpuk seperti cuaca datang; hero buat
   brand yang mau mengumumkan sesuatu besar. Pola: intensitas animasi naik
   bertahap mengikuti scroll.
8. **Aurora** (Hero Section) — aurora bercahaya "bernapas" di layar sementara
   headline menetap; dibuat supaya lima detik pertama tak terlupakan. Pola:
   background gradient/aurora animasi lembut + headline masuk halus.

## Pola implementasi (orisinal, terinspirasi katalog di atas)

- **Scroll sebagai timeline:** pin hero (sticky 100vh di dalam section
  200–400vh), petakan progress scroll 0–1 ke transform/opacity tiap layer.
  Pakai CSS `animation-timeline: scroll()` untuk yang sederhana, atau
  GSAP ScrollTrigger kalau butuh pin + scrub + urutan kompleks.
- **Parallax berlapis:** 3–6 layer dengan kecepatan beda (background paling
  lambat, foreground paling cepat), `will-change: transform`, hindari animasi
  properti layout (width/top) — transform + opacity saja.
- **Kamera di scrollbar (gaya NAÏADE/SELENE):** satu gambar/scene besar,
  scroll menggerakkan scale + translate antar titik fokus; kartu teks muncul
  saat titik fokus tercapai, lalu lanjut ke titik berikutnya.
- **Path draw (gaya SELENE):** SVG `stroke-dasharray`/`stroke-dashoffset`
  diikat ke progress scroll; angka jarak/statistik ikut menghitung naik.
- **Interaksi elastis (gaya Otis):** drag dengan spring (lerp menuju target,
  overshoot saat dilepas), ekspresi/state berubah di ambang tertentu.
- **Tipografi aksen (gaya Fluxora/Visor):** headline sans sangat tebal,
  satu-dua kata kunci serif italic berwarna; atau teks raksasa sebagai
  background yang tertutup sebagian oleh subjek.
- **Background hidup (gaya Aurora/Monsoon/Glacier):** gradient/aurora/cuaca
  animasi pelan di belakang headline yang masuk dengan fade+rise halus;
  kecepatan gerak menentukan kesan (lambat = monumental, naik = antisipasi).

## Aturan pakai

- Hormati `prefers-reduced-motion`: matikan parallax/scrub, tampilkan konten
  statis yang tetap terbaca.
- Mobile: kurangi layer parallax, pastikan teks tidak tertutup subjek, dan
  hero tetap masuk akal tanpa hover/drag.
- Performa: kompres gambar/video preview, lazy-load di bawah fold, jangan
  pin terlalu banyak section sekaligus.
- Jangan menyalin teks prompt/template berbayar Scrolltide; yang gratis pun
  lebih baik diambil langsung dari https://www.scrolltide.co/free saat dipakai,
  skill ini hanya peta polanya.
