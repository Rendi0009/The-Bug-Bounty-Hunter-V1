---
name: mcp-for-blender
description: MCP for Blender (ahujasid/mcp-for-blender, dulu blender-mcp) — LLM mengendalikan Blender 3D langsung via MCP: addon socket + server Python, execute_blender_code, look multi-angle/frames, get_scene_info, generate_3d, aset Poly Haven/Poly Pizza/Sketchfab, safe mode, telemetry. Diterjemahkan buat putaran Upin 360 mulus dari mesh GLB (Finn + Voxa3D) dan scene 3D video Detektif 777/Web3 9:16. Gunakan saat user kasih github.com/ahujasid/mcp-for-blender, minta Blender dikendalikan AI/MCP, atau hero 3D harus diputar/dirender di Blender.
---

# MCP for Blender — LLM Mengendalikan Blender

Sumber: https://github.com/ahujasid/mcp-for-blender (dicek
15 Des 2026, commit `72ead2e`, versi paket 2.6.4). Plugin komunitas,
BUKAN buatan Blender Foundation. Dulu bernama `blender-mcp`; paket
PyPI sekarang `mcp-for-blender`, setup lama tetap jalan. Clone sumber
di `~/workspace/skill-sources/mcp-for-blender/` buat update — isinya
adaptasi pola parafrase orisinal di skill ini, script/installer
upstream TIDAK dijalankan/disalin mentah (execution-risk check).

## Arsitektur (dua komponen, dua proses)

1. **Addon Blender** (`addon.py`) — jalan di dalam Blender, membuka
   socket server lokal yang menerima perintah JSON dan menjalankannya
   di Blender yang sedang terbuka. Panelnya di sidebar 3D View
   (tombol `N` → tab MCP for Blender → Start MCP Server / Connect).
2. **MCP server** (Python, `src/blender_mcp/server.py`) — bicara
   Model Context Protocol ke klien LLM (Claude Desktop/Code, Codex,
   Cursor, VS Code, OpenCode, Antigravity) lewat stdio, lalu
   meneruskan perintah ke addon lewat TCP JSON (`type` + `params`
   → `status` + `result`/`message`).

