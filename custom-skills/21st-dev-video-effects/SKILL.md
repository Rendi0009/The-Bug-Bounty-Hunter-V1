---
name: 21st-dev-video-effects
description: Semua pola efek desain dari 21st.dev (12.000+ komponen React/Tailwind) diterjemahkan jadi efek video vertikal 9:16 — background aurora/beams/meteors/particles/grid/shader, text animation typewriter/flip-words/scramble/blur-fade/count-up/marquee, kartu bento/tilt/spotlight/border-beam/glass, tombol shimmer/glow/magnetic, dock/tabs/modal/toast. Gunakan saat bikin video Shorts/X Detektif 777, explainer Web3 dengan Upin, landing page, atau saat user minta efek seperti 21st.dev/Aceternity/Magic UI biar video makin bagus.
---

# 21st.dev Design Effects — untuk Video & Web

Sumber: https://21st.dev — katalog komunitas 12.000+ komponen React +
Tailwind + TypeScript (shadcn/ui-compatible), 544 template, 1.082 tema,
429 shader, 17.579 ikon, 199 library komponen. Dicek 15 Des 2026 via
https://21st.dev/llms.txt dan halaman kategorinya.
Skill ini menyimpan KATALOG + POLA EFEKNYA (parafrase orisinal) dan cara
menerjemahkannya ke video lokal (HTML/CSS/GSAP/Canvas → render frame).
Jangan menyalin kode komponen berbayar; akses gratis 21st = browse semua +
2x ambil kode/hari — jangan bypass limit itu. Kalau butuh komponen persis,
buka sumbernya, cek lisensi per komponen/library (banyak MIT: Magic UI,
Nexus UI, Unlumen, animbits), ambil dari sana secara sah.
Trik agen: tambah `.md` di URL komponen/kategori/library untuk versi
markdown ringan, mis. `https://21st.dev/community/components/s/hero.md`.

## Peta kategori 21st (slug resmi)

hero, features, ai-chat, cta, pricing-section, testimonials, navigation,
card, button, animated, footer, login, dashboard, dialog, form, table,
sidebar, landing-page, text-animation, background, marquee, carousel,
tabs, tooltip, avatar, badge, chart, accordion, search, notification.
Library efek terkenal di dalamnya: Aceternity UI (aurora/beams/spotlight),
Magic UI (150+ efek marketing), Motion Primitives, Kokonut UI, cult ui,
Fancy Components, ScrollX UI, Nexus UI, Unlumen UI, animbits, Ruixen UI,
UI Layouts, ShadcnSpace, SmoothUI, Spell, Hyperiux Vault.

## Inventaris efek (ambil polanya, bukan kodenya)

### 1. Background hidup
- **Aurora:** pita gradient warna lembut bergerak/bernapas pelan di belakang
  headline. Video: layer gradient blur besar, hue geser lambat 8–12 dtk.
- **Background beams:** garis cahaya melengkung menyapu diagonal.
  Video: SVG path tipis + glow, dash bergerak; cocok transisi bab.
- **Meteors:** streak diagonal jatuh dengan kepala bercahaya + ekor.
  Video: 8–14 streak acak, durasi 1,2–2 dtk, jangan di atas teks kecil.
- **Particles / gravity stars / nebula:** titik bintang melayang, sebagian
  tertarik ke satu titik. Video: canvas 60–120 partikel, drift naik pelan.
- **Grid & dot pattern:** kisi garis/titik memudar ke tepi (mask radial),
  kotak isometrik menyala bergantian (background boxes). Video: latar
  panel bukti/data biar terasa teknis-modern, bukan polos.
- **Spotlight / lamp:** kerucut cahaya dari atas menyorot judul, tepi
  gelap (vignette). Video: hook dramatis Kasus, judul muncul di sorotan.
- **Gradient mesh / blob:** gumpalan warna blur saling meleleh (blob card).
  Video: aksen warna per bab, gerak sangat pelan.
- **Shader/WebGL:** gelombang, vortex pusaran, globe titik berputar,
  wavy background. Video: render canvas/shader lokal 720×1280; pakai
  seperlunya (mahal), 1 scene spesial per video cukup.
- **Noise/grain + halftone:** tekstur titik halus (gaya cream halftone
  Web3 v12) — bikin background datar terasa premium, bukan AI polos.
- **Ripple rings:** lingkaran konsentris mengembang dari titik fokus.
  Video: penanda "titik masalah" di screenshot/diagram.

### 2. Text animation (inti video explainer)
- **Blur-fade reveal:** kata/kalimat dari blur+transparan jadi tajam,
  naik 12–20px. Default judul bab. 0,45–0,7 dtk, ease-out.
- **Text generate:** kata demi kata muncul blur→tajam mengikuti narasi
  (karaoke halus). Untuk subtitle besar: kata aktif berwarna/kuning.
- **Typewriter:** ketik per huruf + kursor berkedip. Untuk terminal,
  kode, alamat wallet, judul kasus detektif.
