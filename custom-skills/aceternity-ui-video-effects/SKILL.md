---
name: aceternity-ui-video-effects
description: Semua pola efek Aceternity UI (ui.aceternity.com, 118+ komponen gratis React/Tailwind/Motion) diterjemahkan jadi efek video vertikal 9:16 — aurora/beams/vortex/wavy/sparkles/meteors/spotlight/lamp background, text-generate/typewriter/flip-words/encrypted/colourful/squiggly, 3D card/glare/comet/evervault/card-spotlight/bento, tracing-beam/timeline/sticky-scroll/hero-parallax/macbook-scroll, globe/world-map/terminal/keyboard, moving-border/magnetic/stateful button, dock/tabs/modal/carousel/marquee. Gunakan saat bikin video Shorts/X Detektif 777, explainer Web3 dengan Upin, landing page, atau user minta efek Aceternity biar video makin bagus.
---

# Aceternity UI Effects — untuk Video & Web

Sumber: https://ui.aceternity.com — dicek 15 Des 2026. Homepage:
200+ komponen/blocks/templates, **118+ komponen gratis**, 185+ blocks
(Pro), 17 templates (Pro, $79/template, All-Access mulai $169 sekali
bayar), 5 landing pages, 19 micro-interactions. Stack: React/Next.js +
Tailwind CSS v4 + Motion (Framer Motion) + TypeScript, install via
shadcn CLI `npx shadcn@latest add @aceternity/[nama]`.
Katalog lengkap gratis: https://ui.aceternity.com/ai-recommendations
Skill ini menyimpan KATALOG + POLA EFEKNYA (parafrase orisinal) dan cara
menerjemahkannya ke video lokal (HTML/CSS/GSAP/Canvas → render frame).
Lisensi menurut situs: komponen boleh dipakai di proyek personal &
komersial tanpa batas, tapi TIDAK boleh dijual/disebar ulang sebagai
library/template saingan. Bagian Pro (blocks/templates/pages/
interactions) berbayar — jangan bypass; ambil pola umumnya saja dari
deskripsi publik, implementasi sendiri. Kalau butuh komponen persis,
ambil dari halaman resminya `https://ui.aceternity.com/components/[slug]`.

Kategori resmi: backgrounds (11), text (8), cards (11), navigation (6),
hero (7), animations (14), effects (16), layout (6), forms (5),
utilities (13) — banyak komponen masuk beberapa kategori.

## Inventaris efek gratis (ambil polanya, bukan kodenya)

### 1. Background hidup (latar scene video)
- **Aurora Background:** pita gradien cahaya utara mengalir pelan +
  hue bergeser. Video: layer blur besar siklus 10–14 dtk, di belakang
  judul; redupkan 40% biar teks menang.
- **Background Beams:** berkas garis SVG melengkung menyapu dari satu
  titik mengikuti path. Video: garis tipis glow dash bergerak diagonal;
  transisi bab / latar hook gelap-neon Kasus.
- **Background Beams With Collision:** beams jatuh lalu meledak jadi
  percikan saat menyentuh lantai. Video: momen "temuan/bukti jatuh",
  ledakan kecil di bawah kartu, sekali per scene.
- **Background Boxes:** grid kotak penuh yang menyala warna saat
  dilewati fokus. Video: gelombang kotak menyala menyapu grid di
  belakang panel data, seperti radar detektif.
- **Background Gradient / Gradient Animation:** gradien animasi di
  belakang kartu/tombol, atau blob warna besar bergerak lambat saling
  meleleh. Video: aksen warna per bab, gerak sangat pelan.
- **Wavy Background:** gelombang garis noise (simplex) mengalir.
  Video: latar CTA/outro, amplitudo kecil, jangan di bawah teks kecil.
- **Vortex:** pusaran partikel berputar seperti tornado halus.
  Video: scene spesial "masuk ke kasus", 1x per video, mahal render.
- **Sparkles:** partikel bintang kecil berkelip (tsparticles), bisa
  jadi background atau aksen di kata. Video: momen menang/WL/CTA saja.
- **Meteors:** streak diagonal jatuh berekor cahaya. Video: 8–14
  streak acak durasi 1,2–2 dtk di scene gelap, jangan tutupi teks.
- **Shooting Stars + Stars Background:** bintang jatuh melengkung +
  langit bintang diam berkelip. Video: latar malam neon Kasus.
- **Glowing Stars:** kartu kecil berisi bintang menyala saat fokus.
  Video: grid poin yang menyala satu-satu mengikuti narasi.
