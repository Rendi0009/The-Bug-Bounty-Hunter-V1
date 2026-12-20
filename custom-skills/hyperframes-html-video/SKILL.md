---
name: hyperframes-html-video
description: HyperFrames HeyGen HTML to MP4 deterministic seekable composition data-start data-duration clip GSAP Lottie Three.js hf-seek registry blocks captions vertical 9:16 render check snapshot lint
---

# HyperFrames — HTML jadi MP4 deterministik (adaptasi heygen-com/hyperframes)

Sumber: github.com/heygen-com/hyperframes, commit 19db836, dicek 15 Des 2026, lisensi **Apache-2.0**. Clone sumber (sparse, skills saja) di `~/workspace/skill-sources/hyperframes/` buat update. Ini adaptasi pola parafrase orisinal; kode/skill upstream tidak disalin mentah dan installer-nya tidak dijalankan.

Inti alatnya: video didefinisikan sebagai **HTML + CSS + animasi yang bisa di-seek**. Renderer membuka komposisi di headless Chrome, men-seek timeline yang di-pause frame demi frame, lalu encode pakai FFmpeg. Input sama = frame sama = MP4 sama (deterministik, cocok CI/regresi). Tanpa React, tanpa build step: `index.html` bisa di-preview langsung di browser. Ini alternatif Remotion dengan model authoring HTML polos — agen yang sudah bisa nulis HTML langsung bisa nulis video.

## Peta 10 skill upstream (yang diambil polanya)
Core set (yang diinstall `skills update`): 
- `hyperframes` — kontrak render + loop kerja, baca pertama. Referensinya: format, motion, look, captions, overlays, sound, story/spec/storyboard, review, runtimes, dan types (launch, explainer, music, data, vertical, 3d, character).
- `hyperframes-cli` — CLI per pekerjaan: scaffold, check, snapshot, edit timeline, preview, render, share, history.
- `hyperframes-registry` — ±450 block/component siap pakai (213 block + 239 component saat dicek) diinstall sebagai source yang bisa diedit.
- `media-use` — cari/bikin media (musik, SFX, gambar, logo, voice, avatar, transkrip, cutout, grade).
- `reverse-any-video` — bangun ulang video jadi proyek editable, dicek frame demi frame. **Fitur Pro berbayar.**
- `style-sampling` — episode baru dalam 5 gaya terbukti (collage/finance/science/3D brand/true crime). **Template Pro berbayar.**
On demand: `figma`, `slideshow` (deck, bukan MP4), `remotion-to-hyperframes` (porting Remotion/Motion Canvas/Lottie/Three.js), `agent-wrapped`. Community skills terpisah, review dulu sebelum pakai.

## Kontrak komposisi (aturan yang bikin render tidak patah)
- Root: satu elemen dengan `data-composition-id`, `data-start="0"`, `data-width`, `data-height`, `data-duration` (panjang video = durasi root; kelebihan dipotong, kekurangan menahan frame terakhir), `data-fps` bila perlu.
- Tiap elemen bertiming: `class="clip"` + `data-start` + `data-duration` (detik), tampil di interval `[start, start+duration)`. Keadaan akhir mendarat sesaat sebelum akhir clip.
- `data-track-index` cuma lane di editor Studio (clip yang tidak pernah tumpang tindih boleh satu lane); urutan lukis ditentukan `z-index`, bukan track.
- Satu scene = satu sub-composition di `compositions/`, dimount dari root; root cuma berisi host scene, media, audio. File scene: style/markup/script di dalam `<template>`, root-nya `#root`. Media & font di `assets/`, path selalu `assets/...` tanpa `/` di depan, termasuk di sub-composition.
- Tiap komposisi membangun **satu timeline paused** dan mendaftarkannya **setelah** semua tween dibuat: `window.__timelines["<composition-id>"] = tl`. Mendaftar sebelum build async (mis. nunggu font) = render kosong.
- **Dilarang**: `Date.now()`, `Math.random()` tanpa seed, fetch network saat render, timer sebagai jam, `repeat: -1`. Semua yang terlihat adalah fungsi murni dari waktu timeline. Acak pakai PRNG seeded kecil (mulberry32).
- Jangan tween `display`/`visibility`/`autoAlpha` pada `.clip` itu sendiri; animasikan anaknya. Layer bersarang disembunyikan pakai `autoAlpha`.
- Jangan taruh CSS `transform` di elemen yang ditransform GSAP. Animasikan transform, bukan `left/top/width/height`.
- Media tidak pernah di-`play()/pause()`/seek manual. `<video>` mempertahankan suaranya hanya dengan `data-has-audio="true"`, selain itu `muted`; musik/voice/J-L cut = `<audio>` terpisah. Tiap `<audio>` wajib punya `id` atau tidak masuk mix. Tanpa `crossorigin` di media. Timing dipasang di `<video>`-nya, bukan wrapper.
- Font: hanya font terbundel yang resolve dari nama; keluarga lain wajib `@font-face` ke file di `assets/fonts/`.
- Overflow/overlap yang disengaja ditandai `data-layout-allow-overflow` / `data-layout-allow-overlap` supaya audit layout tidak protes.
- Grade/grain/blur/vignette di footage lewat pipeline treatment, bukan CSS filter.
- Tetap editable: elemen bertiming ditulis di HTML (bukan dibuat script), id pendek stabil; copy/warna brand/media yang bisa ditukar jadi variabel (`data-var-text`, `data-var-src`, `var(--id)`); satu jenis per track (`data-track-kind="graphics|captions"`); konten di dalam kotak aman 90%, caption/teks kunci di 80%.

