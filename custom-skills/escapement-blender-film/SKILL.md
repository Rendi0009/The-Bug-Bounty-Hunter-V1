---
name: escapement-blender-film
description: Escapement (Leonxlnx/escapement) procedural Blender film from Python — production bible brief, one agent per act + director critique, exact transition handoffs/match cuts, GPU lock one render at a time, measured exposure QC, never-too-bright photoreal effects, edit/grade/mix in code on a BPM grid
---

# Escapement — film 3D prosedural Blender dari Python (adaptasi Leonxlnx/escapement)

Sumber: github.com/Leonxlnx/escapement (link user "Leonxlnx/escap" terpotong; repo aslinya escapement), kode MIT (musik/SFX lisensi sendiri, tidak ikut repo), commit 02cf7a4, dicek 15 Des 2026. Repo kena execution-risk check: script/installer upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Bukti produksinya: film sinematik 36 detik dibuat agen coding mengendalikan Blender 5.2 headless dari Python di laptop iGPU — semua objek, material, cahaya, gerak kamera prosedural, tanpa model/tekstur unduhan.

## Arsitektur produksi (yang bikin berhasil)
- **Production bible dulu (`BRIEF.md`)**: satu dokumen brief yang dipegang semua builder — cerita per act, shot list dengan panjang cut dalam frame, aturan look, aturan teknis, aturan klien yang ditambah di tengah produksi. Referensi gaya dipelajari sebelum bangun apa pun; ambil gaya/cahaya/grade/kepadatan detailnya, **jangan replikasi subjeknya** (desain sendiri).
- **Shot table otoritatif (`shotlist.json`)**: tiap shot = id, script, panjang cut, handles. Frame lokal per shot mulai dari 1, termasuk handles buat transisi.
- **Satu agen per act, paralel; lalu director agent mengkritik tiap act; pass kedua menerapkan fix.** Log iterasi per act disimpan (`notes/act*.md`) — catatan revisi jadi data, bukan ingatan chat.
- **Struktur repo**: `lib/` toolkit bersama + generator per act, `shots/` satu script per act dengan pemilih shot, `tools/` render runner + QC + edit/mix, `edit/` EDL + trims + cue sheet, `audio/` manifest tiap suara (sumber, lisensi, penulis) + analisis beat musik.
- **Satu render dalam satu waktu, dikunci global.** Render EEVEE paralel di iGPU pernah bikin bluescreen; lock GPU tidak pernah dibypass. Render panjang jalan antri/background, bukan ditunggu di foreground.

## Transisi mustahil = handoff terukur antar-shot
Inti filmnya: satu mimpi kontinu yang "kabur" dari dunia ke dunia lewat transisi mustahil. Kuncinya bukan efek, tapi **kontrak geometri persis di batas shot**, ditulis di brief sebelum builder kerja:
- **Match cut bentuk**: shot A berakhir head-on objek lingkaran memenuhi ~95% tinggi frame, jumlah spoke persis sama, arah putar sama, motion-blur kencang; shot B mulai dengan komposisi identik, objek berbeda (gear → velg roda). Transisi terbaca karena siluet/geraknya nyambung.
- **Luma dissolve material**: shot A berakhir frame penuh debu hangat tanpa fitur (12 frame terakhir), shot B mulai di dalam awan putih-hangat (12 frame pertama); edit cross-dissolve di zona tanpa-fitur itu. Debu jadi awan.
- **Frame jadi foto**: frame terakhir shot dunia luas dibuat simetris sempurna + hold statis 12 frame, frame itu dipakai jadi tekstur foto cetak di meja; shot berikut mulai foto memenuhi frame persis (kamera ortogonal ke cetakan) lalu whip pull-back. Dunia jadi benda di meja.
- **Dive masuk objek kecil** menutup loop: kamera menyelam ke mekanisme jam saku, kembali ke makro awal. Struktur melingkar = ending terasa dirancang.
- Transisi di dalam satu shot kontinu (studio hancur jadi voxel, terbang pergi, mengungkap canyon) dipakai saat match cut tidak cukup — tapi look dusk-nya disamakan dengan act berikut (elevasi matahari, warna langit/horizon, haze sama).