- **Spotlight / Spotlight New:** kerucut cahaya dari sudut atas
  (baru: kiri+kanan) menyorot judul, tepi vignette gelap. Video: hook
  dramatis, judul blur-fade di dalam sorotan.
- **Lamp:** cahaya lampu gantung menyebar dari garis atas, judul muncul
  di bawahnya. Video: pembuka Kasus, kesan ruang interogasi modern.
- **Grid / Scales / Dotted Glow:** kisi garis, pola garis diagonal
  berulang, titik-titik berpendar memudar. Video: tekstur teknis panel
  bukti; mask radial biar tepi hilang, bukan kotak kaku.
- **Noise Background:** gradien animasi + tekstur grain. Video: bikin
  background datar terasa premium (sekeluarga cream halftone Web3 v12).
- **Background Lines:** banyak path SVG bergelombang serentak.
  Video: garis kontur hidup di belakang judul bab.
- **Background Ripple Effect:** grid sel beriak dari titik klik.
  Video: riak dari titik masalah di screenshot/diagram.
- **Background Cubes Grid:** grid kubus 3D beriak, puncak bercahaya,
  isometrik atau perspektif miring. Video: latar data/blockchain.
- **Canvas Reveal Effect:** grid titik mengembang dari tengah saat
  fokus (gaya Clerk), shader titik. Video: reveal kartu bukti dari
  titik-titik jadi solid.
- **Dither Shader / Cloud Shader:** dithering retro pada gambar;
  awan prosedural melayang. Video: transisi retro / latar langit
  pastel Web3, pakai seperlunya.
- **Hero Highlight:** latar titik + highlight teks mengikuti fokus.
  Video: sorotan bergerak menyapu kalimat kunci.

### 2. Text animation (inti explainer)
- **Text Generate Effect:** kata demi kata fade+blur→tajam. Default
  subtitle/judul mengikuti narasi Ardi; kata aktif kuning.
- **Typewriter Effect:** ketik per huruf + kursor. Terminal, alamat
  wallet, label `// 01 — bukti`, judul kasus.
- **Flip Words / Container Text Flip / Layout Text Flip:** satu kata
  berganti flip vertikal, lebar wadah ikut beranimasi, teks sekitar
  ikut bergeser. Hook: "aman → gratis → terbukti".
- **Encrypted Text:** huruf gibberish berputar lalu mengunci jadi kata
  asli (decode). Kata kunci bounty/hacker saja, maks 0,8 dtk.
- **Text Reveal Card:** teks tersembunyi terungkap di bawah sapuan
  mask. Video: sapuan cahaya mengungkap klaim asli vs postingan.
- **Text Hover Effect:** outline gradien huruf menyala mengikuti
  fokus (gaya x.ai). Video: cahaya menyapu judul besar sekali.
- **Colourful Text:** tiap huruf warna/filter/scale berbeda bergerak.
  Judul playful saja, jangan di video Kasus serius.
- **Squiggly Text:** huruf bergelombang via SVG turbulence. Aksen
  lucu 1 kata, jangan satu kalimat.
- **Canvas Text:** garis lengkung warna-warni ter-clip di bentuk huruf.
  Judul hero spesial, render canvas terpisah.
- **Text Flipping Board:** papan split-flap bandara, huruf flip per
  karakter. Angka reward/jadwal/deadline, sangat terbaca di video.
- **Cover:** kata tertutup panel sparkles lalu terungkap. Reveal
  istilah Web3 / jawaban kasus.
- **Pointer Highlight:** kotak + pointer kecil menggambar highlight di
  teks saat masuk layar. Penanda bukti persis saat narator menyebut.

### 3. Kartu & panel (panel bukti di belakang Upin)
- **3D Card / Comet Card:** kartu tilt perspektif mengikuti arah,
  isi berlapis beda kedalaman (translateZ). Video: tilt pelan
  bolak-balik + parallax isi, gaya Kasus 004; jangan miring ekstrem.
- **Glare Card:** kilau glare menyapu permukaan kartu miring (gaya
  Linear). Sapuan sekali saat kartu bukti masuk.
- **Card Spotlight:** gradien radial + titik-titik reveal mengikuti
  fokus di dalam kartu gelap. Cahaya menyapu kartu aktif kiri→kanan.
- **Card Hover Effect:** sorotan gradien meluncur pindah ke kartu yang
  sedang dibahas di antara grid. Penanda aktif tanpa panah.