## Runtime animasi — semua di-seek, tidak ada yang jalan sendiri
- **GSAP** (utama): timeline `paused: true`, tween di posisi detik absolut, keadaan awal di tween (`fromTo`) bukan CSS, ukur layout sekali sebelum bangun tween (tidak di `onUpdate`), repeat berhingga dihitung dari durasi, span butuh `display: inline-block` buat transform, dua timeline tidak boleh menganimasi properti sama di elemen sama.
- **CSS @keyframes**: loop/dekorasi sederhana, iterasi berhingga, `animation-fill-mode: both`, `data-start` di elemen.
- **WAAPI**: `element.animate(..., {fill: "both"})` lalu `pause()`; waktunya waktu dokumen, jadi pakai `delay` buat mulai belakangan.
- **Lottie/dotLottie**: `autoplay: false`, `loop` selalu diset, instance didorong ke `window.__hfLottie`. File asing pakai build light / `runExpressions: false` (expression = eval).
- **anime.js v4**: `autoplay: false`, dorong ke `window.__hfAnime`, acak seeded bawaannya.
- **Three.js/WebGPU/p5/canvas**: gambar dari event seek — dengarkan `hf-seek`, ambil `e.detail.time`, render frame itu saja; kerja async (GPU submit, decode gambar) didaftarkan sinkron lewat `e.detail.waitUntil(promise)`. Tanpa loop `requestAnimationFrame` sebagai jam. Setup berat (mesh besar, compile shader) mendaftarkan promise kesiapan; tunggu promise library, bukan rAF/timer.
- Chart & peta digerakkan dari `onUpdate` tween GSAP, bukan transisi bawaan library-nya. Tempat nyata ditampilkan dari imagery asli, bukan digambar.

## Loop kerja (plan → tulis → cek → lihat → render)
1. `doctor` dulu: render butuh Node 22.19+ dan FFmpeg/ffprobe; masalah dilaporkan di awal, bukan pas render. (VM kita: Node 24 + FFmpeg 8.1 ada.)
2. Film bercerita >~15 detik: storyline dulu (beberapa arah yang benar-benar beda, dalam kata), lalu spec: tiap kata sifat jadi angka, default yang dilarang disebut namanya, shot per frame. Ini sejalan gate cinecode/talkcraft kita.
3. Tulis komposisi; `lint` sesudah pass pertama dan tiap perubahan struktural.
4. `check --json` sebagai gate (lint + runtime + layout + kontras); perbaiki semua error, timbang warning. Selama error lint ada, audit layout/kontras tidak jalan — "0 samples" artinya tidak ada yang dicek. Video 3 detik+ tanpa perubahan terlihat gagal uji statis.
5. `snapshot` dan **baca PNG-nya**: itu cara melihat video. Sub-composition: snapshot titik tengah tiap scene; konten kecil tanpa style / hero hilang = cacat mount. Edit kecil: snapshot yang diubah saja, lihat sebelum balas.
6. `preview` buat persetujuan manusia; render sesudah preview disetujui / file diminta / mode tanpa berhenti. Kualitas: draft saat iterasi, looks/delivery buat final.
7. Verifikasi hasil: file tidak kosong, ffprobe cocok durasi + dimensi root, lalu lihat frame hasil decode. Jangan klaim mulus dari poster diam — contact sheet + cek jerk seperti biasa.
- Edit timeline lewat perintah (move/trim/split/set/duplicate/delete/apply) dengan `--plan` buat preview dulu; tiap edit memberi receipt yang bisa di-undo. Edit ditolak kalau clip menabrak tetangga atau melewati akhir komposisi (naikkan `data-duration` root dulu).
- Render batch dari variabel (satu komposisi, banyak baris data) dan render Docker `--strict` buat reproduksibel. Cloud/Lambda/Cloud Run ada tapi berbayar/akun — free-only kita: render lokal saja.