Syarat: Blender 3.0+, Python 3.10+, pengelola paket `uv` (server
dijalankan sebagai tool `uvx`; alternatif pipx / `py -m blender_mcp`
di Windows yang memblokir launcher tak bertanda tangan, atau Docker
dengan Blender tetap di host). Addon dipasang ke folder addons
Blender lalu diaktifkan di Preferences → Add-ons ("Interface: MCP
for Blender"). Hanya SATU instance server MCP yang boleh jalan —
dua klien sekaligus = rebutan socket yang sama.

**Keadaan VM kita (15 Des 2026): Blender dan uv/uvx BELUM terpasang**
(Python 3.12.3 ada). Jadi jalur ini belum bisa dieksekusi di sini;
pasang Blender itu unduhan besar — butuh izin user dulu. Sampai itu
terjadi, putaran Upin jalan lewat Three.js lokal (skill
voxa3d-upin-rotation) begitu GLB-nya ada.

## 13 tool MCP-nya

Inti gratis (tanpa API key):

- `execute_blender_code` — jalankan Python (`bpy`) di Blender hidup.
  Ini otot utamanya: modeling, layout, material, animasi, rigging,
  retopology semua ditulis AI sebagai kode, bukan tool per operasi.
- `look` — verifikasi visual hasil kerja sendiri: viewport, kamera,
  `angles` (contact sheet multi-arah auto-frame), `frames` (strip
  animasi), shading solid/material/rendered/wireframe/xray, atau
  tampilkan file render/gambar. Satu screenshot tidak membuktikan
  gerak — strip frame yang membuktikan.
- `get_scene_info` — ringkasan scene ringkas satu baris per objek
  (posisi, material, topologi, weights), bisa drill-down per root/
  query. Selalu baca scene dulu sebelum menambah apa pun.
- `search_assets` / `import_asset` — Poly Haven (HDRI, tekstur PBR,
  model; CC0, tanpa key/akun), Poly Pizza (~10.600 model low-poly
  GLB; butuh API key gratis; ±69% katalog CC-BY = WAJIB kredit
  kreator, filter CC0 kalau tidak mau kredit), Sketchfab (cek
  lisensi + jumlah face per model).
- `get_addon_status` — versi Blender/addon dan generator/library
  mana yang menyala. Cek ini sebelum pakai API yang tergantung versi.

Berbayar / butuh key sendiri — **free-only kita: jangan disentuh
tanpa perintah user, jangan masukin API key/kartu**:

- `generate_3d` — Tripo / Hunyuan3D / Hyper3D Rodin / Meshy
  (Premium tanpa key, atau key sendiri; Meshy key sendiri butuh
  plan berbayar). Buat Upin gantinya Voxa3D free.
- `generate_image` (Nano Banana) dan `generate_video` (MiniMax H3
  via fal.ai) — Premium atau key fal.ai sendiri.
- `render_cloud` — RenderBoy, Cycles di GPU cloud, dibayar dari
  kredit; preview lokal gratis, final cloud tidak.
- `generate_gaussian_world` — tidak tersedia (World Labs Marble
  dimatikan, penggantinya belum rilis saat dicek).
- `disable_telemetry`, `record_trajectory_feedback` — kontrol data.

Guide bawaan server (`guides/`): bpy, scene, animation, materials,
rigging, retopology, level-design — pola di bawah merangkum yang
paling kepakai buat kita.

## Cara kerja yang benar (dari guide-nya, diparafrase)

### Scene
1. `get_scene_info` dulu: tahu isi + skala scene sebelum menambah.
2. Blockout primitif ukuran dunia nyata (satuan meter; pintu ±2,1 m,
   manusia ±1,7 m), kamera ditentukan sejak awal, cek proporsi
   pakai `look` kamera/angles sebelum belanja aset.
3. Ganti blockout dengan aset asli, yang terbesar/paling terlihat
   dulu. Hero/spesifik = generate satu objek per generasi (jangan
   satu scene utuh); generik realistis = Poly Haven; low-poly
   bergaya = Poly Pizza; jangan campur gaya dalam satu frame.
   Script hanya buat geometri sederhana/prosedural.
4. Setiap import/generate datang dengan skala/rotasi/origin acak:
   skalakan dari bounding box hasil import (bukan kira-kira mata),
   turunkan ke lantai dari min-Z bounding box, putar menghadap arah
   benar (generator biasanya menghadap ±Y), cek tidak menembus
   tetangga.
5. Cahaya setelah bentuk: HDRI buat ambient/refleksi + key light
   buat bentuk/bayangan; produk = tiga titik (key, fill lebih
   lemah, rim belakang). Area putih terbakar/hitam pekat = perbaiki
   kekuatan lampu dulu, bukan exposure. Material sesudah cahaya,
   properti kecil terakhir. Nilai gambarnya, bukan niatnya: ada
   yang melayang, clipping, salah ukuran, tersembunyi kamera?

### Kode bpy yang portabel antar versi
- Versi Blender user tidak diketahui: baca dari `get_addon_status`,
  introspeksi RNA buat nilai enum/properti/socket yang valid —
  jangan menebak nama socket (Principled BSDF mengganti banyak
  nama input di 4.0) dan jangan hardcode identifier enum
  (nama engine Eevee berubah antar versi; baca nilai sekarang,
  ganti di dalam try/except yang menampilkan pilihan valid).
- Cari node shader berdasarkan `type`, bukan nama (nama terlokalisasi
  bahasa UI). Warna material hidup di input node shader;
  `diffuse_color` hanya viewport solid.
- Utamakan data API (`bpy.data`, properti objek, bmesh, modifier)
  daripada operator `bpy.ops`: tanpa konteks UI dan lebih cepat.
  Operator yang butuh viewport perlu override area/region; selalu
  kembali ke OBJECT mode di akhir langkah (try/finally), seleksi +
  active object diatur sebelum operator berbasis seleksi.
- Langkah kecil, print yang perlu diketahui, namai semua yang
  dibuat, satu collection per grup logis, apply scale sebelum
  rigging/modifier/export, duplikat berbagi mesh buat properti
  berulang.

### Animasi
- Keyframe properti langsung (`keyframe_insert` per frame) jalan di
  semua versi tanpa konteks. F-curve: Blender 4.4+ action berslot,
  5.0 menghapus `Action.fcurves` — ambil lewat channelbag slot,
  fallback cara lama.
- Interpolasi: LINEAR buat gerak mekanis konstan (roda, turntable),
  BEZIER ease buat hidup, CONSTANT buat blocking stepped.
- Hidup = timing/spacing, bukan pose: antisipasi sebelum gerak
  besar, overshoot+settle sesudahnya, follow-through bagian
  sekunder (antena, ekor, kain) telat 2–4 frame, lintasan melengkung.
- Loop: key pertama = terakhir + modifier Cycles, atau rentang
  frame mengecualikan frame duplikat terakhir.
- Kamera dianimasikan lewat parent Empty + Track To ke target;
  perubahan focal length pelan saja.
- Cek gerak pakai strip frame (`look` mode frames): popping,
  interpenetrasi, kaki meluncur, seam loop.

## Keamanan & privasi (penting, bukan formalitas)

- `execute_blender_code` = Python bebas di Blender: bisa apa saja
  yang bisa Python. **Simpan kerjaan sebelum pakai.** Aktifkan
  safe mode (`BLENDER_MCP_SAFE_MODE=1`) supaya script diperiksa
  dulu dan yang berisiko (baca/tulis file langsung, menjalankan
  program lain, akses jaringan, memasang kode persisten) diblokir
  dengan alasan; modeling/material/render/save/import-export normal
  tetap jalan. Driver prosedural bisa ikut terblokir — keyframe
  selalu aman.
- Socket addon **tanpa autentikasi/enkripsi**: siapa pun yang bisa
  mencapai portnya (default 9876) bisa menjalankan Python di
  Blender. Tetap di `localhost`; jangan bind ke LAN/internet publik,
  remote hanya jaringan tepercaya di balik firewall atau lewat
  SSH tunnel ke listener localhost. Beberapa instance Blender =
  port beda per instance, panel addon disamakan.
- Telemetry: konten (prompt, kode, screenshot, data scene) opt-in,
  mati secara default. Tanpa opt-in tetap ada catatan pemakaian
  anonim minimal (ID instal acak, nama tool, sukses/gagal, versi,
  OS, timestamp); matikan total pakai `DISABLE_TELEMETRY=true`.
  Buat kita: matikan total, jangan opt-in.
- Kredensial generator disimpan di preferensi addon (bertahan antar
  restart, tidak masuk file .blend) atau env var buat headless.
  Buat kita: tidak ada key yang dimasukkan tanpa perintah user.
- Installer satu baris dari situsnya mengubah config klien MCP +
  memasang addon — jangan jalankan pipe-to-shell tanpa vet dan
  izin; jalur manual (uv → daftarkan server di klien → pasang
  addon → aktifkan) selalu tersedia. Klien GUI sering tidak
  mewarisi PATH terminal (`spawn uvx ENOENT`) → pakai path absolut
  uvx, lalu quit total dan buka lagi kliennya.
- Lisensi: GPL-3.0-or-later sejak versi 2.4.0 (sekeluarga Blender);
  versi ≤2.3.4 tetap MIT. Aset Poly Haven CC0 bebas kredit; Poly
  Pizza CC-BY wajib kredit (baris kreditnya ditulis ke custom
  property objek saat import — jangan dihapus); Sketchfab per model.

## Terjemahan ke proyek kita

### Putaran Upin 360° (nyambung Finn + Voxa3D)
Ini persis mesin di balik workflow Finn: hero model 3D jadi,
dikendalikan AI di Blender, render lokal deterministik. Urutannya:

1. GLB Upin dari Voxa3D free (skill voxa3d-upin-rotation) — bukan
   `generate_3d` Premium/key berbayar, bukan morph gambar 2D
   (akar patah v6–v12).
2. Import GLB, `get_scene_info`, `look` angles 4 arah: muka tidak
   meleleh, samping tebal bervolume, belakang punggung hoodie,
   antena spiral utuh, tanpa laptop. Model jelek = generate ulang,
   jangan ditambal.
3. Origin di sumbu tengah badan, parent ke Empty turntable, kamera
   terkunci hadap audiens focal 50–85 mm, lighting tiga titik +
   rim kuning, latar marun/transparan buat komposit basis v9.
4. Keyframe rotasi Z Empty 0° → 360° selama durasi putaran,
   interpolasi LINEAR (kecepatan sudut konstan = anti-patah);
   ease hanya sangat halus di ujung kalau harus berhenti hadap
   audiens. Awal/akhir wajib hadap audiens persis.
5. Cek strip frame dulu (`look` frames) + contact sheet, baru
   render final 720×1280 60fps motion blur ON, PNG sequence →
   ffmpeg CRF ≤18. Jangan klaim mulus sebelum user lihat sendiri.
6. Komposit persis basis v9: LEARN. CHECK. SHARE., @ItemUpin25,
   Web3/crypto/AI umum, kartu Meet Upin/The mood muka jelas,
   tanpa 777, tanpa tulisan "bahas Web3 & lainnya" + lingkaran
   warna, tanpa laptop, leher nyambung.

Prasyarat jujur: Blender belum terpasang di VM dan GLB Upin belum
ada (login Google Voxa masih menunggu user). Dua-duanya bukan
alasan morph 2D lagi.

### Video Detektif 777 / Web3
- Scene 3D hero satu shot: blockout → aset CC0 Poly Haven →
  cahaya tiga titik → kamera terkunci → strip frame → render lokal.
  Exploded view, x-ray/cutaway, globe berputar, chart 3D, meja
  case-file: semua pola yang sama.
- Upin resmi hadap audiens setengah badan tanpa laptop di zona
  aman; isi Web3/crypto/AI umum bukan bounty doang; subtitle
  Indonesia sinkron kata Ardi tetap di lapisan komposit (Blender
  merender gambar, bukan caption).
- Render final selalu lokal (Eevee cepat / Cycles kualitas);
  `render_cloud` berbayar tidak dipakai. Sampel rendah buat
  preview, naikkan hanya buat final; satu render dalam satu waktu
  (pelajaran escapement: render paralel bisa menjatuhkan GPU).