- **Evervault Card:** hover mengungkap teks terenkripsi + gradien
  campuran. Video: kartu "data bocor/terenkripsi" ter-decode.
- **Wobble Card:** kartu bergeser+scale mengikuti fokus dengan
  pegas. Kartu fitur playful Web3.
- **Draggable Card:** kartu bisa diseret, tilt, memantul di batas.
  Video: kartu screenshot dilempar masuk lalu settle spring.
- **Direction Aware Hover:** overlay masuk dari arah datangnya fokus.
  Transisi gambar sebelum→sesudah dari arah narasi.
- **Focus Cards:** kartu aktif tajam, sisanya blur+redup. Daftar
  contoh/program, fokus pindah mengikuti narasi. Sangat video-friendly.
- **Card Stack:** kartu bertumpuk berganti otomatis interval, yang
  lama menyusut ke belakang. Testimoni/contoh postingan berurutan.
- **Bento Grid:** kotak beda ukuran, header ilustrasi + judul +
  deskripsi, hover bergeser. Ringkasan 3–4 poin satu scene.
- **Layout Grid:** klik item grid membesar jadi panel (shared-element
  morph). Zoom dari thumbnail bukti ke bukti penuh.
- **Glowing Effect:** border bercahaya mengikuti sudut fokus di
  sekeliling kartu/bento (gaya Cursor). Penanda kartu aktif.
- **Background Gradient (kartu):** halo gradien animasi di belakang
  kartu. Kartu pemenang/CTA.
- **Liquid Glass:** permukaan kaca membiaskan latar, tepi melengkung,
  fringing warna. Panel glass premium di atas aurora/grid.
- **Chromatic Image / Pixelated Canvas / ASCII Art:** gambar pecah
  warna RGB+tilt; distorsi piksel; gambar jadi ASCII. Transisi/
  aksen hacker 0,3–0,5 dtk, jangan di bukti yang harus dibaca.
- **Lens:** kaca pembesar zoom ke bagian gambar. Zoom bukti detektif:
  lingkaran lens bergerak ke angka penting. Pas banget Detektif 777.
- **Compare:** slider geser membandingkan dua gambar. Klaim vs fakta,
  sebelum→sesudah, garis pembagi bergerak sendiri di video.
- **Images Badge:** badge kecil hover mengungkap tumpukan gambar.
  Aksen bukti/sumber.

### 4. Scroll, parallax, timeline (kamera video)
- **Hero Parallax:** baris gambar berotasi+bergeser+fade saat scroll.
  Video: dinding screenshot miring bergerak berlawanan arah.
- **Parallax Scroll / Scroll 2 / Parallax Hero Images:** kolom gambar
  scroll berlawanan; gambar hero blur-fade beda kedalaman. Montase
  contoh tanpa diam total >3 dtk.
- **Container Scroll Animation:** kartu besar berotasi 3D dari miring
  jadi tegak saat scroll. Pembuka panel dashboard/bukti.
- **Macbook Scroll:** gambar keluar dari layar laptop saat scroll
  (gaya Fey). Reveal produk/screenshot; jangan bawa laptop terus
  (pelajaran user) — cukup 1 scene.
- **Sticky Scroll Reveal:** teks langkah berganti, panel visual
  menempel & berganti warna/isi. Checklist/langkah Web3 per bab.
- **Tracing Beam:** berkas cahaya mengikuti garis SVG seiring scroll,
  panjang menyesuaikan kecepatan. Garis progres vertikal di samping
  checklist/timeline video.
- **Timeline:** header menempel + beam scroll mengikuti daftar
  kejadian. Kronologi kasus: tanggal muncul satu-satu sinkron narasi.
- **3D Marquee:** grid gambar miring 3D berjalan marquee. Latar
  montase testimonial/contoh, teks utama tetap di depan tajam.
- **Infinite Moving Cards:** kartu berjalan loop tanpa henti, tepi
  memudar. Strip contoh/postingan di bawah judul.
- **Moving Line:** garis bergerak dekoratif. Pemisah bab yang hidup.

### 5. Tombol, input, CTA
- **Moving Border:** cahaya berjalan mengelilingi tepi tombol/kartu.
  Tombol Follow/CTA utama, 1 saja per scene.
- **Hover Border Gradient:** border gradien mengembang memenuhi
  wadah. Tombol sekunder/pill status.
- **Magnetic Button:** tombol tertarik ke fokus, kembali spring.
  Video: tertarik ke pointer animasi lalu klik+ripple.
