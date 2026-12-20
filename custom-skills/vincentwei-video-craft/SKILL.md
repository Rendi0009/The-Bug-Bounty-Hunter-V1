---
name: vincentwei-video-craft
description: Vincentwei1021 video craft — video-shotcraft shot recipe cards, video-talkcraft word-level voiceover sync anti-slideshow, anything2explainer narrated explainer, mg-styles-15 motion styles, Remotion storyboard SHOTBOOK beat sync sound design frame QA for 9:16 video
---

# Vincentwei Video Craft — shotcraft / talkcraft / anything2explainer (adaptasi Vincentwei1021)

Sumber: profil github.com/Vincentwei1021, dicek 15 Des 2026. Repo relevan buat proyek video kita ada empat, semuanya satu keluarga "video ditulis pakai kode, bukan generator video":
- **video-shotcraft** (Apache-2.0): promo produk sinematik Remotion, 124 shot recipe cards / 150 shots, beat sync, sound design, Motion Workbench, ekspor draft JianYing/CapCut CN.
- **video-talkcraft** (PolyForm Noncommercial): video narasi/voiceover, sinkron kata-per-kata, 108 motion recipe cards, sistem kamera anti-slideshow, SHOTBOOK, tiga lapis penerimaan.
- **anything2explainer** (PolyForm Noncommercial): topik/artikel → explainer motion-graphics bernarasi, kanvas hitam, subtitle bertiming kata, kartu bab + progress bar, template Remotion yang bisa dikompilasi.
- **mg-styles-15** (showcase, bukan SKILL.md): 15 film motion-design 10 detik, tiap gaya ada catatan + prompt penuh + source.

Script/installer/publish upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Lisensi penting: shotcraft Apache-2.0 bebas; talkcraft & anything2explainer PolyForm Noncommercial — personal/edukasi/riset gratis, pemakaian komersial alatnya butuh izin penulis, video hasil buatanmu milikmu. Remotion punya lisensi sendiri, cek sebelum pemakaian komersial. Sponsor/API berbayar di README (API agregator, Fish Audio, Upload-Post publishing, Freesound download) = free-only: jangan bayar/masukin API key/publish otomatis tanpa perintah user; ganti narasi Ardi lokal, musik/SFX generate lokal atau sumber berlisensi jelas + kredit dicatat.

## Routing: pilih repo yang bener
- **Promo/launch produk, repo, aplikasi** → shotcraft: capture halaman asli → pilih shot cards → storyboard → Remotion → beat sync + sound → QA tiap frame → MP4 + project yang masih bisa diedit.
- **Sudah ada naskah + voiceover** (Kasus/Web3 kita) → talkcraft: timing kata jadi sumber kebenaran, tiap beat semantik masuk SHOTBOOK, gerak dikunci ke suara.
- **Baru ada topik, belum ada naskah** → anything2explainer: riset bersumber → narasi → timeline frame-exact → storyboard → pilot 30 detik → build per grup shot → QC per bab.
- **Eksplorasi gaya visual** → mg-styles-15: ambil struktur promptnya (creative seed / signature features / output), minta key frame dulu, dua ronde review-revisi. Jangan jiplak filmnya.

## Shot recipe cards (shotcraft)
Inti shotcraft bukan "efek acak", tapi kartu resep bernama yang bisa dipilih, disebut namanya, dan dipakai ulang. 124 kartu, 10 kategori: Opening & Brand 11, Camera 13, Transitions 19, Typography 25, UI Entrance 22, Interaction 13, Data 9, Light & Emphasis 23, Rhythm 8, Outro 7. Contoh nama yang kepakai buat kita: `text-as-mask` (produk kelihatan lewat huruf raksasa), `exploded-view` (halaman miring 3D, bagian-bagiannya beterbangan), `card-flock-tumble` (kartu beterbangan jadi headline), `flying-words` (terowongan kata jadi motto), `card-stack` (kipas kartu dibagikan), `palette-theme-ripple` (ganti tema merambat), `axis-rescale-shock` (grafik melonjak, sumbu menyesuaikan), `spotlight-sweep`, `paparazzi-flash` (tiga flash, tiga crop, satu angka), `input-morph-assemble` (kotak input jadi logo), `deck-deal-flyin`, `row-embed`, `spotlight-hero-card`, `logo-shrink-wordmark-lockup`, `panel-grid-moves`, `product-card-progressive-assemble`.
- Tiap kartu: maksud, parameter, jebakan yang diketahui, implementasi Remotion. Di adaptasi kita: tulis kartu versi kita sendiri (nama + maksud + parameter gerak + jebakan) sebelum render, jangan asal tumpuk efek. Aturan lama tetap: 1 efek hero + 1 efek teks + 1 aksen per scene.
- Capture halaman/produk asli, jangan gambar mockup karangan kalau bukti aslinya ada. Copy, logo, screenshot dari aset user.
- Output ideal: MP4 + source project per shot (komponen terpisah, bisa diubah satu-satu) + editor track kalau perlu. Preview dan render harus frame-identik.
- Headless Linux: `--concurrency=1` di mesin core kecil, pakai chrome-headless-shell (bukan Chrome sistem mode headless lama), `--browser-executable` kalau download browser Remotion kehalang.

