---
name: magicui-video-effects
description: Semua pola efek Magic UI (magicui.design) diterjemahkan jadi efek video vertikal 9:16 — text aurora/shiny/hyper/morphing/typing/word-rotate/sparkles/highlighter, background grid/dot/flickering/retro/warp/dither/glyph/light-rays/meteors/particles/ripple, kartu bento/magic-card/neon/border-beam/shine-border, tombol shimmer/rainbow/pulsating/ripple, beam/orbiting/globe/icon-cloud/dock/marquee/number-ticker/confetti, mockup iPhone/Android/Safari/terminal. Gunakan saat bikin video Shorts/X Detektif 777, explainer Web3 dengan Upin, landing page React/Tailwind, atau saat user minta efek Magic UI biar video makin bagus.
---

# Magic UI Design Effects — untuk Video & Web

Sumber: https://magicui.design — library komponen landing page React +
Tailwind CSS + Motion, pasangan shadcn/ui. Katalog resmi dicek 15 Des 2026
via https://magicui.design/llms.txt: ±80 halaman komponen (klaim marketing
150+ termasuk varian). Library intinya open source MIT (gratis personal +
komersial, notice lisensi tetap disimpan kalau memakai kodenya); Magic UI
Pro (template/section landing berbayar, ±$199 sekali bayar) TIDAK diambil —
skill ini hanya pola dari library gratisnya, diparafrase orisinal, bukan
salinan kode. Kalau butuh komponen persis untuk web: ambil sah via registry
shadcn (`npx shadcn@latest add @magicui/<nama>`) dari repo resminya.
Untuk video: implementasikan polanya lokal (HTML/CSS/GSAP/Canvas → frame →
ffmpeg), jangan tempel kode React ke render.

## Katalog lengkap (slug resmi llms.txt)

Mockup: android, iphone, safari, terminal, hero-video-dialog.
Teks: animated-gradient-text, animated-shiny-text, aurora-text, comic-text,
dia-text-reveal, highlighter, hyper-text, kinetic-text, line-shadow-text,
morphing-text, sparkles-text, spinning-text, text-3d-flip, text-animate,
text-reveal, typing-animation, word-rotate, video-text.
Background/pola: animated-grid-pattern, dot-pattern, grid-pattern,
hexagon-pattern, striped-pattern, interactive-grid-pattern, flickering-grid,
retro-grid, warp-background, dither, glyph-matrix, noise-texture,
light-rays, meteors, particles, floating-3d-particles, ripple, backlight,
progressive-blur.
Kartu/layout: bento-grid, magic-card, neon-gradient-card, border-beam,
shine-border, glare-hover, lens, pixel-image, code-comparison, file-tree,
tweet-card, client-tweet-card.
Tombol: shimmer-button, rainbow-button, shiny-button, pulsating-button,
ripple-button, interactive-hover-button, cool-mode.
Data/gerak: animated-beam, animated-circular-progress-bar, animated-list,
avatar-circles, number-ticker, orbiting-circles, icon-cloud, globe,
dotted-map, marquee, scroll-based-velocity, scroll-progress, dock,
confetti, pointer, smooth-cursor, animated-theme-toggler.

## Inventaris efek diterjemahkan ke video 9:16

### 1. Teks (inti explainer)
- **Blur fade / text-animate:** kata/baris masuk dari blur+naik, varian
  per kata/per huruf/per baris. Default judul bab; 0,4–0,65 dtk ease-out,
  stagger 40–70ms.
- **Text reveal:** kata menyala satu-satu mengikuti progres — di video
  mengikuti narasi Ardi: kata aktif terang/kuning, sisanya redup. Subtitle
  karaoke halus, maks 2 baris.
- **Typing animation:** ketik per huruf + kursor blok berkedip. Terminal,
  alamat wallet, label `// KASUS 00X`, perintah.
- **Word rotate:** satu kata berganti vertikal dengan flip/geser
  ("gratis → aman → terbukti"). Hook 0–2 dtk, ganti tiap 0,7–0,9 dtk.
- **Morphing text:** huruf meleleh antar kata (blur+scale silang).
  Transisi istilah: wallet → kunci → alamat.
