---
name: threejs-video-effects
description: Semua efek Three.js (threejs.org, library 3D WebGL/WebGPU MIT) diterjemahkan jadi efek video vertikal 9:16 — partikel/GPGPU, shader lava/ocean/sky, postprocessing bloom/glitch/godrays/DOF/halftone/outline/pixel/afterimage, material glass/metal/toon/wireframe/fresnel, teks 3D, globe, terrain, water, lensflare, instancing, morph/cloth/skinning, kamera sinematik. Gunakan saat bikin video Shorts/X Detektif 777 atau explainer Web3 dengan Upin yang butuh 3D beneran, background hidup premium, atau user minta efek seperti threejs.org biar video makin bagus.
---

# Three.js Effects — untuk Video & Web

Sumber: https://threejs.org (dicek 15 Des 2026, r187) + galeri contoh
resmi https://threejs.org/examples/. Three.js = library JavaScript 3D
open-source lisensi MIT — BOLEH dipakai langsung, beda dengan template
berbayar. Skill ini katalog pola efeknya + cara memakainya di video lokal.
Lokal sudah ada three 0.180.0 di
`~/workspace/custom-skills/astra-edits/node_modules/three`
(build + examples/jsm addons lengkap: postprocessing, effects, objects,
shaders, lines, geometries). Pakai itu, jangan download ulang.
Import map lokal: `"three": ".../three/build/three.module.js"`,
`"three/addons/": ".../three/examples/jsm/"`.
Catatan: karya/showcase di homepage threejs.org adalah milik pembuatnya —
ambil TEKNIKNYA, jangan salin aset/screenshot orang.

## Prinsip render video (WAJIB, beda dari web interaktif)

- **Deterministik per frame:** jangan rekam realtime/requestAnimationFrame
  apa adanya (frame drop = video patah). Buat fungsi `renderAt(t)` yang
  mengatur SEMUA state dari waktu t (posisi kamera, uniform shader,
  partikel), lalu loop t = frame/30, screenshot canvas tiap frame via
  headless Chrome (`~/workspace/tools/chrome-headless/chrome-wrap.sh`),
  gabung ffmpeg 30fps. Hasil mulus walau render lambat.
- **Seed acak tetap:** partikel/noise pakai PRNG ber-seed, bukan
  Math.random() bebas, biar antar-frame konsisten dan bisa di-render ulang.
- **Resolusi:** canvas 720×1280, pixelRatio 1 (supersample 1,5x hanya
  untuk scene teks 3D/garis tipis, lalu downscale — anti-alias gratis).
- **Satu scene 3D hero per video** cukup; sisanya panel 2D. 3D di semua
  scene = berat, ramai, teks kalah. Aturan 21st tetap: 1 efek hero +
  1 efek teks + 1 aksen per scene.
- **Komposit:** render layer 3D sebagai background penuh ATAU panel
  tengah; Upin half-body + subtitle tetap layer 2D di atasnya (ffmpeg
  overlay / HTML di atas canvas). Jangan taruh teks penting di dalam 3D
  kalau harus terbaca — teks 3D hanya untuk judul/angka raksasa.
- **Palet terkunci:** cream+pastel (Web3) atau gelap+neon (Kasus).
  Material/lighting 3D mengikuti palet itu, bukan default abu-abu demo.

## Inventaris efek (kategori contoh resmi → pakai di video)

### 1. Partikel & points (background hidup paling aman)
- **Points waves / random / sprites:** ribuan titik bergelombang sinus,
  bintang melayang, salju/hujan. Video: background hook/bab, drift pelan.
- **BufferGeometry custom attributes particles:** tiap partikel punya
  ukuran/warna/kecepatan sendiri. Video: debu cahaya, confetti 3D.
- **GPGPU birds / particle system / protoplanet:** puluhan ribu partikel
  dihitung GPU, flocking/morph antar bentuk. Video: partikel membentuk
  logo/angka/ikon lalu meledak — momen reveal 2–3 dtk, scene spesial.
- **Instancing / InstancedMesh:** ribuan kubus/koin/bintang satu draw
  call, tiap instance berputar sendiri. Video: hujan koin (hati-hati
  kuno — pakai bentuk abstrak/kartu), grid kubus menyala bergantian.
