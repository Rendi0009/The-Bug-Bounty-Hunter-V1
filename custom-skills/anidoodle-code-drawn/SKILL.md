---
name: anidoodle-code-drawn
description: Anidoodle (alexgreensh/anidoodle) — art & animation written as code, 32 hand-drawn styles, drawing timelapse, deterministic renderFrame, character consistency, launch film, music composed as data, gate/verify checks; for Detektif 777/Web3-Upin video & illustration
---

# Anidoodle — gambar & animasi ditulis pakai kode (adaptasi alexgreensh/anidoodle)

Sumber: github.com/alexgreensh/anidoodle (Apache-2.0, commit 4c782c8, dicek 15 Des 2026). Ini adaptasi pola parafrase orisinal, BUKAN salinan engine/script upstream. Installer plugin, `npm install`, download Chromium, dan sound pack opsionalnya (ratusan MB) TIDAK dijalankan/diunduh — free-only, dan unduhan besar wajib izin user dulu. Narasi berbayar/provider luar tidak disentuh; kita pakai Ardi lokal. Tidak ada red flag kredensial/eksfiltrasi di README + SKILL.md yang dibaca, tapi script upstream tetap tidak dieksekusi mentah.

Inti: ilustrasi, loop, film, explainer, dan web art digambar seluruhnya pakai kode — satu fungsi murni melukis tiap frame, fungsi lain menyusun skornya. Sumber yang sama menggambar ulang piksel + bunyi yang sama di mesin mana pun, ukuran berapa pun. Engine itu separuh gampang; yang bikin karya dibuang adalah: nggak ada poin, subjek cuma ikon dirinya sendiri, gaya cuma ganti palet, musik nggak punya bentuk, atau user capek menyetujui potongan-potongan kecil.

## 1. Intake dulu, baru gambar
Tanya hanya yang belum jelas dari request, satu-satu, rekomendasi kita duluan: bikin apa, gaya apa (atau 3D — satu medium per film), bentuk apa (9:16 / 1:1 / 16:9 / 4:5 / W×H bebas), durasi berapa (jangan dibatasi), bunyi apa (senyap / musik gaya+mood / narasi), karakter siapa. "Lu aja yang milih" = pilih dan bilang alasannya satu baris. Jawaban ditulis jadi brief pendek sebelum menggambar. Buat proyek kita default-nya sudah terkunci: 720×1280, Upin resmi hadap audiens tanpa laptop, @ItemUpin25, Web3/crypto/AI umum, narator Ardi — jangan tanya ulang yang sudah diputuskan user.

## 2. Tujuh hukum
1. **Tiap karya ada poinnya.** Still: satu ide, satu subjek fokal, satu cahaya. Film: satu transformasi, satu payoff, satu token visual yang kembali.
2. **Sebutkan realism-nya.** Namai anatomi, sudut pandang, dan referensi nyata yang dibuka — hewan, benda, orang sama saja. Subjek dari elips/kapsul = ikon rambu, bukan makhluk.
3. **Gaya = cara membuat tanda.** Ganti medium, tepi, dan urutan tanda, bukan cuma palet. Satu gaya diwarnai ulang jadi gaya lain = gagal.
4. **Buktikan look di SATU still, lalu bangun sampai selesai.** Sesudah itu gate persetujuan lebih mahal dari yang diselamatkan. (Obat render buta berulang kayak Upin v1–v11.)
5. **Kontrak deterministik mutlak.** Fungsi murni dari `(frame, env)` (+ log input buat interaktif), acak hanya `rng(seed)`, tanpa jam dinding, tanpa `ctx.filter`. Nggak ada aset generate; gambar bawaan user boleh ditanam pakai hash. Tekstur = geometri + tile seeded.
6. **Musik dapat rencana, bukan kata sifat.** Gaya + mood per bagian, nada ditulis sebagai data, lalu diukur. Kita nggak bisa dengar — satu manusia dengar sebelum ship.
7. **Satu mengarahkan, satu membangun, dua-duanya menulis.** Sesi menurun = reset; file adalah memorinya (brief, ledger, catatan keputusan).