- **Hyper text (scramble):** huruf acak mengunci jadi kata asli. Tema
  hacker/bounty, kata kunci saja, ≤0,8 dtk.
- **Aurora / animated gradient text:** gradien warna mengalir di dalam
  huruf. Kata kunci judul, angka reward; 1 kata per scene.
- **Animated shiny / dia reveal:** kilau/band warna menyapu teks sekali
  lalu menetap. Penegas momen "terbukti", jangan loop terus.
- **Sparkles text:** bintang kecil berkelip di sekitar kata. Momen menang
  WL/berhasil saja.
- **Highlighter:** stabilo marker digambar tangan menyapu belakang kata
  saat narator menyebutnya. Bukti/angka penting — paling efektif.
- **Comic text:** huruf pop membal gaya komik. Selingan lucu/meme, bukan
  scene bukti serius.
- **Kinetic text:** bobot huruf berubah bergelombang (variable font).
  Judul hook yang hidup tanpa pindah posisi.
- **Line shadow text:** bayangan garis bergerak di belakang huruf besar.
  Judul poster Kasus, gaya editorial.
- **Text 3D flip:** huruf berputar 3D berurutan. Transisi kata kunci
  klaim→fakta.
- **Spinning text:** teks melingkar berputar pelan. Badge/stempel
  "DETEKTIF 777 • TERBUKTI •" di pojok, putaran sangat pelan.
- **Video text:** video/aurora bergerak di dalam huruf raksasa. Judul
  pembuka 1 kata ("WEB3", "KASUS") 1–1,5 dtk saja.

### 2. Background hidup
- **Grid/dot/hexagon/striped pattern:** pola SVG memudar mask radial ke
  tepi. Latar panel data/bukti biar teknis-modern, bukan polos/kuno.
- **Animated/interactive grid:** kotak kisi menyala bergantian/terang di
  titik fokus yang bergerak. Sorotan berjalan di atas diagram.
- **Flickering grid:** kotak kecil berkedip acak redup. Latar gelap Kasus,
  opacity rendah biar teks menang.
- **Retro grid:** lantai grid perspektif mengalir ke horizon. Scene Web3/
  masa depan; hati-hati jangan terasa kuno — warna pastel/neon tipis.
- **Warp background:** kartu dengan latar melengkung berputar (warp).
  Panel peringatan/transisi bab spesial, 1 scene per video.
- **Light rays:** sinar dari atas menyebar turun. Hook dramatis, sorotan
  judul/bukti.
- **Meteors:** streak diagonal berekor jatuh jarang-jarang (6–12).
  Latar gelap saja, jangan di atas teks kecil.
- **Particles / floating 3D particles:** titik melayang dengan kedalaman
  parallax. Debu cahaya pelan; 60–100 titik, drift naik.
- **Ripple:** lingkaran konsentris mengembang dari titik fokus. Penanda
  titik masalah di screenshot/diagram.
- **Dither:** titik kotak Bayer beranimasi (WebGL). Tekstur halftone modern
  di atas gradien/foto — nyambung gaya cream halftone Web3 v12.
- **Glyph matrix:** kisi glyph/huruf kecil bergeser memudar. Latar tema
  kode/bounty, sangat redup.
- **Noise texture:** grain halus di atas semua scene (opacity 4–8%).
  Menghilangkan rasa AI polos/plastik.
- **Backlight:** glow lembut di belakang panel/video. Panel bukti melayang
  di atas background gelap.
- **Progressive blur:** blur gradien di tepi atas/bawah. Teks yang keluar
  frame memudar elegan; jaga zona subtitle tetap tajam.

### 3. Kartu & panel bukti
- **Bento grid:** kotak beda ukuran masuk stagger. Ringkasan 3–4 poin/
  fitur dalam satu scene.
- **Magic card:** spotlight mengikuti titik fokus + tepi menyala. Di video
  cahaya menyapu kartu bukti kiri→kanan sekali.
- **Neon gradient card:** tepi gradien neon berputar + glow. Kartu klaim/
  reward yang sedang dibahas; 1 kartu aktif.