- **Billboards:** sprite selalu menghadap kamera. Video: glow titik,
  ikon melayang yang tetap terbaca saat kamera bergerak.

### 2. Shader & material permukaan
- **Shader lava / ocean / sky:** permukaan noise bergerak, gelombang
  Gerstner, langit gradien + matahari. Video: background bab premium,
  transisi "masuk dunia lain", laut/langit untuk scene perjalanan.
- **Fresnel:** tepi objek menyala, tengah transparan (gelembung, hologram,
  perisai). Video: bola energi/kubah pelindung di sekitar ikon kunci.
- **MeshPhysicalMaterial:** kaca (transmission), clearcoat, iridescence
  (kilau pelangi minyak), sheen. Video: kartu kaca 3D, logo kristal,
  tombol glossy — rasa premium instan.
- **MeshStandard + RoomEnvironment/PMREM:** metal emas/chrome realistis
  dari environment map. Video: koin/logo metal berputar untuk reward.
- **Toon + OutlineEffect:** shading kartun bertingkat + garis tepi hitam.
  Video: gaya kartun hewan/anak, objek 3D menyatu dengan ilustrasi 2D.
- **Wireframe / normal material:** kerangka garis / warna pelangi normal.
  Video: tema teknis/hacker, blueprint objek yang "dibangun" bertahap.
- **Matcap:** kilau studio dari satu tekstur bola. Video: objek clay/
  plastisin lucu tanpa lighting rumit.
- **Displacement / normal map / parallax:** permukaan bertekstur timbul.
  Video: panel batu/logam, peta timbul.
- **Decal:** stiker ditempel mengikuti permukaan melengkung. Video: logo
  di bola/kartu 3D.
- **Video texture:** video diputar sebagai tekstur di bidang 3D miring.
  Video: layar HP/monitor 3D menampilkan screenshot bukti, kamera orbit.
- **Canvas texture:** gambar 2D digambar ke tekstur. Video: kartu bukti/
  screenshot jadi panel 3D tilt beneran (upgrade Kasus 004).

### 3. Geometri & bentuk
- **TextGeometry:** teks ekstrusi 3D beneran, bevel, metal/kaca.
  Video: judul KASUS 00X / angka reward raksasa berputar masuk.
- **Extrude shapes / splines:** logo/ikon 2D jadi 3D. Video: ikon kunci/
  perisai/centang 3D.
- **Lathe / tube / torus knot / parametric:** bentuk organik matematis.
  Video: objek abstrak hero background, cincin energi.
- **Terrain + fog:** dataran bergelombang berkabut. Video: flyover
  pembuka, dunia mini.
- **Convex / marching cubes (metaballs):** gumpalan cair menyatu-meleleh.
  Video: blob morphing antar kata/ikon, transisi cair.
- **RoundedBox:** kartu/kotak sudut membulat. Video: panel UI 3D rapi.
- **Line2 (fat lines) / dashed / splines:** garis tebal bercahaya,
  jalur putus-putus bergerak. Video: rute peta, garis penghubung node
  blockchain, grafik garis 3D.
- **Clipping planes:** objek terpotong bidang, isi dalamnya terlihat.
  Video: "bedah" dompet/blok, reveal lapisan.
- **CSG/subdivision/simplifier (addons):** gabung-potong bentuk, haluskan.
  Video: logo custom, low-poly jadi mulus.

### 4. Cahaya, bayangan, lingkungan
- **Spotlight + shadow:** kerucut cahaya + bayangan lembut. Video: hook
  dramatis, objek bukti di sorotan (versi 3D spotlight Aceternity).
- **Point lights berwarna:** lampu neon merah/biru berdenyut. Video:
  suasana kasus gelap, alarm.
- **Lensflare:** flare matahari/ lensa. Video: aksen sinematik sekali,
  jangan berlebihan (kuno kalau kebanyakan).
- **Sky (atmosfer) + fog:** langit fisik + kabut kedalaman. Video:
  background luar ruang, kedalaman antar layer.