## 3. Routing: bikin apa → workflow apa
- Still (hero/spot/cover/poster/seri) → workflow still + format.
- Gambar yang menggambar dirinya (timelapse/making-of) → drawing-process.
- Loop/stiker/logo animasi/header ambient → workflow loop.
- Film cerita durasi bebas → workflow film panjang.
- Film 3D / motion graphics 3D (tipe ekstrusi, objek, kamera ruang) → three-d.
- Explainer/infografik, mesin yang membongkar diri buat menjelaskan ide → explainer + machines.
- Launch/product video, motion graphics 2D → launch-video (+ kit + cek fakta klaim); satu dunia satu kamera → motion-film.
- Film brand orang (logo/font/sponsor persis) → brand-film: elemen diimpor & disetujui sebelum board pertama.
- Art buat situs / animasi web reaktif UI → site-art + interactive.
- Pelajaran menggambar → teach-drawing (step sheet + timelapse ber-caption, tiap langkah: yang dicari, caranya, kesalahan umum).
- Karakter identik di semua gaya/pose/shot → character-consistency + anatomy.
- Gaya ditiru dari gambar user → adapt-a-style: pinjam tangannya (tanda, tepi, palet, kertas), jangan pinjam gambarnya.
- Skor/soundtrack → music; narasi/word timing/subtitle → narration.

## 4. 32 gaya = 32 tangan, bukan 32 palet
Tiap gaya cara membuat tandanya sendiri: taper nib, bleed wash, scumble kapur, tepi sobek kertas potong, halftone drum riso, satu garis ukir spiral jadi bulan. Subjek berubah bentuk di tiap tangan kayak digambar 32 ilustrator beda. Pilih satu buat brand, semua gambar berikutnya datang dengan tangan yang sama; seed baru = gambar saudara segaya.

Katalog (nama → cara dibuatnya): ballpoint (satu biro, tone dari posisi hatching), broken colour (dab warna tak tercampur, impresionis), chalkboard (scumble sisi kapur + debu), charcoal erasure (arang digambar-dihapus-digambar, ghost dipertahankan), coloured pencil (hatching pensil searah di kertas krem bertekstur), crayon (scribble lilin melewati lembah kertas), cut-paper collage (kertas sobek/potong, tanpa garis gambar), cyanotype blueprint (drafting ruling-pen di lembar cyanotype), dream glaze (glaze resin-minyak tipis, tanpa stroke terlihat, tepi keras), embroidery (benang dijahit di linen dalam hoop), flat vector (bentuk geometris crisp + grain + long shadow), folk-tale storybook (foreground lukis larut jadi garis pensil di kertas krem), ink & line-wash (wash dulu, baru nib fleksibel), isometric (cutaway isometrik 2:1 bidang flat-shaded), low-poly 3D (segitiga flat-shaded digambar kode), marker comic (fill cel flat + satu kontur berat), mid-century gouache (bentuk matte opak, tepi dry-brush, garis lepas), newsprint halftone (satu screen hitam + spot colour di koran), painted oil (stroke bristle + impasto di kanvas bertone), paper-craft (kertas potong berlapis, gerak on-twos), pencil & watercolour (wash nggak pernah penuh mengisi garis pensilnya), pixel art (palet tetap 16 warna di grid resolusi rendah), risograph (drum tinta overprint lewat registrasi), rubber-hose (tinta kartun 1930-an, tungkai lentur, film grain), scratchboard (garis putih digores dari tanah liat hitam), single-line engraving (satu spiral tak putus, lebar = tone), stipple (titik pena, kerapatan = tone), storybook (pensil + watercolour buat karakter), sumi-e (satu kuas penuh di kertas penyerap), toy brick (bata plastik berstud, dibangun lapis demi lapis), vintage scrapbook (ukiran, judul huruf potong, kartu ditempel di kertas tua), woodcut/ukiyo-e (keyblock ukir + blok warna di washi).