## Talkcraft: narasi adalah jamnya
- **Sinkron kata-per-kata**: naskah dialign ke audio secara lokal (forced alignment), tiap beat gerak di-anchor ke kata persisnya, bukan kira-kira per kalimat. Buat kita: narasi Ardi dibuat dulu, timing kata diekstrak, subtitle + panel + checklist ngikutin kata yang sedang diucapkan.
- **SHOTBOOK**: tiap beat semantik satu baris storyboard — shot apa, kartu apa, elemen apa, budget elemen sebidang layar, anchor ruang kosong, aturan potong di kalimat pivot. Kartu yang dipilih: jebakan + cek penempatannya disalin ke SHOTBOOK, bukan diingat-ingat.
- **Anti-slideshow**: tiap scene satu kurva kamera sangat lambat (push/pull) + elemen yang "memberi jalan" (masuk, menetap, keluar memberi tempat) + transisi yang meneruskan gerak, bukan cut mati. Tapi dikurangi: idle micro-motion, napas lingkungan, pulse = OFF default. Gerak bermakna saja; frame diam total harus mustahil secara struktur, dan kalau lolos harus ketangkep deteksi otomatis.
- **Shot pertama dulu, konfirmasi, baru sisanya** — bangun kerangka komposisi penuh dengan shot lain sebagai placeholder, selesaikan satu shot contoh + preview bersuara, user konfirmasi, baru bangun sisanya. Ini obat render buta berkali-kali (pelajaran Upin v1–v11): jangan render penuh sebelum satu shot contoh disetujui mata user.
- **Disiplin layout yang diukur**: grid 12 kolom, token spacing, tangga ukuran huruf minimum, bounding box tidak boleh tumpang tindih, zona aman wajah diukur dari deteksi beneran bukan tebakan mata. Shot teks murni wajib ditemani diagram garis (ikon + kotak + panah); teks tidak boleh telanjang, tiap kalimat minimal satu perubahan yang kelihatan.
- **Gaya dari domain**: tentukan gaya dari isi naskah di awal, tulis di SHOTBOOK; kartu library itu netral, di film dipakaikan "kulit" gaya tanpa mengubah gerak intinya. Backdrop dinamis frame-driven tanpa random; satu gaya frame video per film, jangan campur.
- **Web difilmkan, bukan ditempel**: materi web ditampilkan lewat scroll/tour/zoom/highlight kamera dengan koordinat terukur, bukan screenshot statis ditempel.
- **Voice trim**: rekaman manusia dibersihkan pakai naskah sebagai kebenaran — hanya potong sisipan yang tidak ada di naskah (kata pengisi, pengulangan, jeda kepanjangan), kata yang salah dengar ASR tidak pernah dipotong; titik potong ditempel ke grid frame.
- **Render per segmen**: render per shot paralel, gabung + satu track audio utuh + asersi jumlah frame; ubah satu shot = render ulang segmen itu ± tetangganya saja, bukan seluruh film. Still QA dibatch jadi contact sheet grid buat reviewer, bukan 160 frame lepas.
- **Tiga lapis penerimaan**: (1) kesehatan gambar mesin — deteksi segmen diam + jitter raster, (2) track SFX murni diverifikasi energi per cue, (3) reviewer independen lihat frame anchor + contact sheet. Mesin lolos → satu ronde review, perbaiki P0/P1, serahkan; jangan loop "sampai sempurna" tanpa batas (maks 3 ronde). Ekspor transparan per klip (ProRes 4444/WebM alpha) buat overlay di editor lain.
- Runtime bersama: satu `node_modules` bersama, versi Remotion dipin satu tempat, project per film tidak install sendiri-sendiri.