- **Border beam / shine border:** cahaya berjalan mengelilingi tepi kartu.
  Penanda kartu aktif tanpa menggerakkan isinya.
- **Glare hover:** kilau diagonal menyapu permukaan kartu sekali. Transisi
  antar screenshot bukti.
- **Lens:** kaca pembesar melayang memperbesar bagian gambar. Zoom bukti:
  angka kecil di screenshot dibesarkan — gaya detektif banget.
- **Pixel image:** gambar muncul dari pixel kasar jadi tajam. Reveal
  pelaku/bukti/screenshot, 0,6–0,9 dtk.
- **Code comparison:** dua panel berdampingan, beda disorot. Klaim vs
  fakta, sebelum→sesudah, reward postingan vs resmi.
- **File tree:** struktur folder mengembang berurutan. Adegan menelusuri
  file/repo/scope bounty.
- **Tweet card:** kartu postingan X melayang masuk spring+blur. Menampilkan
  sumber klaim saat disebut narator (gambar ulang gaya kartu, bukan
  screenshot palsu — labeli sumbernya).

### 4. Tombol & CTA
- **Shimmer button:** kilau mengelilingi tepi tombol berulang pelan.
  CTA "Follow" outro.
- **Rainbow/shiny button:** gradien hidup/kilau permukaan. CTA spesial
  momen menang.
- **Pulsating button:** cincin denyut mengembang dari tombol. Penarik mata
  1x di outro, jangan sepanjang video.
- **Ripple button / interactive hover:** gelombang dari titik klik, panah
  bergeser, latar mengisi. Simulasi klik jari/pointer animasi.
- **Cool mode:** partikel meledak dari tombol saat diklik. Ledakan kecil
  bintang/emoji-free shapes di klik CTA; sekali per video.

### 5. Data, koneksi, struktur
- **Animated beam:** garis cahaya berjalan sepanjang path melengkung
  menghubungkan dua node. Alur wallet→kontrak→reward, sebab→akibat.
- **Orbiting circles:** ikon mengelilingi pusat di orbit. Ekosistem/tool
  mengelilingi logo/topik; putaran pelan, ikon tetap tegak.
- **Icon cloud:** awan ikon 3D berputar. Montase tool/platform; hati-hati
  keterbacaan, pakai sebagai latar redup.
- **Globe:** bola dunia titik WebGL berputar. Scene jaringan global/
  desentralisasi; render canvas lokal, 1 scene spesial.
- **Dotted map:** peta dunia dari titik. Sebaran validator/user; titik
  menyala berurutan.
- **Number ticker:** angka menghitung naik ease-out + pop akhir 1,04x.
  Wajib: reward, poin, views, perbandingan Rp50jt→Rp5jt.
- **Animated circular progress:** gauge lingkaran terisi + persen.
  Progres langkah/kuota/streak.
- **Animated list:** item notifikasi masuk berurutan dari bawah, yang lama
  menyusut. Simulasi DM/email/hasil raffle masuk bertumpuk.
- **Avatar circles:** avatar bertumpuk masuk flip/slide. Peserta/pemenang/
  komunitas.
- **Marquee:** strip teks/logo berjalan, tepi memudar; varian vertikal dan
  scroll-velocity (kecepatan mengikuti gerak kamera). Strip bawah kata
  kunci, 40–70 px/dtk.
- **Scroll progress:** bar tipis terisi mengikuti progres video di tepi
  atas. Penonton tahu sisa durasi — retensi.
- **Dock:** ikon membesar gaussian saat fokus lewat. Deretan langkah/topik,
  yang aktif membesar.
- **Confetti:** ledakan kertas dari bawah/samping. Momen menang/berhasil,
  sekali per video.
- **Pointer / smooth cursor:** kursor meluncur spring dengan rotasi,
  berhenti lalu klik+ripple. Memandu mata ke bukti; gerak manusiawi
  (ease, jeda), bukan linear robot.
- **Theme toggler:** transisi clip-path lingkaran/bintang mengganti tema.
  Transisi scene terang cream ↔ gelap neon yang mewah.

### 6. Mockup (panel di belakang Upin)
- **iPhone/Android mockup:** HP melayang tilt ringan menampilkan UI/screenshot.
  Bukti aplikasi/wallet; isi layar harus terbaca, zoom bila perlu.