Pelajaran buat kita: ganti gaya video = ganti cara tanda dibuat + urutan munculnya, bukan ganti warna latar. Panel cream-pastel Web3 vs gelap-neon Kasus itu baru palet; naik kelasnya kalau mediumnya ikut beda (mis. blueprint cyanotype buat bedah kontrak, chalkboard buat explainer serius, marker comic buat hook lucu, risograph buat poster).

## 5. Gambar yang menggambar dirinya
Tiap gaya kirim gambar jadi + film pembuatannya dari sumber yang sama, dalam urutan seniman medium itu bekerja: watercolour = pensil dulu lalu wash terang ke gelap; woodcut = keyblock lalu tiap blok warna; pixel art = blok bentuk flat lalu shading cluster. Nggak ada fade-in: tiap stroke tumbuh, tiap wash menyebar dari titik kuas menyentuh, frame terakhir film = still-nya piksel demi piksel. Ini timelapse + making-of + diagram explainer sekaligus.

Buat kita: diagram alur wallet→kontrak, checklist, dan panel bukti bisa "digambar" tanda demi tanda sinkron narasi Ardi, bukan muncul fade/pop generik. Frame akhir harus sama persis dengan still yang disetujui.

## 6. Workflow
**Still:** (1) ide satu kalimat + subjek fokal + cahaya. (2) buka referensi nyata buat apa pun yang eksis, catat yang mana. (3) pilih gaya, baca resep plate-nya dulu. (4) gambar dalam urutan medium itu. (5) render ukuran penuh, detail pass di crop (muka, tangan, kaki, sambungan), kritik tertulis. Satu persetujuan. (6) kirim semua ukuran/bentuk dari sumber yang sama, sebutkan reproducibility terbukti (hash sama dua render).

**Loop:** kayak still + semua gerak periodik sepanjang loop, subjek nggak pernah berhenti, ada yang bergerak tiap detik. Cek seam frame terakhir vs frame 0. Satu persetujuan, di file bergeraknya.

**Film:** (1) cerita tiga kalimat (setup, transformasi, payoff) + tokennya; film panjang = spine + satu baris per bab; launch/brand tambah board yang lolos cek. Nggak bisa nulis = berhenti. (2) grid beat: satu beat = 60 × fps / bpm frame, bpm dari skor brief; satu tabel cue memegang semua nomor frame, checker jalan saat load. (3) referensi nyata. (4) SATU look still frame tersulit, dikritik tertulis → persetujuan. (5) SATU sampel musik 8 detik → persetujuan. (6) bangun film utuh; cek mekanis jalan terus, cek file persis yang dikirim sebelum ada yang lihat versi. (7) kritikus segar, bukan pembangunnya: sesudah storyboard, tiap scene, dan render penuh — penilai baru yang nggak lihat prosesnya mengembalikan masalah berperingkat + timestamp + vonis; perbaiki yang terbesar, kritikus BARU cek ulang; maks 3 ronde, dicatat di ledger. (8) persetujuan final; bilang apa yang terverifikasi dan apa yang nggak bisa. Maks tiga gate persetujuan — persetujuan itu anggaran, belanjakan di tempat salah itu mahal.

**No dead air:** apa pun yang bergerak, ada perubahan terlihat tiap detik. Film menggambar-diri dinilai di lantai lebih halus; freeze tetap gagal.

## 7. Craft bar (uji: ilustrator manusia bangga ship ini, atau rakitan bentuk mekanis?)
Yang paling sering menenggelamkan: subjek dari elips, satu gaya diwarnai jadi gaya lain, benda fade-in bukan digambar, orang sendi karet, karakter digambar beda tiap shot. Lolosnya: control point ditaruh tangan di atas anatomi nyata; tanda + tepi + urutan tanda semua berubah; wash lalu pola wet-on-damp lalu garis, satu cahaya bernama, bayangan jatuh; karakter satu definisi dipakai semua shot/pose/gaya.