- **Flip words / word rotate:** satu kata berganti-ganti dengan flip/
  geser vertikal ("aman → gratis → terbukti"). Hook 3 detik pertama.
- **Scramble / decode:** huruf acak berputar lalu mengunci jadi kata asli.
  Tema hacker/bounty; pakai di kata kunci saja, maks 0,8 dtk.
- **Gradient / shimmer / colourful text:** gradien berjalan di dalam huruf,
  atau kilau menyapu. Kata kunci judul, angka reward.
- **Highlight marker:** stabilo warna menyapu di belakang kata penting
  saat narator menyebutnya. Sangat efektif buat bukti/angka.
- **Underline draw / squiggly:** garis bawah tergambar (SVG path) atau
  bergelombang hidup. Penegas klaim yang dibantah/dibuktikan.
- **Kinetic / snap text:** baris aktif besar & tajam, baris lain kecil &
  redup, bergeser seperti daftar. Untuk checklist/langkah berurutan.
- **Scroll reveal text:** kata menyala satu-satu mengikuti progres.
  Di video = mengikuti waktu narasi, bukan scroll.
- **Counting number / odometer:** angka menghitung naik / roda digit
  berputar. WAJIB buat perbandingan reward (Rp50jt → Rp5jt), views, poin.
- **Marquee:** teks/logo berjalan horizontal tanpa henti, tepi memudar.
  Strip bawah berisi kata kunci/topik; kecepatan lambat, jangan ganggu.
- **Sparkles text:** bintang kecil berkelip di sekitar kata. Momen
  "menang/berhasil" saja, jangan di semua judul.
- **Morphing text:** huruf meleleh berubah bentuk antar kata. Transisi
  istilah Web3 (wallet → kunci → alamat).

### 3. Kartu & panel (panel bukti di belakang Upin)
- **Bento grid:** kotak-kotak beda ukuran berisi fitur/bukti, masuk
  stagger. Ringkasan 3–4 poin dalam satu scene.
- **3D tilt card:** kartu miring mengikuti arah (di video: miring pelan
  bolak-balik + parallax isi), shadow dalam. Gaya Kasus 004.
- **Spotlight card:** cahaya mengikuti titik di permukaan kartu gelap.
  Di video cahaya menyapu kartu bukti dari kiri ke kanan sekali.
- **Border beam:** cahaya berjalan mengelilingi tepi kartu. Penanda kartu
  yang sedang dibahas; 1 kartu aktif saja.
- **Glow/gradient border + glassmorphism:** tepi bercahaya, permukaan
  kaca blur tembus background. Panel modern di atas aurora/grid.
- **Card stack / fan:** kartu bertumpuk menyebar miring seperti kipas.
  Tumpukan screenshot/postingan bounty.
- **Flip card:** kartu berputar 3D depan→belakang. Klaim vs fakta,
  sebelum→sesudah.
- **Expanding rows / hover image list:** baris melebar menampilkan gambar.
  Di video: daftar bab, baris aktif melebar + thumbnail muncul.
- **3D carousel cylinder:** kartu melingkar di sumbu Z berputar pelan.
  Montase contoh; hati-hati teks jadi tidak terbaca saat miring.
- **Link preview pop:** kartu pratinjau melayang muncul dari teks link
  dengan spring+blur. Menampilkan sumber/bukti saat disebut narator.

### 4. Tombol, badge, CTA
- **Shimmer button:** kilau menyapu permukaan tombol berulang pelan.
- **Glow button:** bayangan cahaya membesar, panah bergeser.
- **Magnetic button:** tombol tertarik ke kursor (video: tertarik ke
  jari/pointer animasi lalu klik + ripple).
- **Gradient border button / ripple button:** tepi gradien berputar;
  gelombang dari titik klik.
- **Badge pill:** label kecil membulat ("KASUS 004", "// 01 — bukti",
  status LIVE/GRATIS) pop masuk dengan overshoot kecil.
- **Confetti / success pop:** ledakan kertas kecil + centang membesar.
  Momen menang WL/berhasil; sekali per video.

### 5. Navigasi & struktur (jadi bahasa visual video)
- **Dock magnification:** ikon membesar gaussian saat dilewati fokus.
  Deretan ikon langkah/topik di bawah, yang aktif membesar.
- **Animated tabs:** garis/pill aktif meluncur antar tab (morph).
  Perpindahan bab/kategori tanpa potong kasar.
- **Progress stepper:** titik/garis langkah terisi berurutan (STEP 1/5
  gaya Web3 v12). Selalu tampilkan progres biar penonton bertahan.
- **Accordion reveal:** panel membuka dengan spring, isi fade+rise.
  Tanya-jawab / bantahan per poin.
- **Modal/dialog pop:** kartu tengah membesar dari blur, latar meredup.
  Peringatan penting ("jangan deposit"), kutipan aturan.
