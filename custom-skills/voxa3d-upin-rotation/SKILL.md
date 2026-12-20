---
name: voxa3d-upin-rotation
description: Voxa3D (voxa3d.ai) image-to-3D GLB buat memperbaiki putaran Upin 360 yang patah-patah — upload gambar Upin resmi tanpa laptop, generate textured GLB gratis, download, lalu putar mesh beneran di Three.js lokal deterministik 60fps dan komposit ke video LEARN CHECK SHARE basis v9. Gunakan saat user kasih voxa3d.ai atau Upin harus berputar mulus 3 dimensi.
---

# Voxa3D — Perbaiki Putaran Upin Jadi Mulus

Sumber: https://voxa3d.ai/ (dicek 15 Des 2026). Pasangan skill
`finn-blender-3d-upin-rotation`: Finn = aturan hero harus model 3D
jadi; Voxa3D = cara gratis dapat modelnya dari gambar Upin.

## Kenapa ini yang bener (pelajaran v6–v11)

- v6 gepeng horizontal = kentang tipis. v7–v9/v11 morph turnaround
  2D 45°/langkah = ghosting mata dobel + lompat proporsi = patah.
  v10 tekstur elips = rusak. Semua karena yang diputar gambar 2D.
- Mesh GLB beneran diputar: samping tetap tebal bervolume, belakang
  punggung hoodie beneran, sudut kontinu tiap frame, tidak ada
  lompatan antar-view. Ini satu-satunya jalan mulus total.

## Fakta Voxa3D (cek ulang sebelum generate, harga bisa berubah)

- Free $0, 100 bonus credits saat signup. Image-to-3D textured
  ~35 credits (~3 menit) → kredit gratis cukup ±2 model textured
  (1 buat Upin + 1 retry kalau hasil pertama jelek).
- Download GLB termasuk di semua plan termasuk Free, dari My Library.
- Upload PNG/JPG/WEBP maks 30 MB. Login Google saja.
- Terms: model hasil generate milik user; Voxa pegang lisensi
  non-eksklusif buat jalanin layanan, berakhir saat konten dihapus.
- Kredit gagal/cancel sebelum jalan dikembalikan; hasil jelek tetap
  motong kredit — jadi input harus bener sekali jalan.
- Domain baru (Juni 2026), trust score rendah (20,6/100 di satu
  situs cek). FREE-ONLY KETAT: jangan masukin kartu/bayar apa pun,
  jangan upload apa pun selain gambar Upin. Minta bayar = STOP.

## Langkah 1 — Input (sudah disiapkan)

- File siap upload: `~/workspace/upin-judge/voxa3d/upin-voxa-input.png`
  (850×1437, Upin resmi hadap audiens, hoodie hitam/kuning, mata neon
  cyan, antena spiral, TANPA laptop, leher nyambung, latar marun polos).
- Aturan input image-to-3D yang bagus: satu subjek utuh di tengah,
  hadap depan, latar polos kontras, tidak kepotong di tepi, tidak ada
  teks/tanda ramai, cahaya rata. Jangan pakai `upin-resmi.jpg` mentah
  (ada laptop + tanda DETEKTIF 777/KASUS 004 ikut jadi mesh).

## Langkah 2 — Generate di Voxa3D (butuh browser + login Google user)

1. Buka voxa3d.ai → login Google (akun user, lewat browser task).
2. Image to 3D → upload `upin-voxa-input.png` → Texture ON.
3. CEK biaya kredit yang ditampilkan sebelum klik Generate
   (target ~35 dari 100 bonus; kalau jauh lebih besar / minta bayar, STOP).
4. Tunggu ±3 menit, putar preview 4 arah: depan muka tidak meleleh,
   samping tebal, belakang punggung hoodie hitam/kuning, antena utuh,
   tidak ada laptop nyangkut. Jelek = pakai 1 retry kredit sisa,
   jangan generate ketiga kalau harus bayar.
5. Download GLB → simpan `~/workspace/upin-judge/voxa3d/upin.glb`.

## Langkah 3 — Putar mulus di Three.js lokal (pipeline sudah siap)

- Renderer: `~/workspace/upin-judge/voxa3d/turntable.html`
  (three 0.180.0 lokal, GLTFLoader, latar transparan, lighting
  3 titik + rim kuning, kamera terkunci hadap audiens).
- Script frame: `~/workspace/upin-judge/voxa3d/render-turntable.mjs`
  — deterministik `rotation.y = angleAt(t)`, 60fps, PNG sequence
  alpha, motion blur subframe, satu putaran 360° 8,4 detik
  (detik 1,3–9,7, ramp halus 15% awal/akhir, awal/akhir hadap audiens).
- Jalankan: `node ~/workspace/upin-judge/voxa3d/render-turntable.mjs`
  (butuh `upin.glb` di folder yang sama; output `frames/`).

## Langkah 4 — Komposit ke video basis v9

- Basis visual = v9 yang user bilang "udah bagus bgt": latar marun,
  LEARN. CHECK. SHARE., @ItemUpin25, kartu Meet Upin/The mood muka
  jelas, tanpa 777, tanpa tulisan "bahas Web3 & lainnya" + lingkaran
  warna, tanpa laptop. JANGAN ubah apa pun selain sumber putarannya:
  ganti morph 2D di `render-v9.py` dengan PNG sequence GLB.
- Encode CRF ≤18, GOP panjang, faststart, 720×1280 60fps.
- Verifikasi: contact sheet 8+ frame (depan/samping/belakang/samping/
  depan) + tonton hasil render. JANGAN klaim "mulus total" dari
  metrik doang — pelajaran v8/v9, user yang menilai. Sampaikan
  sebagai hasil mesh 3D, biar user cek sendiri.

## Parameter anti-patah

- [ ] Yang berputar mesh GLB satu kesatuan, bukan gambar/morph.
- [ ] 60fps, langkah ≤0,75°/frame (360°/8,4dtk), sudut kontinu.
- [ ] Kecepatan sudut konstan + ramp sangat halus, tanpa hold-loncat.
- [ ] Motion blur subframe menyala.
- [ ] Awal/akhir hadap audiens persis, tahan ±1 detik di akhir.
- [ ] Free-only: tidak ada kartu/bayar; upload hanya gambar Upin.
