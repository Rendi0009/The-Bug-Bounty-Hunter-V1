---
name: awwwards-design-patterns
description: Pola desain web kelas award dari Awwwards (awwwards.com) — Site of the Day, nominees, collections, tren. Gunakan saat bikin landing page, portfolio, website agensi/produk yang mau terlihat premium, modern, tidak kuno, dengan tipografi besar, parallax, horizontal scroll, WebGL, micro-interaction. Berisi katalog pola orisinal, bukan salinan desain orang.
---

# Awwwards Design Patterns

Sumber inspirasi: https://www.awwwards.com/ — galeri penghargaan web design:
Site of the Day, Nominees, Collections, Directory agensi/studio, Blog tren,
Academy, Market template. Dicek 15 Des 2026 (SOTD 14 Des 2026 skor 7.46).
Skill ini menyimpan POLA-nya (parafrase orisinal), bukan menyalin desain,
aset, atau teks situs pemenang. Kalau mau referensi persis, buka sumbernya.

## Cara membaca Awwwards buat proyek

1. Tentukan kategori dulu: agency/studio, portfolio, produk/SaaS, editorial,
   commerce/luxury, dashboard/tool. Kategori menentukan kepadatan, navigasi,
   panjang copy, dan seberapa spektakuler yang pantas.
2. Lihat Site of the Day + Nominees terbaru buat arah tren sekarang, lalu
   Collections sesuai kebutuhan (lihat katalog di bawah).
3. Nilai dengan 4 dimensi ala juri: Design (visual, tipografi, warna,
   hierarki), Usability (navigasi, aksesibilitas, mobile), Creativity
   (inovasi, momen yang diingat), Content (storytelling, relevansi).
   Spektakel tanpa usability = gagal.

## Katalog collection / pola (dari halaman Collections)

- **Horizontal Layout Websites** — scroll vertikal jadi geser horizontal
  untuk galeri/kartu; wajib fallback tumpuk vertikal di mobile.
- **Parallax** — layer bergerak beda kecepatan (bg ~30%, mid ~60%, fg 100%).
- **Hot Right Now** — tren yang sedang naik; cek sebelum menentukan gaya.
- **Pastel colors / Electric / gradients** — palet: pastel lembut, atau
  elektrik kontras tinggi, atau gradient multicolor blur/distorsi.
- **Illustration in Web Design** — ilustrasi custom sebagai identitas,
  bukan stok generik.
- **Fashion / Product Page / NonProfit / Creative Spaces** — bahasa visual
  per industri: fashion = editorial serif + ruang kosong; produk = fokus
  satu objek + zoom; nonprofit = emosi + bukti dampak.
- **Menu Inspiration, Forms, Footers, 404, Transitions** — detail kecil
  yang membedakan: menu overlay full-screen, form bertahap, footer raksasa,
  404 playful, transisi halaman yang menyambung (shared element).
- **Microcopy & UX writing** — kata-kata kecil yang berkarakter.
- **WebGL / Shaders / WebVR / Games** — 3D/shader hanya kalau memperkuat
  cerita; sediakan fallback gambar statis + matikan di perangkat lemah.
- **AI Powered Web Projects** — antarmuka AI-native: prompt sebagai hero,
  hasil streaming, saran kontekstual.
- **Video and Audio Players, Music Interfaces** — player custom menyatu
  dengan brand, bukan embed polos.

## Pola implementasi orisinal

- **Tipografi adalah desain:** headline display sangat besar (clamp vw),
  tracking rapat untuk display, lebar untuk label kecil; campur sans tebal
  + serif italic pada kata kunci; hindari font default generik untuk hero.
- **Layout asimetris full-bleed:** keluar dari grid 12 kolom yang kaku,
  ruang negatif disengaja, elemen tumpang tindih tapi hierarki tetap jelas
  ("structured chaos").
- **Scroll storytelling:** section dipin (sticky) sementara konten bergerak,
  reveal saat masuk viewport, animasi scrub mengikuti progress scroll,
  panel horizontal, marquee/ticker untuk logo/statistik.
- **Kinetic typography:** teks dipecah per kata/huruf, masuk berurutan dari
  balik mask (overflow hidden), scramble untuk kesan tech, highlight saat
  scroll.
- **Micro-interaction & hover:** tombol magnetik, gambar zoom pelan, kartu
  miring mengikuti kursor (parallax 3–8% delta mouse), custom cursor hanya
  di desktop dan tidak mengganggu klik.
- **Bento grid:** kartu-kartu beda ukuran untuk fitur/proof, rapi tapi hidup.
- **Dark mode / kontras:** latar gelap atau krem terang sama-sama sah;
  yang penting kontras teks lolos dan satu warna aksen konsisten.
- **Loading experience singkat:** preloader hanya kalau benar-benar perlu,
  maksimal ~1 detik, dengan progress jujur.

## Aturan pakai

- `prefers-reduced-motion`: matikan parallax/scrub/kinetic, konten tetap utuh.
- Mobile dulu untuk keterbacaan: teks raksasa pakai clamp, horizontal
  scroll jadi vertikal, hover tidak boleh jadi satu-satunya jalan.
- Performa: transform+opacity saja untuk animasi, lazy-load media,
  kompres video hero, WebGL opsional.
- Jangan menyalin layout/aset/teks situs pemenang; ambil polanya, buat
  versi sendiri sesuai brand user. Template Market yang berbayar tidak
  diambil; yang gratis pun ambil dari sumbernya.
- Checklist akhir: hierarki tipografi jelas? satu momen yang diingat?
  navigasi ketemu <3 detik? mobile enak? reduced-motion aman?