- **Stateful Button:** klik → loading spinner → centang sukses.
  Simulasi submit/claim berhasil.
- **Tailwind CSS Buttons:** koleksi tombol siap pakai (shimmer, glow,
  gradient, dll). Ambil polanya untuk variasi CTA.
- **Placeholders And Vanish Input:** placeholder berganti-ganti,
  teks input lenyap jadi partikel saat submit. Adegan pencarian
  program/bukti ala detektif.
- **Gooey Input:** input pencarian mengembang dengan filter gooey.
  Transisi ikon cari → kotak pencarian.
- **Input / Label / File Upload:** form dengan grid latar, drag-drop,
  micro-interaction. Simulasi upload bukti/daftar program.
- **Multi Step Loader / Loaders / Image Generation Loader:** loader
  langkah berurutan; loader minimal; scan piksel di gambar + progres.
  Transisi "memproses bukti" maks 1 dtk, jangan kelamaan.

### 6. Navigasi & struktur (bahasa visual video)
- **Floating Navbar / Resizable Navbar / Navbar Menu:** navbar
  melayang hilang-muncul; lebar berubah saat scroll; menu mega
  beranimasi. Header bab video yang menyusut jadi pill.
- **Floating Dock:** dock macOS, ikon membesar gaussian. Deretan
  ikon langkah/topik, yang aktif membesar.
- **Sidebar:** sidebar mengembang saat fokus. Panel daftar bab
  menyempit-melebar.
- **Notch / Sticky Banner:** pill melayang atas/bawah dengan state
  aktif beranimasi; banner menempel lalu sembunyi. Label status
  LIVE/GRATIS/deadline di atas frame.
- **Animated Tabs:** pill aktif meluncur antar tab, konten berganti.
  Perpindahan kategori/bab tanpa potong kasar.
- **Animated Modal:** modal pop dari blur, latar meredup. Peringatan
  "jangan deposit", kutipan aturan program.
- **Animated Tooltip / Tooltip Card / Following Pointer:** tooltip
  mengikuti fokus dengan spring; kartu tooltip; pointer kustom
  berlabel. Label nama/akun saat disebut narator.
- **Link Preview:** pratinjau link melayang pop dari teks. Menampilkan
  sumber/bukti resmi saat disebut.
- **Apple Cards Carousel / Carousel / Images Slider:** carousel
  minimal gaya Apple membesar saat dibuka; slider gambar keyboard.
  Galeri contoh, kartu tengah terbesar.
- **Animated Testimonials:** foto+ kutipan berganti dengan rotasi
  tumpukan. Komentar/reaksi berurutan.

### 7. Ilustrasi & utilitas spesial
- **Globe / 3D Globe:** bola dunia titik 3D berputar + tooltip avatar.
  Scene Web3/global, render terpisah, 1x per video.
- **World Map:** peta dunia titik + garis lengkung animasi antar kota.
  Jaringan/node/komunitas global.
- **3D Animated Pin:** pin gradien melayang di atas kartu, berdenyut.
  Penanda lokasi/link produk.
- **SVG Mask Effect:** mask mengungkap isi di bawah sapuan fokus.
  Sapuan mengungkap fakta di balik klaim.
- **Terminal:** terminal macOS syntax-highlight + typewriter. Adegan
  kode/PoC/bukti teknis.
- **Keyboard:** keyboard mekanik macOS, tombol menekan + suara.
  Aksen adegan mengetik laporan; suara klik pelan saja.
- **Code Block:** blok kode syntax-highlight + tombol copy. Potongan
  kode pendek yang memang dibahas, huruf besar.
- **Webcam Pixel Grid:** wajah jadi grid piksel real-time. Aksen
  playful/anonim, bukan di bukti.

### 8. Pola Pro (deskripsi publik saja — implementasi sendiri)
Blocks 185+ (hero 29, backgrounds 11, bento 8, feature, blog, cards,
contact, footer, pricing, testimonial, dll), 17 templates, 5 pages,
19 interactions (antara lain Direction Aware Selection, Pixel Prompt
Button, Image Particles, Compare Slider, Gooey Waitlist, Speed
Counter). Pola umum yang boleh ditiru idenya: hero beams+grid, hero
dither, hero lampu flicker, hero hub-and-spoke, hero mesh gradient,
hero noise editorial, bento ilustrasi/skeleton, expandable card
shared-element, footer teks raksasa gradien, speed counter angka
meluncur. JANGAN menyalin kode/desain persisnya tanpa lisensi Pro.