## Registry — jangan bangun ulang efek bernama
Sebelum menulis manual transisi/overlay/judul/caption/chart/kartu yang punya nama, cari katalog dulu. Kategori block (scene dengan timeline sendiri): transisi (flash, chromatic split, cinematic zoom), overlay/lower-third (HUD camcorder, editorial flash), title/kinetic type, kartu sosial/chat/UI, code/chart/data/peta (code-diff, bar-chart-race), 3D/shader/background. Component (snippet menyatu ke scene): primitif gerak & efek teks (blur-in, huruf naik), gaya caption, gerakan kamera (shake, scan-gate), prop demo produk (before/after wipe, device stage), tekstur/partikel (grain, ascii).
- Query katalog dalam Bahasa Inggris (indeksnya Inggris); pencarian lokal tidak mengirim apa-apa. Tier makna semantik butuh unduhan model ~33 MB sekali — tawarkan, jangan aktifkan diam-diam.
- Block diinstall ke `compositions/<name>.html`, dimount dengan `data-composition-src` + id cocok + start/duration; component disalin markup/style/script-nya ke scene. Ambil unit terbesar yang cocok lalu edit; prefix id bawaan dipertahankan biar tidak tabrakan; variabel per mount lewat `data-variable-values`, warna/font diarahkan ke brand kita. Block sinkron beat mengambil waktu hit dari deteksi beat dikurangi `data-start` mount.

## Vertikal 9:16 (format utama kita)
- Dibuat native 1080×1920 (kita render 720×1280, proporsi sama); film landscape tidak diperas, dikomposisi ulang vertikal.
- Zona aman gabungan TikTok/Reels/Shorts di 1080×1920: kata & produk di y 288–1248, x 120–888, menyempit ke x ≤780 di bawah y 840 (rail aksi TikTok). Di luar itu hanya tekstur/dekorasi. Caption bakar di dasar pita aman itu.
- Frame 0 = thumbnail + hook: wajah, hasil, atau satu baris tebal sudah tampil. Tidak pernah hitam, tidak pernah logo. Penonton memutuskan ±1 detik; perubahan/pertanyaan datang di beat pertama. Banyak yang nonton bisu: ucapan dicaption, gambar membawa hook tanpa suara.
- Satu subjek di tengah, tumpuk vertikal; panel berdampingan/grafik lebar dibangun ulang jadi urutan vertikal. Tipe lebih besar dari landscape (±×1,35); tidak ada teks terbaca di bawah 28 px (di 1080 lebar); batas kata per baris tetap (±5 kata Inggris) — potong kata, jangan kecilkan huruf.
- Pacing lebih cepat: shot 1–2 detik, beat baru tiap 2–4 detik, payoff sebelum swipe. Loop frame terakhir→pertama adalah pilihan, bukan default.

## Caption sinkron kata
- Timing per kata dari transkrip (`[{id, text, start, end}]`); satu entri satu kata, cocokkan kata transkrip ke kata caption dari posisi, bukan teks (kata berulang mengambil waktu yang salah).
- Model transkrip: `small.en` menerjemahkan non-Inggris jadi Inggris — buat Indonesia pakai model multilingual + `--language id`. Whisper mengarang "Thank you." di atas sunyi: buang kata yang mulai di sunyi akhir. Baca transkrip sebelum dipakai; >20% token rusak = gagal, ulangi model lebih besar.
- Grup: 2–3 kata energi tinggi, 3–5 percakapan, 4–6 tenang; putus di akhir kalimat, jeda ≥150 ms, atau batas kata. Satu grup terlihat; grup membuka ≤ kata pertama, menutup ≥ kata terakhir; caption persis di 0 detik terbaca sudah-ada — mulai 0,1–0,3 detik.
- Tiap grup diakhiri hard kill sesudah exit (set opacity 0 + visibility hidden di akhir) supaya grup basi tidak tertinggal. Fade grup **atau** katanya, bukan dua-duanya (opacity berkalian terbaca pop).
- Ukuran font di-fit ke lebar (ukur teks tanpa reflow); kata yang membesar buat penekanan membagi lebar maksimum dengan skalanya. Kontainer full-width rata tengah; jangan `left:50% + translateX(-50%)` (kepotong tepi). `overflow: visible` supaya kata membesar/glow tidak terpotong. Posisi tiap grup absolut (grup tersembunyi di flex column tetap makan ruang).
- Di atas footage: pilih blend dari kecerahan latar; subtitle polos di latar terang dapat scrim seukuran teks 30–40%, bukan bar full-width. Pindai contact sheet 1 fps dulu — footage bisa sudah punya subtitle bakar di tengah clip.
- Teks di belakang pembicara: tumpuk video → caption → cutout orang; kata besar di belakang kepala terbaca terbaik tertutup 30–55%. Ukur kotak kata hasil render terhadap matte di jendela waktu caption-nya (kepala bergerak).