## Anything2explainer: topik → film bernarasi
- Sembilan tahap: scaffold template → riset (tiap angka/analogi ada URL sumber) → narasi + timeline frame-exact + tabel subtitle → storyboard satu baris per shot → overlay + 2–5 ikon topik → pilot + potongan 30 detik → build paralel 5–7 shot per agen → render penuh + metrik frame → QC per bab + catatan serah terima.
- Empat checkpoint berhenti-tanya di titik termurah buat berubah arah: durasi+bahasa, narasi final (setelah disuarakan nomor frame terkunci), mesin/voice TTS, 30 detik pertama. Buat user kita yang maunya gas terus: checkpoint dipadatkan jadi rekomendasi ★ + lanjut, kecuali keputusan yang cuma dia bisa ambil.
- Gaya tunggal yang disengaja: kanvas hitam dot-wave/star-field, line art putih aksen ungu, headline ultra-bold, subtitle besar, HUD kapsul atas, bar bab bawah. Pelajaran buat kita bukan warnanya, tapi konsistensinya: satu bahasa visual dikunci di primitive library, shot tidak boleh ngarang gaya sendiri-sendiri.
- Kriteria terukur: rentang diam terpanjang < 3 detik, tiap shot ada masa settle ≥ 30 frame di akhir, deterministik (animasi fungsi murni nomor frame + random ber-seed, text fitting dihitung bukan diukur DOM) — render ulang identik.
- Satu komponen per shot melawan library primitive yang tetap; layer persisten (background, subtitle, progress) tidak disentuh shot.

## Mg-styles-15: struktur prompt gaya
Tiap gaya = film 10 detik + catatan gaya + prompt penuh + source. Struktur prompt yang diambil: **Creative seed** (ceritanya apa) / **Signature features** (ciri yang bikin gaya itu dikenali) / **Output** (durasi, dimensi). Workflow: pilih gaya yang bisa bawa cerita → minta key frame dulu → versi pertama dicek gerak + suara → dua ronde review-revisi pakai rubrik → serahkan MP4 + source yang bisa diedit. Prompt yang sama tidak menjamin hasil sama; jangan klaim sekali jalan jadi.

## Terjemahan ke proyek kita (Detektif 777 / Web3-Upin)
- Format 720×1280 9:16, Upin resmi hoodie hitam/kuning hadap audiens, setengah badan, tanpa laptop, leher nyambung, tangan utuh, mulut natural. Panel modern di belakang nunjukin yang lagi dibahas, checklist progresif, subtitle uppercase besar sinkron kata Ardi (`id-ID-ArdiNeural` tegas bersih, volume narator kencang, musik lokal pelan di bawah).
- Isi umum Web3/crypto/AI/teknologi, bukan bounty doang; nama di video buat X = @ItemUpin25; hashtag sesuai topik. Tanpa tulisan 777 berlebihan.
- Alur wajib: SHOTBOOK/beat sheet dulu → satu shot contoh bersuara → user lihat → baru render penuh per segmen → contact sheet + metrik diam/jerk → satu ronde perbaikan P0/P1. Jangan klaim "mulus total" dari metrik; putaran Upin harus mesh GLB 3D beneran diputar sudut(t) (lihat skill finn-blender-3d-upin-rotation + voxa3d-upin-rotation), morph gambar 2D memang selalu patah/ghost.
- Kartu shot versi kita dicatat namanya tiap video biar bisa dipakai ulang dan tidak ngulang pass dangkal yang sama; review habis tiap video, lipat pelajaran ke kartu berikutnya.

## Keamanan & free-only
- Repo berisi installer, script capture, script publish ke sosmed, integrasi API key (.env) — tidak dijalankan mentah, tidak masukin key, tidak publish otomatis. Publishing tetap manual atas perintah user per postingan.
- SFX/BGM: hanya generate lokal atau sumber lisensi jelas dengan atribusi dicatat; jangan download aset orang tanpa cek lisensi.
- Capture halaman: hanya halaman/aset milik user atau yang memang publik buat bukti; jangan capture sesi login orang.