## Resep scene video 9:16 (720×1280, 30fps)

Aturan emas (sama dengan skill 21st): **1 efek hero + 1 efek teks +
1 aksen per scene.** Aceternity cenderung gelap+glow — cocok Kasus;
untuk Web3 cream-pastel pakai versi terang (aurora pastel, grid
tipis, bento terang), jangan paksa neon ke cream.

- **Hook 0–2 dtk:** spotlight/lamp + judul text-generate besar +
  flip-words di kata kunci + badge pill pop.
- **Bab:** label typewriter `// 0X — nama` + tracing-beam mulai jalan
  + panel glass/liquid-glass masuk tilt ringan; stepper naik.
- **Bukti/data:** kartu screenshot 3D tilt + glare sapuan sekali +
  lens zoom ke angka + pointer-highlight; count-up angka.
- **Klaim vs fakta:** compare slider bergerak, atau text-reveal-card
  sapuan mengungkap; yang kalah blur+menyusut (focus-cards).
- **Langkah/checklist:** sticky-scroll-reveal per langkah + timeline
  beam + centang stateful; dock ikon aktif membesar.
- **Kronologi:** timeline vertikal, tanggal flip-board, beam mengikuti.
- **Peringatan:** animated modal pop + latar meredup + meteors berhenti
  (kontras diam = serius). Teks pendek.
- **Menang/CTA:** sparkles + moving-border tombol Follow + magnetic
  klik + stateful sukses; marquee kata kunci strip bawah.

## Parameter gerak

- Masuk elemen: 0,35–0,6 dtk, translateY 16–40px + opacity + blur 6→0,
  ease-out/spring overshoot 3–6% (badge/ikon 8–10%).
- Stagger 40–80ms; tilt kartu maks rotateX/Y 6–10° di video (web boleh
  lebih, video miring ekstrem = teks tak terbaca).
- Aurora/gradient: siklus 8–14 dtk; beams: sapuan 2–4 dtk; meteors
  jarang; sparkles hanya aksen; marquee 40–70 px/dtk.
- Encrypted/decode maks 0,8 dtk; typewriter 25–40ms/huruf; flip-words
  ganti tiap 1,2–1,8 dtk.
- Transisi scene: shared-element morph (layout-grid) > potong; potong
  pakai whip-pan/zoom-through 6–8 frame motion blur ringan.
- Subtitle kata aktif highlight sinkron narasi Ardi, maks 2 baris,
  uppercase besar untuk Shorts/X sesuai gaya user.

## Tata letak aman 9:16

- Judul 12–30% atas, panel bukti tengah, Upin half-body kanan-bawah
  jangan tertutup efek, subtitle di atas 15% terbawah (UI platform),
  stepper/checklist kiri-bawah, notch/banner status di atas aman.
- Background efek selalu lebih redup dari teks (overlay 30–50%);
  glow jangan sampai halo menelan huruf.
- Satu palet per video: cream+pastel (Web3) ATAU gelap+neon
  (Kasus/Aceternity asli), jangan campur keduanya sekaligus.

## Implementasi lokal (tanpa menyalin kode orang)

- HTML/CSS/GSAP atau Canvas dirender per frame (headless Chrome
  `~/workspace/tools/chrome-headless/chrome-wrap.sh`), lalu ffmpeg.
- Efek canvas/WebGL (sparkles, vortex, globe, shader, cubes) render
  terpisah sebagai layer, komposit di ffmpeg; batasi 1 scene berat.
- Hover di web = fokus terjadwal di video: tentukan titik fokus
  mengikuti narasi, gerakkan dengan spring, bukan lompat.
- Suara: narator Ardi tegas (tool tts-ardi), musik lokal pelan;
  efek visual sinkron ke kata, bukan ke musik saja.
- Verifikasi frame per scene sebelum render penuh: teks terbaca,
  Upin tidak tertutup, tangan/mulut wajar, tidak kuno, tidak ada
  ikon melayang tak relevan (pelajaran Web3 v9).

## Pasangan skill

21st-dev-video-effects (gudang efek umum), scrolltide-free-templates
(hero scroll sinematik), 60fps-ui-motion (micro-interaction premium),
awwwards-design-patterns (arah visual), recent-design-inspiration
(kategori inspirasi). Aceternity = sumber efek glow/beam/card/text
paling kuat untuk gaya Kasus gelap-neon.
