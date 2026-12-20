---
name: finn-blender-3d-upin-rotation
description: Skill Finn (finnardley.com) Claude+Blender MCP 3D animation diterjemahkan buat putaran Upin 360 mulus di video 9:16 — hero model 3D beneran (GLB dari image-to-3D), jangan model karakter dari nol, jangan morph gambar 2D turnaround, turntable Blender/Three.js deterministik 60fps. Gunakan saat Upin harus berputar 3 dimensi mulus tidak patah tidak tipis, atau user kasih finnardley.com.
---

# Finn Blender 3D — Putaran Upin Mulus

Sumber: https://finnardley.com/ (dicek 15 Des 2026) — "Finn — Free
Skills & Prompts". Situsnya gerbang unduh: tempel link post X Finn
(Share → Copy link) buat ambil file skill post itu. Skill utamanya
`finn-x-blender-mcp.zip`: Claude mengendalikan Blender langsung via
Blender MCP, 50+ template shot 3D, render lokal $0/render. JANGAN
bypass gerbang share/follow-nya; pola di bawah parafrase orisinal dari
deskripsi publiknya.

## Pelajaran inti buat masalah Upin (v6–v11 patah)

1. **Hero jangan dimodel dari nol, jangan dimorph dari gambar 2D.**
   Aturan Finn: subjek hero (karakter/hewan/tangan) harus datang
   sebagai model 3D jadi. Morph antar-view turnaround 2D (45°/langkah)
   SELALU ghosting mata dobel + lompat proporsi = patah-patah, sehalus
   apa pun blend-nya. Gepeng horizontal = kentang tipis. Dua-duanya
   sudah terbukti gagal di v6–v11.
2. **Jalan bener: satu gambar Upin resmi → image-to-3D → GLB
   bertekstur → putar mesh-nya di Blender/Three.js.** Mesh beneran =
   samping tetap tebal bervolume, belakang punggung hoodie beneran,
   tiap frame kontinu subpixel, tidak ada lompatan antar-view.
3. Render lokal deterministik, bukan AI video yang "menebak piksel":
   sudut = fungsi waktu, bisa diulang persis, angle bisa diubah.

## Workflow Upin berputar

### 1. Siapkan model
- Referensi: `~/workspace/your_files/upin-resmi.jpg` (hoodie
  hitam/kuning, mata neon cyan, TANPA laptop — crop/generate pose
  hadap audiens setengah badan, leher nyambung, latar polos).
- Image-to-3D jadi GLB (layanan image-to-3D apa pun yang gratis/
  disetujui user; cek lisensi output + jangan bayar tanpa izin —
  free-only). Simpan `~/workspace/upin-judge/upin.glb`.
- QA model dulu sebelum animasi: putar manual 4 arah (depan/samping/
  belakang/samping), cek muka tidak meleleh, antena spiral utuh,
  hoodie kuning tetap, tidak ada laptop nyangkut, skala proporsi sama
  kayak referensi. Model jelek = ganti model, jangan ditambal morph.

### 2A. Putar di Blender (jalur Finn)
- Blender gratis + Blender MCP plugin, Blender tetap terbuka;
  skill Finn dipasang sekali, lalu perintah `/finn-x-blender-mcp`
  + deskripsi shot 2 kalimat. (Di VM ini Blender BELUM terpasang —
  cek `which blender` dulu; pasang hanya kalau user setuju.)
- Scene: import GLB, origin di sumbu tengah badan, parent ke Empty
  "turntable". Kamera terkunci hadap audiens, focal 50–85mm biar
  tidak distorsi. Lighting 3 titik + rim kuning dari belakang
  (nyambung latar marun), world gelap.
- Animasi: keyframe rotasi Z Empty 0° → 360° selama durasi putaran
  (mis. 8 detik), interpolasi LINEAR buat kecepatan konstan, atau
  ease-in-out halus hanya di 10% awal/akhir kalau mau berhenti
  hadap audiens. JANGAN keyframe per-view.
- Render: 720×1280, 60fps, motion blur ON (shutter 0.5), Eevee buat
  cepat / Cycles buat kualitas, output PNG sequence → ffmpeg.
  PNG sequence = tidak ada judder kompresi antarframe.

### 2B. Putar di Three.js (jalur lokal yang sudah ada)
- three 0.180.0 lokal di astra-edits (lihat skill
  threejs-video-effects). GLTFLoader muat `upin.glb`.
- Deterministik: `model.rotation.y = angleAt(t)` dengan
  `angleAt` = 2π × progress(t), progress linear/ease halus;
  `renderAt(t)` per frame 60fps via headless Chrome → ffmpeg.
  Satu mesh = mulus total, tidak ada ghost.

### 3. Komposit ke video
- Render Upin dengan latar transparan (film transparent / alpha)
  atau langsung di atas latar marun video LEARN. CHECK. SHARE.
- Awal & akhir putaran WAJIB hadap audiens persis (0°/360° sama),
  tahan 1 detik di akhir.
- Zona aman sama kayak v9: judul kiri, kartu Meet Upin/The mood
  kanan bawah muka jelas, @ItemUpin25, tanpa 777, tanpa tulisan
  "bahas Web3 & lainnya" + lingkaran warna.

## Parameter anti-patah (ceklist sebelum klaim mulus)

- [ ] Yang berputar mesh 3D satu kesatuan, bukan gambar 2D/morph.
- [ ] Sudut kontinu tiap frame (60fps, langkah ≤1°/frame buat
      360°/8dtk = 0,75°/frame).
- [ ] Kecepatan sudut konstan atau ease sangat halus, tidak ada
      hold-lalu-loncat.
- [ ] Motion blur subframe/shutter menyala.
- [ ] Encode CRF ≤18, GOP panjang, faststart; verifikasi contact
      sheet 8+ frame + tonton hasil render, jangan klaim mulus dari
      metrik doang (pelajaran v8/v9: user yang menilai patah).

## Template shot Finn lain yang kepakai buat Detektif 777

X-ray/cutaway objek, exploded view, globe berputar, chart 3D naik,
detective case-file desk (halaman slide membuka blueprint), HUD scan,
hero object gelap + callout putih, karakter 2D di dunia 3D (gaya
Ricks Clips), timeline rail, versus comparison. Semua pola yang sama:
model hero jadi + scene Blender/Three.js + kamera/lighting terkontrol
+ render lokal deterministik.

## Batasan jujur

- File skill Finn di balik gerbang share/follow di finnardley.com —
  tidak diunduh/dibypass; yang disimpan pola workflow-nya.
- Image-to-3D bisa berbayar/berlisensi — free-only, tanya user dulu
  kalau ada biaya, dan jangan unggah aset user ke layanan tanpa izin.
- Blender belum terpasang di VM per 15 Des 2026; jalur Three.js bisa
  jalan begitu GLB ada.