- **Reflector (cermin) / Refractor:** lantai cermin, kaca bias.
  Video: objek melayang di atas lantai reflektif = premium.
- **Water / Water2:** air reflektif bergelombang. Video: permukaan danau/
  kolam di bawah logo.
- **Contact shadows / shadowmesh:** bayangan kontak lembut di lantai.
  Video: objek 3D terasa "nempel" nyata, bukan melayang AI.

### 5. Postprocessing (EffectComposer — bumbu akhir)
- **UnrealBloom:** glow neon menyebar dari bagian terang. Video: garis/
  teks neon Kasus, angka reward bersinar. Threshold tinggi biar tidak
  semua blur.
- **Glitch:** RGB split + lompatan digital. Video: transisi error/
  peringatan, maks 6–10 frame.
- **GodRays:** berkas cahaya volumetrik dari sumber terang. Video: reveal
  dramatis, cahaya dari balik logo/pintu.
- **Bokeh/DOF:** latar blur sesuai jarak fokus. Video: fokus ke kartu
  bukti, background 3D meleleh — sinematik.
- **Afterimage:** jejak gerak memudar. Video: objek cepat meninggalkan
  trail cahaya.
- **Halftone / DotScreen:** titik cetak komik. Video: menyambung gaya
  cream halftone Web3 v12, transisi panel komik.
- **OutlinePass:** garis tepi objek terpilih menyala. Video: menyorot
  satu objek/node yang sedang dibahas narator.
- **Pixel / RenderPixelated:** pikselasi retro. Video: sensor/blur
  identitas, gaya game lama.
- **RGBShift / Kaleido / Film (grain+scanline) / Sepia / Bleach /
  Technicolor / LUT 3D:** color grading satu klik. Video: konsistensi
  warna antar scene, gaya film detektif noir.
- **Sobel:** deteksi tepi jadi garis sketsa. Video: blueprint/sketsa
  objek sebelum jadi nyata.
- **SSAO/SAO/GTAO:** bayangan sudut ruangan. Video: kedalaman panel/
  ruangan 3D biar tidak datar.
- **SSR:** pantulan screen-space di lantai basah. Video: lantai neon
  basah ala kota malam.
- **Masking / transition (RenderTransition):** transisi antar dua scene
  dengan tekstur. Video: pindah bab tanpa potong kasar.
- **FXAA/SMAA/TAA/SSAA:** anti-alias. Video: garis/teks 3D mulus;
  SSAA/TAA paling bersih untuk render offline.

### 6. Animasi & fisika gerak
- **Keyframe / skinning / morph targets:** karakter/model beranimasi,
  wajah berubah bentuk. Video: maskot 3D (kalau user setuju lagi),
  objek morph antar bentuk.
- **Cloth:** kain berkibar tertiup angin (simulasi). Video: bendera,
  tirai reveal.
- **Physics (Rapier/Ammo di addons):** tumpukan jatuh, bola memantul.
  Video: koin/kartu berjatuhan menumpuk, domino.
- **Curve paths / spline camera:** kamera meluncur mengikuti jalur.
  Video: flythrough node blockchain, masuk ke dalam panel.
- **Cinematic camera:** DOF + fokus mengikuti subjek. Video: shot produk/
  logo seperti iklan.
- **Orbit/dolly terprogram:** kamera mengorbit pelan ±15°, dolly-in
  lambat. Video: default gerak kamera semua scene 3D — jangan diam,
  jangan muter 360° (pusing, teks tak terbaca).

### 7. Dunia & data
- **Globe titik/arc:** bola bumi titik + garis lengkung antar kota.
  Video: jaringan global, transaksi lintas negara (klasik Web3, pakai
  seperlunya biar tidak generik).
- **Panorama equirect / cube:** lingkungan 360°. Video: background
  ruangan/kota nyata di belakang panel.
- **Loader glTF/OBJ:** model 3D siap pakai. Video: HP, koin, robot,
  ruangan — hanya model berlisensi bebas (cek lisensi per model),
  jangan ambil model berbayar/brand orang.
