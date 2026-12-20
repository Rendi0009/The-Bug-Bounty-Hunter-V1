---
name: marketing-videos-remotion
description: Marketing Videos (sub-level/marketing-videos) Remotion launch films — 5 skills remotion-marketing-video motion-from-reference device-3d-stage ai-cinematic-broll video-audio-stack, timing as data, continuous geometry, dual 16:9/9:16 editions, supersampled render
---

# Marketing Videos — launch film pakai Remotion (adaptasi sub-level/marketing-videos)

Sumber: github.com/sub-level/marketing-videos (link user "sub-level/mark" terpotong; repo aslinya marketing-videos), MIT, commit 696073f, dicek 15 Des 2026. Bukan satu skill — proyek Remotion utuh berisi 5 skill di `.claude/skills/` + scaffold + docs/process.md + case studies. Script/installer upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Inti: film ditulis agen sebagai komposisi Remotion, tiap frame fungsi murni dari nomor frame; timing jadi data, edit jadi diff, varian jadi props, frame diverifikasi kayak unit test. Contoh filmnya render tanpa provider AI/kredit apa pun (type+geometry+dust / captions+cards+counters) — jalur gratisnya itu. Higgsfield (footage AI) dan Epidemic Sound (musik) berbayar: free-only, jangan bayar/masukin token tanpa perintah user; ganti generate lokal / stills sendiri / musik lokal.

## Peta 5 skill aslinya
1. **remotion-marketing-video** (inti): grammar komposisi — struktur scene, matematika timing, kinetic caption + typed line, spring/interpolate, output ganda 16:9/9:16, edisi terang/gelap, verifikasi, render.
2. **motion-from-reference**: grammar gerak diturunkan dengan MENGUKUR film referensi frame demi frame, bukan kesan.
3. **device-3d-stage**: perangkat 3D asli (HP/laptop/jam) di dalam komposisi, rekaman produk asli main di layarnya, kamera yang bercerita.
4. **ai-cinematic-broll**: pipeline footage AI — look bible, character reference, stills-first approval gate, image-to-video identity-preserving, presenter ad.
5. **video-audio-stack**: sound design tiga lapis, kurva volume per frame, sourcing musik/SFX berlisensi, validasi musik pakai ffmpeg.

## Filosofi komposisi (remotion-marketing-video)
- **Satu film, bukan slideshow**: backdrop persisten dengan busur warna emosional + chrome global tipis (progress bar, chip seri, brand mark) membingkai tumpukan scene. Scene berganti, dunia tetap.
- **Cerita dulu**: script/narasi bisu hidup sebagai cue bertiming-frame, satu sumber kebenaran yang dibaca scene, caption, dan audio. Copy dipangkas biar caption portrait tidak lewat tiga baris.
- **Pacing terbaca > pacing rapat**: tiap baris dapat waktu bacanya + satu beat napas. Penonton bilang tidak sempat baca = tambah waktu, jangan potong copy.
- **Motion design, bukan slide**: elemen baru LAHIR DARI elemen yang digantikannya. Scene yang mount bentuk jadi lalu fade = slideshow ber-easing. Satu geometri hidup terus melintasi urutan dan bertransformasi (pola GeometryWords).
- **Bangun tegas**: pilih default kuat, nyatakan asumsi, bangun, tawarkan tuas penyesuaian spesifik. Jangan tanya konfigurasi di depan.

## Struktur proyek & timing (sumber bug paling umum)
- Satu folder per video: `tokens.ts` (palet, font, FPS, durasi SCENE, TOTAL_FRAMES, SCENE_START), `script.ts` (cue narasi per frame, relatif scene), komposisi utama (Backdrop + Audio + Series scene + GlobalChrome), wrapper portrait tipis, `scenes/`, `components/`. Tiap film baca FPS dari tokens-nya sendiri — import konstanta film lain bikin retime diam-diam gagal.
- Aset lewat `staticFile()`, bukan path string mentah. Audio berlisensi tidak masuk git.
- Durasi scene dalam frame di satu konstanta SCENE dengan komentar timecode; TOTAL_FRAMES SELALU hasil jumlah, tidak pernah hardcode. Ekspor juga SCENE_START (frame absolut): backdrop/chrome di luar Series baca frame absolut, scene baca frame relatif scene. Nyampur dua ini bug tersering.
- Caption bertiming-frame: pakai Series polos tanpa overlap transisi biar total = jumlah persis dan nomor cue bisa dipercaya. TransitionSeries: total = jumlah scene − jumlah transisi × durasi transisi; lupa ngurang = audio desync.
- Validasi still di frame SCENE_START.scene + offset, bukan offset mentah.