Karakter konsisten: bangun sekali (proporsi, tanda khas, palet, siluet), lalu tiap shot/pose/gaya memakai definisi yang sama — dari woodcut sampai toy brick tetap orang yang sama. Ini persis kebutuhan Upin: satu definisi resmi (hoodie hitam/kuning, mata neon cyan, antena spiral, tanpa laptop), jangan gambar ulang bebas tiap versi sampai mukanya berubah.

## 8. Musik dikomposisi di kode
Nada ditulis sebagai data, engine yang membunyikan; nggak ada rekaman di repo inti. Gaya musik = kosakata buat dikomposisi, bukan preset: 21 gaya (lo-fi electronic, house, synthwave, orkestra, jazz, folk, piano solo, dll) memberi bunyi, groove, dan bahasa harmoni; akor, motif, dan bentuk ditulis baru tiap film. Gaya memberi bunyi, nggak pernah memberi nada.
- Instrumen dimodelkan: piano grand/upright, Rhodes/Wurlitzer, organ tonewheel/pipe, mallet & bell, string section pemain terpisah, brass, flute/clarinet, choir vokal, gitar nylon/steel/elektrik, harp, empat bass.
- Drum kit nyata di kode (akustik, 808, 909, dusty, brushes, orkestra + timpani), tiap hit sedikit beda.
- Lo-fi beneran: sampler 12-bit, tape wobble + hiss, vinyl crackle, kick bikin mix bernapas.
- Mix: EQ per part, drum bus, reverb hall/plate/convolution, master loudness streaming.
- Cek skor sebelum ada yang dengar: kunci & mode, loudness, masking, keseimbangan tiap part, dan novelty (gagal kalau bunyinya kayak lagu dikenal / mengutipnya).
- SFX kit: 14 efek berlapis seeded, di-cue ke frame persis, skor ducking di bawahnya; efek hanya di perubahan arah nyata, satu riser + satu impact per film; di bawah musik orang lain hanya tap tak bernada.
- Sound pack opsional (rekaman 8 instrumen akustik asli, unduhan hash-pinned ratusan MB): tanya user dulu, jangan unduh tanpa diminta; tanpa pack skor tetap bunyi sama.

Buat kita: musik latar video ditulis sebagai data (motif + akor + bentuk ngikutin durasi), diukur loudness-nya, ducking di bawah narasi Ardi — bukan loop generik ditempel.

## 9. Launch film & motion graphics
Spec diisi data: nama produk, prompt yang user ketik, jawabannya (gambar, layar produk sendiri, atau film), sedikit kata, baris install. Dipotong di beat: chat mengetik sendiri, jawaban mekar terbuka, lettering full-frame, end card menahan baris install cukup lama buat disalin.
- Empat bentuk satu timeline (16:9, 1:1, 4:5, 9:16), tiap bentuk dikomposisi ulang buat frame-nya, tipe tetap terbaca di HP.
- UI produk digambar dari data, item spring dari state sebelum ke sesudah.
- Bunyi dari gambar: tiap ketik, tekan, mendarat dapat efeknya sendiri di posisi kejadiannya, di atas skor film itu.
- Ship: render semua bentuk + poster + caption (.srt/.vtt), cek sinkron audio-video + peak di file kiriman, gagalkan frame yang tepinya motong teks.
- Aturan editor galak: bilang ini apa dalam 5 detik, jangan taruh kata di atas art, potong di downbeat, frame pertama = thumbnail, teks ditahan cukup lama buat dibaca, nggak ada potongan slide-deck, nggak ada exit blur, bunyi dimaster buat feed, tiap klaim di layar ada sumbernya.

Buat kita: pola launch ini kepakai buat video pengenalan channel/fitur: hook 5 detik, chat/panel mengetik, jawaban mekar, end card @ItemUpin25 ditahan. Klaim angka (reward, harga) wajib ada sumbernya — nyambung pelajaran Kasus 004.