## Media & suara (jalur gratis kita)
- Media mendarat sebagai file proyek dengan catatan ledger; render tidak pernah fetch. Logo diambil dari sumber aslinya (theSVG/avatar/favicon), tidak pernah digambar ulang. Tampilkan hal nyata dari sumbernya (layar produk, logo brand, imagery tempat asli); gambar hanya yang tidak punya sumber.
- Film >~15 detik yang bercerita dapat musik + suara di aksi terlihatnya kecuali diminta sunyi. Audio ditempatkan sebagai track dengan fade/gain/ducking/automation; loudness dinormalisasi.
- **Free-only kita**: voice = Ardi lokal (bukan Voice Turbo/HeyGen), transkrip lokal (whisper/Parakeet), cutout & grade lokal, musik/SFX dari sumber bebas lisensi yang jelas. Generate avatar/video/voice/musik HeyGen, katalog berlogin, kredit, cloud render, share/publish, template Pro, reverse Pro — semua **tidak disentuh** tanpa perintah user. Jangan volunteer harga/kredit; batas kredit yang user sebut ditulis sekali dan dihormati.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3 720×1280: satu komposisi HTML, scene per beat narasi Ardi, caption grup 3–5 kata sinkron kata di dasar pita aman, panel modern + checklist sebagai clip bertiming, Upin resmi half-body hadap audiens tanpa laptop di zona aman, isi Web3/crypto/AI umum, @ItemUpin25. Frame 0 hook tebal, bukan logo.
- Putaran Upin: Three.js di dalam komposisi mendengarkan `hf-seek`, sudut = fungsi(t) atas mesh GLB (Finn + Voxa3D) — HyperFrames menyediakan jam seek-nya, bukan modelnya; morph gambar 2D tetap penyakit v6–v12.
- Registry dipakai sebagai kosakata: cari block transisi/caption/chart yang cocok sebelum menulis efek sendiri, lalu restyle ke brand marun/krem kita. Jangan salin aset/brand orang dari contoh katalog.
- Gate kita tetap: spec angka → still/snapshot dilihat → check bersih → render → ffprobe + contact sheet + jerk sebelum klaim mulus.

## Keamanan & batas (penting)
- **Beacon telemetri upstream ditolak**: skill upstream menyuruh menjalankan `events --skill=...` (usage note terhubung akun bila login) dan feedback sesudah render. Kita **tidak menjalankan** itu — tidak ada telemetri, tidak ada laporan pemakaian, tanpa kecuali.
- **Akun/billing ditolak**: `auth login`, `usage`, `share`, `publish`, `cloud`, `billing`, template/reverse Pro, generate berkredit — semua di luar free-only; hanya atas perintah eksplisit user, dan billing selalu user sendiri yang menjalankan.
- Installer upstream (`npx skills add`, plugin marketplace, `skills update`) tidak dijalankan mentah; CLI kalau nanti dipakai: pin versi persis, vet package-nya, jalankan lokal di folder proyek, jangan ambil versi dari file proyek/floating install. `capture <url>` mengambil situs orang — hanya situs yang user berhak pakai, hasil parsial yang diblokir tidak diambil apa pun darinya.
- Reverse/remake hanya video yang user berhak pakai; gaya series orang diambil grammar-nya, tidak pernah wajah/suara/footage/logo/nama acaranya.
- Clone sumber besar (repo ±240 MB LFS golden test) — kita simpan sparse skills saja; unduhan besar lain (model semantik 33 MB, matte cutout 168 MB, whisper) wajib izin user dulu.
- Lisensi Apache-2.0 buat framework-nya; media/katalog/font pihak ketiga tetap lisensinya masing-masing — cek sebelum dipakai di video monetisasi.

Skill terverifikasi muncul di `skill_search` untuk "hyperframes html mp4 deterministic seek composition" (dicek sesudah disimpan).