## Grammar animasi
- Spring buat entrance, menggerakkan opacity + satu transform; delay = frame dikurangi delay. Rasa: smooth (damping tinggi), snappy, bouncy, heavy (massa besar).
- Interpolate SELALU clamp dua sisi, tanpa kecuali, biar nilai tidak bocor ke frame tetangga.
- Kinetic caption gaya rumah: kata per kata naik+blur+fade, stagger ~2 frame, kata masuk ~9 frame, substring penekanan warna aksen, scrim radial lokal di bawah teks hidup biar terbaca.
- Angka dianimasikan sebagai angka, diformat saat render; jangan animasikan string terformat.
- Ikon dari SATU set per proyek, diwarnai ulang via filter. Jangan gambar glyph sekali pakai.
- UI asli > mockup: komponen produk asli bisa jalan di dalam komposisi di belakang runtime shim (stub host API, seed state deterministik per frame) biar demo tidak pernah drift dari produk.
- Primitif bersama: KineticCaption, TypedLine (ngetik per huruf lalu SWEEP keluar, bukan fade), LetterLine (opacity per huruf: sweep/crossfade cermin/gelombang terang), GeometryWords, DustField, MusicBed/SfxCue.
- Ukuran type itu pengukuran: cap height sekian px di frame 1080 = font sekian px. Portrait dapat ukuran SENDIRI, bukan angka landscape diskala.
- Background juga sistem: titik drift linear + twinkle = star field murahan. Dust yang bener: tiap mote kedalaman sendiri, jalur dua-sine sendiri, periode napas sendiri. Verifikasi: komposit tiga frame beda sedetik ke kanal R/G/B — jejak paralel = star field.

## Motion from reference (mengukur, bukan mengira)
- Kegagalan klasik: nonton referensi 4x, bentuk kesan, bangun kesannya. Kesan selalu salah di hal yang penting: type lebih kecil dari dugaan, hold lebih pendek, yang bikin terasa mahal satu gerakan kontinu yang tidak disadari.
- Ekstrak SEMUA frame (film 26 detik < 800 frame; momen yang perlu dipahami ~200) lalu ukur empat pembawa film: (1) ukuran type sebagai rasio cap height / tinggi frame; (2) type-on — diff frame berurutan buat nemu frame tiap huruf muncul; (3) type-off — tepi kiri/kanan tinta terlihat per frame selama exit (di sini referensi menang/kalah); (4) panjang hold.
- Yang disalin GRAMMAR: pacing, cara type datang/pergi, gerak geometri, kerja kamera, letak senyap. Bukan footage/musik/karakter/script-nya. Grammar ditulis prosa dulu sebelum kode.
- Aturan geometri kontinu: di motion design bagus geometri tidak pernah restart. Elemen baru lahir dari elemen yang diganti — berlaku umum melampaui lingkaran.
- Casting table: tiap beat referensi dipetakan ke konten sendiri urut, fungsi sama (beat | tugasnya | konten kita). Semua hasil ukur masuk tokens sebagai data bernama.