- **Safari mockup:** jendela browser dengan bar alamat. Bukti halaman web/
  program bounty; ketik URL-nya dengan typing animation.
- **Terminal:** jendela terminal mengetik perintah + output stagger.
  Adegan recon/bukti teknis; teks pendek, kontras tinggi.
- **Hero video dialog:** thumbnail dengan tombol play membesar jadi video.
  Transisi membuka bukti video/postingan.

## Resep scene video 9:16 (720×1280, 30fps)

Aturan emas sama dengan skill 21st: **1 efek hero + 1 efek teks + 1 aksen
per scene.** Ease-out/spring overshoot kecil, tidak linear, tidak memantul
berlebihan. Magic UI = gudang efek marketing; pilih yang melayani narasi.

- **Hook 0–2 dtk:** light-rays/particles redup + judul blur-fade +
  word-rotate di kata kunci + scroll-progress mulai jalan.
- **Bab:** label `// 0X` typing cepat + highlighter di kata kunci +
  panel bento/magic-card masuk; stepper naik.
- **Bukti:** safari/iphone mockup tilt + lens memperbesar angka +
  border-beam di panel aktif + number-ticker. Kamera zoom pelan.
- **Perbandingan:** code-comparison klaim vs fakta, angka ticker
  berlawanan, yang kalah meredup; glare sweep saat pindah sisi.
- **Alur/sistem:** animated-beam menghubungkan node + orbiting-circles
  ikon + label blur-fade per node sinkron narasi.
- **Checklist:** animated-list item masuk berurutan, centang tergambar,
  circular-progress terisi.
- **Peringatan:** warp/neon card pop + latar meredup + ripple di titik
  bahaya. Teks pendek.
- **Menang/CTA:** confetti + sparkles-text + shimmer-button diklik
  smooth-cursor (cool-mode burst kecil) + marquee kata kunci.

## Parameter gerak

- Masuk elemen: 0,35–0,6 dtk, translateY 16–40px + opacity + blur 6→0.
- Stagger: 40–80ms. Spring overshoot 3–6% (badge/ikon 8–10%).
- Number ticker: 0,8–1,4 dtk ease-out, berhenti tegas.
- Beam: perjalanan cahaya 1,2–2 dtk per path, jeda sebelum ulang.
- Marquee 40–70 px/dtk; orbit/globe/spinning-text: 1 putaran ≥12 dtk.
- Meteors/particles selalu lebih redup dari teks (overlay 30–50%).
- Subtitle sinkron kata narasi Ardi (text-reveal), maks 2 baris uppercase.

## Tata letak aman 9:16

- Judul 12–30% atas, panel/mockup tengah, Upin half-body kanan-bawah
  tidak tertutup efek, subtitle di atas 15% terbawah, stepper kiri-bawah.
- Satu palet per video: cream+pastel (Web3) ATAU gelap+neon (Kasus).
  Efek Magic UI cenderung gelap-neon — untuk cream, turunkan glow,
  pakai pola grid/dot + highlighter pastel.
- Verifikasi frame per scene sebelum render penuh: teks terbaca, Upin
  utuh (tangan/mulut wajar), tidak kuno, tidak ada ikon melayang tak
  relevan (pelajaran Web3 v9).

## Implementasi lokal

- HTML/CSS/GSAP/Canvas per frame (headless Chrome
  `~/workspace/tools/chrome-headless/chrome-wrap.sh`) → ffmpeg.
- Canvas untuk particles/meteors/globe/dither/glyph; SVG untuk beam/
  border-beam/highlighter/underline; CSS filter untuk blur/glare.
- Untuk web beneran: komponen MIT boleh diambil via shadcn registry
  resmi; Pro berbayar jangan dibypass/disalin.

## Pasangan skill

21st-dev-video-effects (gudang efek + resep scene), scrolltide-free-
templates (hero scroll sinematik), 60fps-ui-motion (micro-interaction),
awwwards-design-patterns, recent-design-inspiration. Magic UI = efek
marketing siap pakai; skill ini = cara memakainya di video Detektif 777.