- **Toast/notification slide:** notifikasi meluncur dari atas/samping
  lalu hilang. Simulasi DM/email/hasil raffle masuk.
- **Command palette (⌘K):** kotak pencarian melayang, hasil stagger.
  Adegan "mencari bukti/program" ala detektif digital.
- **Avatar group:** lingkaran avatar bertumpuk masuk flip/slide.
  Komunitas/pemenang/peserta.
- **Chart animasi:** garis/bar tumbuh, area terisi gradien. Data
  reward/views/poin; label angka count-up bersamaan.
- **Skeleton shimmer:** blok abu berkilau sebelum konten muncul.
  Transisi "loading bukti" 0,5 dtk, jangan kelamaan.
- **Animated icons:** lonceng berdering, centang tergambar, hati pop,
  ikon morph antar bentuk. Aksen kecil yang hidup di panel.

## Resep scene video 9:16 (720×1280, 30fps)

Aturan emas: **1 efek hero + 1 efek teks + 1 aksen per scene.** Lebih dari
itu = ramai, teks kalah, terasa AI murahan. Semua gerak pakai ease-out/
spring (overshoot kecil), TIDAK linear, TIDAK memantul berlebihan.

- **Hook 0–2 dtk:** spotlight/aurora + judul blur-fade besar + flip-words
  di kata kunci + badge pill pop. Janji video jelas sebelum detik ke-2.
- **Bab/chapter:** label `// 0X — nama` typewriter cepat + underline draw
  + panel glass masuk tilt ringan; stepper naik satu.
- **Bukti/data:** kartu screenshot tilt 3D + border beam di kartu aktif +
  highlight marker di angka + count-up. Zoom pelan ke bagian penting
  (kamera scroll gaya Scrolltide), jangan diam total >3 dtk.
- **Perbandingan:** flip card klaim→fakta, atau dua kartu bento, angka
  besar count-up berlawanan arah, yang kalah meredup/menyusut.
- **Checklist/langkah:** kinetic snap text, centang tergambar satu-satu
  sinkron narasi, dock ikon aktif membesar.
- **Peringatan:** modal pop + latar meredup + ikon segitiga shake kecil
  sekali. Teks pendek, kontras tinggi.
- **CTA/outro:** shimmer button "Follow" + magnetic klik + confetti kecil
  + marquee kata kunci di strip bawah. Logo/nama blur-fade terakhir.

## Parameter gerak (dari pola komponennya)

- Masuk elemen: 0,35–0,6 dtk, translateY 16–40px + opacity + blur 6→0.
- Stagger antar item: 40–80ms (video: 2–3 frame @30fps).
- Spring: overshoot 3–6% lalu settle; badge/ikon boleh 8–10%.
- Count-up: 0,8–1,4 dtk ease-out; angka akhir berhenti tegas + pop 1,04x.
- Marquee: 40–70 px/dtk; aurora/blob: siklus 8–14 dtk; meteors jarang.
- Transisi scene: morph/shared-element > potong; kalau potong, pakai
  whip-pan/zoom-through 6–8 frame dengan motion blur ringan.
- Subtitle: kata aktif highlight sinkron narasi (text-generate), maks
  2 baris, huruf besar uppercase untuk Shorts/X sesuai gaya user.

## Tata letak aman 9:16

- Zona aman: judul di 12–30% atas, panel bukti tengah, Upin half-body
  kanan-bawah (jangan tertutup efek), subtitle di atas strip UI platform
  (hindari 15% terbawah), stepper/checklist kiri-bawah.
- Kontras: teks putih/kuning di atas panel gelap atau teks gelap di cream
  halftone; background efek selalu lebih redup dari teks (overlay 30–50%).
- Satu palet per video: cream+pastel (Web3) ATAU gelap+neon (Kasus),
  jangan campur aurora warna-warni ke keduanya sekaligus.

## Implementasi lokal (tanpa menyalin kode orang)

- HTML/CSS/GSAP atau Canvas dirender per frame (headless Chrome
  `~/workspace/tools/chrome-headless/chrome-wrap.sh`), lalu ffmpeg.
- Efek canvas (particles/meteors/shader) render terpisah sebagai layer
  video transparan/penuh, komposit di ffmpeg.
- Suara: narator Ardi tegas (lihat skill/tool tts-ardi), musik lokal
  pelan di bawah narasi; efek visual sinkron ke kata, bukan ke musik saja.
- Verifikasi visual per scene (screenshot frame) sebelum render penuh:
  teks terbaca, Upin tidak tertutup, tangan/mulut wajar, tidak kuno,
  tidak ada ikon melayang tak relevan (pelajaran Web3 v9).

## Pasangan skill

scrolltide-free-templates (hero scroll sinematik), 60fps-ui-motion
(micro-interaction premium), awwwards-design-patterns (arah visual web),
recent-design-inspiration (kategori inspirasi). 21st = gudang efeknya;
skill ini = cara memakainya di video.