## Device 3D stage
- Rekaman layar dalam bezel gambar = kelihatan rekaman layar dalam bezel gambar. Model asli, diterangi bener, rekaman asli main di kacanya, kamera bergerak = film produk.
- Stack: @remotion/three (canvas three.js deterministik per frame) + three + @react-three/fiber + @remotion/media (frame video ter-decode buat tekstur layar). Versi @remotion/* harus SAMA PERSIS dengan versi remotion di package.json.
- Layar = CanvasTexture yang disuapi video headless: tiap frame ter-decode digambar ke OffscreenCanvas, tekstur ditandai dirty. Hook tekstur video lama deprecated, jangan dipakai. Tekstur ditag NoColorSpace biar sampler mengembalikan byte ter-encode rekaman, bukan hasil decode ulang.
- Gotcha yang menggigit berurutan: render/still butuh `--gl=angle` (tanpa itu canvas WebGL kosong tanpa error); kamera diset di layout-effect bukan effect biasa; advance waktu manual saat render, invalidate hanya di studio; tahan delayRender sampai model/tekstur siap; render final supersampled.
- Framing: kamera naratornya, film tidak butuh caption di atas perangkat. DOM bisa diproyeksikan ke layar (UI terangkat dari kaca) karena kamera/cahaya/skala yang sama dengan film.

## AI cinematic b-roll (disiplin, bukan montage)
- Footage AI murah digenerate, mahal dibikin bagus. Kegagalan: montage klip tak berhubungan rasa stok. Obat: satu cerita, satu cast, satu grade, gate persetujuan manusia sebelum kredit video keluar.
- Kunci sebelum generate APA PUN: CERITA (satu protagonis/pasangan, satu tempat, satu hari/perjalanan berdestination) + LOOK BIBLE (grade, lensa, cahaya, wardrobe/prop berulang).
- Pipeline stills-first selalu: character reference (satu still hero penentu cast/wardrobe/grade) → still tiap beat (murah) → GATE PERSETUJUAN MANUSIA (hard stop: tunjukkan set still lengkap, persetujuan eksplisit sebelum animasi apa pun; di situlah kredit pergi) → image-to-video identity-preserving dari still yang disetujui (start image) → rakit di Remotion.
- Presenter ad: consent dulu, tidak bisa ditawar; jangan bangun presenter dari wajah orang asli tanpa izin.
- Pipeline agnostik provider: model gambar berdukungan referensi + model i2v berkontrak start-image apa pun bisa jalan. Free-only kita: stills generate lokal, animasi dari kode/mesh, jangan bakar kredit berbayar.

## Video audio stack
- Tiga lapis: music bed dengan kurva volume dikunci frame, impact transisi, bunyi UI taktil. Senyap adalah salah satu lapisnya — putuskan apa yang harus senyap.
- Musik berlisensi dicari/diaudisi, divalidasi pakai ffmpeg (durasi/level, jangan sampai musik mati sebelum video habis). Track langganan berlisensi ke pelanggan selama berlangganan: tidak masuk git/repo publik.
- Cue sheet per film kalau cue cukup banyak buat file sendiri; SfxCue/MusicBed primitifnya.

## Edisi tanpa re-edit (aspek, tema, varian)
- Portrait BUKAN re-edit dan BUKAN scale-crop (elemen pojok keluar canvas): komposisi sama dirender native 1080x1920 di bawah context flag. Context tinggal di file SENDIRI — import dari wrapper bikin siklus scenes→wrapper→video→scenes, context undefined, studio layar putih.
- Elemen berjangkar pojok/tepi butuh cabang vertical; lebar hardcode koordinat landscape overflow di 1080; konstanta pusat scene dihitung ulang portrait; rail flex terpusat dan background AbsoluteFill/cover menyesuaikan gratis. Scene baru ditulis sadar-aspek dari hari pertama.
- Tema gelap/terang/campur = context juga, file sendiri; campur = tiap scene nilai sendiri dari satu tabel (cara film berganti ground ala halaman App Store). Silang aspek × tema = enam deliverable dari satu scene tree. Satu komponen pemilik ground; tidak ada scene mengecat background sendiri. Dust hanya buat ground gelap (di putih = kotoran). Logo putih perlu dibalik di edisi terang — gampang lupa di scene yang tidak dicek.
- Edisi partner/locale/kampanye: context menyediakan objek konten (pesan, statistik, titik chart, logo); layout/koreografi identik, konten saja yang tukar. Props terparameterisasi bertipe buat render per audiens dari CLI.
- Jebakan CSS: elemen absolute transform-scale kotak layout-nya tetap ukuran native tapi kotak visual N kali — overflow bocor ke layout body iframe dan menggeser sibling absolute tak terduga per render, kelihatan kayak bug centering padahal bukan. Fix: tiap elemen terskala dibungkus kontainer seukuran komposisi overflow-hidden sendiri; clipping AbsoluteFill saja tidak cukup. Verifikasi: still dengan titik debug di left yang diketahui, baca x pikselnya — harus mendarat dalam 1px.

## Verifikasi & render
1. Still di frame persis sesudah tiap perubahan berarti — dan benar-benar dibaca framenya.
2. Pixel-probe layout (PIL) kalau centering/alignment penting.
3. Frame-step gerak: render segmen pendek / ekstrak frame ffmpeg dan langkah satu-satu. Morph yang "snap" cuma kelihatan frame demi frame.
4. Preview copy terpanjang (locale/edisi terpanjang) — itu yang overflow.
5. Tonton potongan penuh 1x dengan suara sebelum bilang selesai; tonton sekali lagi pura-pura tidak dengar.
- Deliverable supersampled, bukan 1x: di 1x browser men-stair-step elemen berotasi, clip CSS, stroke tipis, tepi WebGL — terasa murah. Render scale 2 lalu downscale Lanczos, tag BT.709, faststart. Draft boleh 1x; yang direview manusia buat poles tidak.
- Master arsip: scale 2, CRF rendah, PNG, bt709, preset veryslow, yuv420p. Portrait/landscape komposisi terpisah, bukan crop. Komposisi berkanvas WebGL wajib flag GL angle atau kosong diam-diam.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3: satu scene tree, edisi 9:16 native (bukan crop), caption kinetik kata-per-kata sinkron narasi Ardi, geometri kontinu antar beat (panel lahir dari panel), backdrop persisten marun/cream + chrome tipis @ItemUpin25, still frame persis + frame-step sebelum klaim mulus.
- Putaran Upin: hero mesh GLB diputar sudut(t) deterministik (device-3d-stage: model asli, kamera terkunci/bergerak bernama, supersample, GL angle) — morph gambar 2D v6–v11 memang selalu patah/ghost.
- Referensi user (anjing SIT STAY JUDGE, satyaXBT): ukur grammar-nya (cap height, frame huruf masuk, sweep keluar, hold), casting table ke konten Upin, jangan salin asetnya.
- Audio: bed lokal + impact transisi + bunyi UI taktil + senyap yang disengaja; musik berbayar tidak disentuh (free-only).
- Nyambung skill: motion-lab-video, cinecode-film-in-code, every-frame-is-code, threejs-game-skills, voxa3d-upin-rotation, finn-blender-3d-upin-rotation.