## 10. Interaktif & bawa gambar sendiri
- Web yang menyadari user: maskot ngikutin kursor & reaksi tombol, hero menggambar diri saat scroll, pendamping form menutup mata di field password dan sorak saat sukses. Satu modul ES kecil + elemen custom, tanpa framework, jalur reduced-motion + keyboard. Tiap frame tetap fakta dari input yang membawanya.
- Cocokkan gaya: tunjukkan gambar kesayangan, pelajari tangannya, gambar subjek baru pakai tangan itu — pinjam gaya, jangan gambarnya.
- Rekreasi foto: foto diukur tone + arah bulu/kain, tiap tanda terlihat digambar kode (scratchboard/woodcut/satu garis ukir).
- Pelajaran menggambar: bangun ulang jadi step sheet + timelapse ber-caption.

## 11. Engine & alat (pola, bukan perintah jalanin upstream)
Art core portabel nggak tahu DOM/backend; W, H, fps, durationFrames dari meta film. Empat backend satu core (playwright, html-player, remotion, hyperframes). 3D three.js dirender ke frame yang sama biar semua alat jalan di film 3D. Kamera (pan, dolly, lens/dolly zoom, parallax, shake) + slow-mo/freeze sebagai fungsi waktu. Seam antar-scene = potongan yang membawa gerak; motion blur subframe dari kecepatan layar terukur, dirata-rata di linear light, shutter 180.
Alatnya sebagai pola cek kita: scaffold proyek still/film; still/render dengan hash dua kali gambar (reproducible terbukti); gate (determinisme, kontrak, dead air, artefak, cek 3D — dan gate harus bisa gagal, self-test); verify-export QA di file hasil render (frame, durasi, skor, sinkron A/V, true peak sesudah encode, seam loop); framecheck teks utuh + cukup lama dibaca + bebas zona HP 9:16; ship = semua cek di file persis yang dikirim, cek yang nggak bisa melihat = FAIL; motionscan/layerscan (potongan slide, carousel, dissolve, teks residu, tipe kecepetan, bentuk di atas muka); lock shot yang disetujui dibekukan.
Format dari satu sumber: PNG, MP4 + skor, GIF, WebM, animated PNG transparan, satu HTML self-contained offline (~100 KB) yang menggambar ulang semuanya tiap dibuka.

## 12. Batas jujur
Kita nggak bisa dengar skor/suara, nonton film bergerak, atau pakai karya interaktifnya — tiap klaim soal itu datang dari pengukuran atau manusia; bilang yang mana. Centang hijau itu klaim sampai dijalanin ulang. Render satu frame skala 2x sebelum percaya still: layer yang di-blit lewat transform salah kelihatan bener di 1x dan rusak di 2x.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3: brief pendek terkunci → satu look still frame tersulit disetujui user → bangun utuh → contact sheet per beat + kritikus segar → ship cek di file kiriman. Maks tiga gate, jangan minta persetujuan potongan kecil.
- Upin satu definisi karakter dipakai semua shot/gaya; putaran 360 tetap mesh GLB (skill Finn + Voxa3D), bukan morph 2D — anidoodle nggak mengubah itu, dia nguatin kontrak frame murni + seed + hash.
- Gaya per topik: blueprint/chalkboard/ballpoint buat bedah serius, marker comic/rubber-hose buat hook, risograph/newsprint buat poster angka, sumi-e/woodcut buat jeda sinematik. Ganti medium + urutan tanda, bukan cuma palet.
- Panel/checklist/diagram digambar tanda demi tanda sinkron kata Ardi; frame akhir = still yang disetujui.
- Musik ditulis data + diukur + ducking; SFX cuma di perubahan arah nyata.
- Klaim di layar ada sumbernya, teks lolos framecheck zona aman 9:16, no dead air tiap detik ada yang berubah.