## Aturan look (anti frame AI murahan)
- Tiap frame: subjek fokal jelas, lapisan kedalaman (occluder depan / subjek / latar), atmosfer (fog/debu/motes/haze), kontras (hitam dalam, specular terang), cahaya termotivasi (practical/strip/matahari). DOF dangkal di close-up.
- **Kepadatan detail adalah permainannya**: bevel di semua tepi keras (cahaya nangkap tepi), variasi material dari noise (roughness/warna, goresan, kotoran), bagian kecil ribuan via loop/instancing (sekrup, rivet, jewel, celah panel, ornamen).
- Kamera termotivasi dan cepat: whip-pan, speed ramp (keyframe ease-in/out), handheld micro-shake, dolly + rack focus. Motion blur ON.
- Palet per act disengaja kontras: kunci hangat vs fill/rim dingin, practical berwarna, saturasi natural, variasi hue per material. Frame abu-abu desaturasi = gagal.
- Render bersih, grade di post: view transform filmik (AgX), jangan crush di render.

## Aturan klien 1 — efek harus terlihat NYATA
Ide boleh mustahil (studio larut jadi canyon, debu jadi awan); **rendering harus terlihat terfoto**. Dilarang partikel VFX acak yang tidak bagus:
- Percikan = logam panas: umur pendek, gravitasi, inti putih-kuning mendingin ke oranye, streak motion-blur, mantul lantai, menerangi sekitar. Sedikit, kecil, singkat.
- Debu = volumetrik, kena cahaya matahari, tepi lembut, berputar turbulen. Motes = jarang, kecil, kebanyakan out of focus, nangkap cahaya kayak debu asli.
- Disintegrasi = potongan material asli (fragmen beton/logam dengan shading, bayangan, massa, motion blur), bukan kubus glowing mainan / confetti melayang.
- Tanpa partikel glow sci-fi, sparkle pelangi, spek acak merata, bit emissive "magic", efek kartun. Ragu = lebih sedikit, lebih besar, cahaya lebih baik, motion-blurred.
- Suara: aset gratis asli terunduh saja, tidak pernah SFX/musik sintesis sendiri (di proyek kita: musik lokal kita + Ardi; catat lisensi tiap file luar).

## Aturan klien 2 — tidak pernah terlalu terang; warna kaya
Kegagalan paling sering di still pertama: cahaya terlalu terang, frame blown-out/milky/washed-out.
- Ekspos kayak referensi makro: mayoritas frame bayangan dalam + mid-tone kaya, highlight cuma buat specular kecil, tepi, practical. Area putih/near-white besar = gagal (flash disengaja 1–3 frame di edit satu-satunya pengecualian).
- Turunkan energi cahaya, densitas fog, kekuatan emisi; kontras datang dari kegelapan, bukan cahaya lebih banyak.
- Fog/haze tidak boleh mengangkat hitam jadi abu milky: bayangan tetap gelap (p5 luma < 0,08 interior/makro), volume tipis terlokalisasi (shaft, pool), bukan sup global.
- Practical (strip/panel/lampu/light bar) terbaca sebagai sumber cahaya berwarna bertekstur intensitas sedang: struktur diffuser/LED kelihatan, gradien lembut, sedikit warna (strip 4500–5600K, lampu belakang merah dalam), puncak display ~0,8–0,9, tidak pernah bar putih solid berhalo. Emisi rendah (orde 2–8, bukan 20–100), area light yang menerangi.
- Refleksi practical di cat/lantai mempertahankan warna, tidak clip. Bloom nyaris tak terlihat; compositor memasang highlight shoulder yang menggulung nilai terang sebelum putih — jangan dilawan energi lebih.
- **QC terukur wajib tiap still yang dinilai**: script exposure check menilai clipped highlights, lifted blacks, warna dull (ketat: maks ~0,5% clipped, ~2% near-white; mode daylight buat eksterior siang). Setiap kegagalan TOO BRIGHT / OVEREXPOSED / WASHED OUT / DULL COLOUR diperbaiki **di scene** (energi, material lebih kasar/gelap, highlight lebih kecil), bukan cuma di post, sebelum lanjut. Frame transisi disengaja (di dalam debu/awan, flash) dicatat sebagai pengecualian.