- **Voxel painter / minecraft geometry:** dunia kotak-kotak. Video:
  gaya game/blok (blockchain harfiah — blok bertumpuk jadi rantai).
- **Octree / raycasting:** deteksi sentuh objek. Web interaktif saja;
  di video diganti animasi terprogram.

### 8. Efek layar khusus (addons/effects)
- **AsciiEffect:** scene jadi karakter ASCII. Video: tema terminal/
  hacker, reveal kode.
- **Anaglyph / Stereo / ParallaxBarrier:** 3D kacamata merah-biru.
  Video: gimmick sekali, bukan default.
- **PeppersGhost:** hologram piramida. Video: proyeksi hologram logo.

## Resep scene video 9:16 (720×1280, 30fps)

- **Hook 0–2 dtk:** teks 3D metal/kaca judul kasus jatuh/berputar masuk
  + bloom tipis + partikel debu; atau GPGPU partikel membentuk angka.
- **Bab:** objek ikon 3D (kunci/perisai/blok) melayang orbit pelan di
  panel tengah, label bab 2D di atas, stepper tetap.
- **Bukti:** screenshot jadi canvas texture di kartu RoundedBox tilt,
  kamera dolly-in ke bagian penting, OutlinePass di kartu aktif,
  DOF melembutkan background.
- **Data/reward:** koin/logo metal berputar + count-up 2D besar +
  instanced confetti sekali saat angka final.
- **Jaringan/blockchain:** node instanced + Line2 bercahaya menghubungkan,
  kamera spline meluncur antar node mengikuti narasi.
- **Peringatan/error:** glitch 8 frame + lampu merah berdenyut +
  objek retak/clipping, lalu kembali normal.
- **Reveal menang:** godrays + partikel meledak membentuk centang/logo
  + bloom naik sesaat.
- **Outro:** logo 3D berputar pelan di atas lantai reflektif, fog,
  teks follow 2D, fade ke halftone.

## Parameter gerak & render

- Kamera: orbit ±10–20° selama scene, dolly 10–20% jarak, ease
  in-out; FOV 35–45 (tele = premium, hindari FOV lebar distorsi).
- Objek hero: rotasi Y 15–30°/dtk maks, bobbing naik-turun 2–4% +
  tilt kecil; masuk dengan scale 0,8→1 + blur/DOF, 0,5 dtk.
- Bloom: strength 0,4–0,9, radius 0,6, threshold 0,85 (neon saja yang
  menyala, teks putih jangan ikut meledak).
- Partikel background: 300–2.000 titik (points) atau instanced maks
  ~5.000; GPGPU hanya scene reveal. Ukuran kecil, opacity 0,3–0,7.
- Lighting: 1 key light + 1 rim light warna palet + ambient/hemisphere
  lembut; bayangan PCFSoft; tone mapping ACESFilmic, exposure 1,0–1,15.
- Warna: outputColorSpace SRGB; tekstur warna tandai SRGBColorSpace.
- Performa offline tidak masalah (render per frame), tapi jaga scene
  < ~200k triangle biar screenshot per frame tetap cepat.

## Larangan / pelajaran user

- Jangan background 3D ramai di belakang teks kecil/subtitle.
- Jangan ikon mata uang/dompet melayang generik (ditolak di Web3 v9) —
  objek 3D harus yang sedang dibahas narator.
- Jangan gaya kuno: lensflare berlebihan, chrome pelangi, globe generik
  tanpa alasan, teks 3D miring tak terbaca.
- Upin half-body kanan-bawah tidak boleh tertutup objek 3D; subtitle
  zona aman tetap 2D di atas semua layer.
- Verifikasi frame contoh (screenshot) sebelum render penuh: teks
  terbaca, palet nyambung, tidak gelap/kusam, tidak terlihat AI murahan.

## Pasangan skill

21st-dev-video-effects (gudang efek UI), aceternity-ui-video-effects
(spotlight/beams/aurora), magicui-video-effects (marquee/shimmer/bento),
scrolltide-free-templates (kamera scroll sinematik), 60fps-ui-motion
(micro-interaction), awwwards-design-patterns (arah visual).
Three.js = mesin 3D benerannya; skill lain = bahasa desainnya.