## Aturan teknis render (laptop tidak boleh crash)
- Test still dulu: resolusi 50%, samples rendah, dilihat sebagai gambar. Motion check: render animasi JPEG resolusi ~40%, samples rendah, step 2, dibuat contact sheet ffmpeg, dilihat. Baru render final.
- Budget final: ≤~30 detik/frame di resolusi penuh (diukur satu still full-res, log mencetak waktunya). Polycount waras (<~8M tris terlihat), volumetric tile tidak terlalu halus, tanpa tekstur 8K (semua prosedural).
- Shot gerak cepat boleh render 83% resolusi + samples lebih sedikit lalu upscale — dicatat jujur, bukan disembunyikan.
- Satuan meter, skala dunia nyata buat DOF benar; scene makro boleh dibangun besar + fstop kecil/lensa panjang memalsukan makro, tapi DOF harus terbaca fotografi makro.
- Toolkit bersama tidak diubah builder act; helper sendiri di modul sendiri. Bug toolkit (mis. shake menimpa key pertama kamera) diperbaiki di toolkit + diumumkan ke semua builder buat cek ulang frame pertama.
- Caveat jujur dicatat di README: rework awan yang terlalu berat membekukan GPU akhirnya tidak dipakai, shot yang dipotong dari edit disebut, path/timing dituning satu laptop spesifik.

## Edit, grade, mix juga kode
- Edit (numpy + ffmpeg): conform shot, transisi (cut, match cut, luma dissolve), grade, halation, grain, letterbox — semua dari EDL/trims sebagai data.
- Mix dari cue sheet, dipotong ke **grid BPM musik** (120 BPM = 12 frame/beat di 24fps): bagian rakitan menghantam beat, bukan kira-kira.
- Manifest audio: tiap file suara dicatat sumber URL, lisensi, penulis; file yang lisensinya melarang redistribusi standalone tidak dimasukkan repo, cuma link + nama file tujuan.

## Terjemahan ke proyek kita
- **Putaran Upin**: ini jalur Blender-nya Finn+Voxa3D dibuktikan produksi nyata — mesh GLB Upin (tanpa laptop, hadap audiens) diimpor Blender/Three.js, turntable 360° keyframe linear, kamera terkunci, motion blur, satu render dalam satu waktu, test still 50% + contact sheet motion sebelum final. Morph gambar 2D v6–v11 memang selalu patah; mesh yang diputar tidak. Blender belum terpasang di VM — Three.js lokal jalan duluan begitu GLB ada.
- **Video Detektif 777/Web3 9:16**: tulis production bible mini sebelum render (beat per detik, handoff transisi persis antar-scene, palet, aturan terang), shot table sebagai data, dua still dulu, exposure QC terukur tiap still (cek clipped/near-white/dull) sebelum klaim bagus, revisi hanya shot yang disentuh catatan user, log iterasi per versi.
- **Transisi scene explainer**: pakai kontrak handoff — panel bukti match-cut ke panel berikut (bentuk/posisi/arah gerak sama), dissolve di zona tanpa-fitur, frame scene jadi foto/kartu di scene berikut, dive masuk ikon menutup loop ke hook.
- **Efek**: terapkan aturan nyata — percikan/debu/disintegrasi fisik atau tidak sama sekali; tanpa glow/sparkle AI murahan; practical neon Upin (mata cyan, sign) intensitas sedang bertekstur, tidak clip putih; latar marun tetap hitam dalam, highlight kecil saja.
- Nyambung: finn-blender-3d-upin-rotation (hero = model jadi), voxa3d-upin-rotation (dapat GLB gratis), cinecode-film-in-code (beat sheet + gate still), every-frame-is-code (frame fungsi murni t), motion-lab-video (anti-jitter deterministik), threejs-video-effects (render mesh lokal).
