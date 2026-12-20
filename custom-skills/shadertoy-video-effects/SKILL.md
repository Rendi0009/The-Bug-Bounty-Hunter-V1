---
name: shadertoy-video-effects
description: Semua pola efek Shadertoy (shadertoy.com) diterjemahkan jadi efek video vertikal 9:16 — fragment shader GLSL, raymarching SDF 3D, fractal Mandelbrot/Julia/Mandelbulb, noise FBM domain-warp, volumetric clouds/fog/fire, fluid/smoke multipass, particles starfield/galaxy, ocean/terrain/sky/planet prosedural, plasma/aurora, voronoi, tunnel/kaleidoscope, post-process bloom/glitch/CRT/chromatic/vignette, audio-reactive. Gunakan saat bikin video Shorts/X Detektif 777, explainer Web3 dengan Upin, background sinematik prosedural, transisi shader, atau saat user minta efek Shadertoy/GLSL biar video makin bagus.
---

# Shadertoy Effects — untuk Video & Web

Sumber: https://www.shadertoy.com — galeri puluhan ribu fragment shader
GLSL komunitas (WebGL2 / GLSL ES 3.00), dibuat Inigo Quilez (iq) dkk.
Dicek 15 Des 2026. Modelnya: satu fungsi `mainImage(out vec4, in vec2)`
dipanggil GPU per piksel per frame, dengan uniform `iResolution`,
`iTime`, `iMouse`, `iChannel0..3` (tekstur/buffer), plus pass tambahan
Buffer A–D + Common untuk multipass/feedback. Sortir galeri: Popular /
Newest / Love / Hot; filter: Multipass, GPU Sound, VR, Microphone,
Soundcloud, Webcam, Slideshow. Ada API resmi (hanya shader Public+API,
butuh API key akun) dan playlist "Shaders of the Week".

## Lisensi — WAJIB dibaca sebelum memakai kode orang

- Default Shadertoy: **CC BY-NC-SA 3.0** (atribusi, **non-komersial**,
  share-alike) kecuali penulis menulis lisensi lain (MIT/CC0/WTFPL)
  di header kodenya. Cek header tiap shader, jangan asumsi.
- Artinya: kode shader orang TIDAK boleh ditempel ke video yang
  dimonetisasi / dipakai komersial, dan turunan harus lisensi sama.
- Skill ini karena itu hanya menyimpan **katalog + pola tekniknya**
  (parafrase orisinal). Untuk video Detektif 777/Web3: tulis shader
  sendiri dari teknik umum di bawah (noise, SDF, raymarching adalah
  teknik publik), atau pakai shader yang header-nya eksplisit MIT/CC0
  dengan atribusi disimpan. Jangan salin kode CC BY-NC-SA ke render.
- Contoh terkenal di bawah disebut nama+penulisnya sebagai referensi
  belajar, bukan untuk disalin.

## Contoh ikonik (referensi pola, bukan untuk disalin)

- **Seascape** (TDM, `Ms2SD1`) — laut raymarch prosedural, horizon +
  gelombang; pola: heightfield gelombang + normal detail + fresnel.
- **Clouds / Cloudy Terrain / Volcanic** (iq, `XslGRr` / `MdlGW7` /
  `XsX3RB`) — awan volumetrik, terrain FBM, lava; pola: volume raymarch
  + density noise + pencahayaan matahari.
- **Protean Clouds** (nimitz, `3l23Rh`) — awan nebula murah dari grid
  noise terdeformasi; pola background hidup hemat GPU.
- **Star Nest** (Kali/Pablo Román Andrioli, `XlfGRj`) — terbang menembus
  nebula bintang fraktal; pola: iterasi fold+scale, akumulasi glow.
- **Planet Shadertoy** (reinder, `4tjGRh`), **Main Sequence Star**
  (flight404, `4dXGR4`) — planet/bintang prosedural + atmosfer rim.
- **Happy Jumping / Snail / Elephant / Dolphin / Greek Temple / Piano**
  (iq) — karakter & objek SDF raymarch penuh; pola: SDF primitif +
  smooth-min blend + animasi prosedural (squash, langkah, ayun).
- **Fractal Pyramid / Fractal Land / Phantom Star** — fraktal 3D
  (Kali/Mandelbox-style fold) jadi lanskap/struktur mustahil.
- Penulis kunci buat belajar pola: iq (SDF/raymarch), nimitz/stormoid
  (plasma, aurora, ether, volumetric), Kali (fraktal), BigWings
  (tutorial & alam), Xor (eksperimen ringkas), Shane (tekstur prosedural,
  voronoi, terrain), Dave_Hoskins (hash/noise), FabriceNeyret (trik ringkas).

## Peta teknik lengkap (inventaris)

### 1. Fondasi per-piksel
- **UV & koordinat:** normalisasi `(2*fragCoord-iResolution)/iResolution.y`,
  aspect-correct; polar UV (sudut+radius) buat spiral/tunnel/radial;
  domain repetition `mod(p,c)-c/2` buat pola tak berujung.
- **Hash & noise:** value noise, gradient/Perlin, simplex, Worley/voronoi
  (F1/F2, retakan sel), curl noise buat aliran; **FBM** (oktaf noise
  bertumpuk) buat awan/terrain/asap; **domain warping** `fbm(p+fbm(p))`
  buat marmer/nebula/cairan organik.
- **Palet kosinus:** `a+b*cos(6.28*(c*t+d))` — gradien pelangi/aurora/
  neon halus dari satu parameter; andalan warna shader abstrak.
- **SDF 2D:** lingkaran/kotak/segitiga/hati/bintang/segmen; operasi
  union/subtract/intersect, smooth-min (metaball meleleh), outline,
  glow `exp(-k*|d|)`, anti-alias `smoothstep` selebar piksel.
- **Post dasar:** vignette, gamma/tonemap (ACES/Reinhard), dithering
  anti-banding, film grain, chromatic aberration, bloom semu (glow SDF).

### 2. Raymarching 3D (SDF sphere tracing)
- Kamera prosedural: posisi + lookAt + FOV; gerak dolly/orbit/fly-through
  dari `iTime` dengan easing; depth of field & motion blur semu.
- Primitif 3D: sphere/box/rounded-box/torus/capsule/cylinder/cone/plane;
  CSG boolean + smooth blend; deformasi twist/bend/taper; pengulangan
  domain (kota/kristal/hutan tak berujung), mirror fold.
- Material & cahaya: normal dari gradien SDF, diffuse+specular (Blinn/
  GGX ringkas), fresnel rim, refleksi env prosedural, refraksi kaca,
  subsurface semu (lilin/kulit/jelly), bayangan lunak (shadow march),
  ambient occlusion SDF, fog jarak + fog ketinggian.
- Karakter prosedural: badan kapsul/sphere blend, mata, squash-stretch,
  langkah/ayun dari fungsi sinus berfase — pola Happy Jumping.
- Objek hero: logo/koin/kunci/perisai 3D berputar dari SDF, bevel halus,
  material emas/krom/neon — cocok ikon Web3 tanpa model 3D eksternal.

### 3. Fraktal
- 2D: Mandelbrot/Julia (zoom tak berujung, pewarnaan orbit-trap/
  smooth iteration), Burning Ship, Newton fractal, Sierpinski, Apollonian
  gasket, kaleidoscope fold (IFS).
- 3D: Mandelbulb, Mandelbox, Kali fractal, Menger sponge — raymarch
  distance estimator; terbang menembus struktur (Star Nest).
- Pola video: zoom fraktal 2–4 dtk sebagai transisi/hook "masuk ke
  dalam sistem"; orbit-trap glow buat aksen neon.

### 4. Alam prosedural
- **Langit:** gradien + matahari (disk+glow), bintang hash, aurora
  (tirai noise bergelombang + warna hijau-ungu), bulan, awan 2D FBM.
- **Awan volumetrik:** density FBM di volume, march 32–128 langkah,
  hamburan cahaya (Beer-Lambert), silver lining; versi murah Protean.
- **Laut:** gelombang Gerstner/sinus bertumpuk, normal detail, fresnel,
  buih di puncak, pantulan langit; versi 2D: caustics (pola cahaya
  dasar kolam dari voronoi/noise terdistorsi).
- **Terrain:** heightfield FBM raymarch, erosi semu, salju di ketinggian,
  sungai/lembah, pulau; kamera terbang rendah (Cloudy Terrain).
- **Api/lava/ledakan:** FBM naik + palet hitam-merah-kuning, api unggun,
  gunung lava (Volcanic), plasma globe (petir bercabang ke dinding),
  spark/ember beterbangan.
- **Hujan/salju/petir:** streak partikel hash jatuh, snowflake SDF,
  kilat prosedural bercabang + flash cahaya scene.
- **Planet/antariksa:** bola + atmosfer rim + cincin, nebula FBM,
  starfield parallax berlapis, galaksi spiral, lubang hitam (lensa
  gravitasi: UV dibengkokkan mengelilingi disk akresi).

### 5. Simulasi & multipass (Buffer A–D feedback)
- **Fluid:** solver Navier-Stokes di buffer (advection+pressure) —
  tinta/asap berwarna mengalir mengikuti gaya; versi murah: curl-noise
  advection satu buffer.
- **Reaction-diffusion / cellular:** Gray-Scott (karang, tutul, labirin
  organik tumbuh), Game of Life, pasir/jatuh, slime mold.
- **Partikel GPU:** posisi disimpan di tekstur buffer; api, percikan,
  kawanan, galaksi, konfeti; versi stateless: partikel dari hash+time
  (jatuh/terbang tanpa buffer).
- **Trail/feedback:** frame sebelumnya diburamkan+digeser — jejak cahaya,
  echo gerak, tunnel feedback, kaleidoscope feedback.
- **Blur/bloom multipass:** downsample berjenjang buat glow sinematik
  asli; depth of field, god rays (radial blur dari matahari).

### 6. Pola abstrak & demoscene
- Plasma klasik (sinus bertumpuk), tunnel (polar UV + tekstur noise
  mengalir), rotozoomer, truchet tiles, voronoi stained-glass,
  hex/grid glow, circuit/board lines, matrix rain (kolom glyph jatuh),
  waveform/oscilloscope, lissajous, spirograph, moiré, op-art stripes.
- **Audio-reactive:** `iChannel` FFT/waveform — bar spektrum, lingkaran
  berdenyut bass, terrain gelombang suara; di video: sampul dari
  amplitudo narasi/musik lokal, bukan Soundcloud.
- **GPU Sound:** shader menghasilkan audio (sintesis) — tidak dipakai
  untuk video, cukup tahu ada.
- **Teks di shader:** SDF font/glyph prosedural, segment display,
  typewriter terminal, glitch text — aksen saja, teks utama tetap
  dirender HTML agar tajam & terbaca.

### 7. Distorsi & transisi (post-process)
- Glitch: RGB split, slice displacement, block noise, datamosh semu.
- CRT/retro: scanline, barrel distortion, aperture grille, flicker.
- Kaca/air: refraction ripple (klik/ tetes), heat haze, underwater wobble.
- Lens: fisheye, barrel/pincushion, tilt-shift blur, anamorphic streak.
- Transisi antar-scene: dissolve noise, burn/edge glow, pixel-sort,
  warp zoom (tunnel), iris SDF, liquid wipe (domain warp), kaleido spin.
- **Slideshow/webcam/microphone:** input kamera/mic sebagai channel —
  di video lokal diganti frame Upin/foto sebagai tekstur `iChannel`.

## Terjemahan ke video 9:16 (720×1280)

Prinsip: shader = **background hidup / aksen / transisi**, bukan
pengganti isi. Panel bukti, judul, subtitle, Upin half-body tetap di
atasnya (HTML/CSS/GSAP). Kontras dijaga: shader diredupkan 35–60% di
zona teks (overlay gradien), kecepatan lambat (siklus 8–20 dtk) agar
tidak mencuri perhatian dari narasi Ardi.

- **Hook 0–2 dtk:** zoom fraktal / tunnel warp / plasma globe menyambar
  / lubang hitam — 1 efek hero penuh layar, judul masuk di atasnya.
- **Bab/chapter:** aurora/nebula FBM pelan, grid glow perspektif
  (retro synthwave), voronoi redup — background gelap-neon Kasus.
- **Web3 cream-pastel:** shader terang lembut — caustics pastel, blob
  domain-warp krem-pink-biru, grain halus; jangan gelap di mode ini.
- **Bukti/data:** panel kaca di atas shader redup; lens/ripple kecil
  saat zoom bukti; angka reward pakai count-up HTML, shader hanya glow.
- **Klaim vs fakta:** dua shader kontras (api vs es, glitch vs bersih)
  di kiri-kanan, garis pemisah SDF menyala; compare slider HTML.
- **Alur wallet→kontrak:** partikel mengalir di jalur melengkung
  (stateless hash), beam glow, node berdenyut — ganti animated-beam.
- **Peringatan/scam:** glitch RGB + CRT flicker 0,3 dtk, api/lava redup
  di tepi, vignette merah berdenyut pelan.
- **Checklist:** tiap item selesai = percikan partikel kecil + ring
  SDF mengembang (ripple) di centangnya.
- **CTA/outro:** starfield terbang pelan / aurora naik, logo SDF 3D
  berputar (koin/perisai emas), confetti partikel stateless.
- **Transisi antar-bab (0,4–0,7 dtk):** liquid wipe / burn edge /
  kaleido spin / warp zoom — satu gaya per video, konsisten.
- **Upin:** jangan shader-kan wajahnya; cukup rim-light/glow lembut
  mengikuti palet scene + bayangan lantai elips. Stiker tetap tajam.

## Resep scene siap pakai

1. **Hook fraktal:** Julia zoom 1,6 dtk → warp zoom keluar jadi judul;
   palet kosinus neon; subtitle muncul setelah zoom berhenti.
2. **Bab nebula:** Protean-style FBM domain-warp, drift 0,02/s, redup
   50%, panel bukti kaca di tengah, Upin kanan-bawah.
3. **Laut Web3:** seascape prosedural versi sendiri (gelombang sinus+
   fresnel) horizon di 62% tinggi, panel melayang di atas air.
4. **Koin SDF:** torus+silinder blend jadi koin emas berputar 12°/dtk,
   sparkle hash, di samping angka reward count-up.
5. **Glitch peringatan:** scene normal → 3 frame RGB split+slice →
   panel peringatan masuk; jangan glitch terus-menerus.
6. **Tunnel transisi:** polar UV noise mengalir 0,5 dtk menelan layar,
   keluar di scene berikutnya dengan arah sama.
7. **Aurora outro:** tirai aurora + bintang, CTA pill shimmer, Upin
   melambai; fade ke hitam 0,4 dtk.

Aturan anti-ramai (sama dengan skill efek lain): **1 efek hero shader +
1 efek teks + 1 aksen per scene**. Shader penuh layar hanya di hook,
transisi, outro; di scene isi shader selalu diredupkan.

## Implementasi lokal (render video)

- Tulis fragment shader sendiri (GLSL ES 3.00) di halaman HTML lokal:
  canvas fullscreen 720×1280, uniform `iTime` digerakkan **deterministik
  per frame** (`frame/fps`), bukan jam dinding — hasil render stabil.
- Capture: headless Chrome (`CHROME=~/workspace/tools/chrome-headless/
  chrome-wrap.sh`) screenshot per frame / CDP, atau WebGL canvas →
  `captureStream` + MediaRecorder untuk pratinjau; final tetap frame
  sequence → ffmpeg (libx264, yuv420p, faststart) digabung narasi Ardi.
- Multipass: render target ping-pong (framebuffer A/B) meniru Buffer
  A–D Shadertoy; fluid/reaction-diffusion butuh langkah simulasi per
  frame — kunci dt tetap agar tidak meledak.
- Performa: raymarch/volume paling berat — batasi langkah (volume
  48–64, SDF 64–96), render shader di 540×960 lalu upscale halus bila
  lambat; noise FBM 4–5 oktaf cukup di 9:16. Verifikasi 3 frame
  (awal/tengah/akhir scene) sebelum render penuh.
- Warna: kerja di linear, tonemap ACES + gamma di akhir; cek banding
  gradien gelap → tambah dither/grain 1–2%.
- Parameter gerak: drift background 0,01–0,03 unit/dtk; zoom fraktal
  eksponensial (skala ×0,85/dtk); partikel jatuh 120–260 px/dtk;
  denyut glow sinkron ketukan musik/narasi bila ada.
- Layout aman 720×1280: judul y 90–300, panel y 330–820, Upin
  kanan-bawah (±430–700, 760–1130), subtitle y 1130–1240 di atas
  scrim gradien; shader jangan menaruh detail ramai di zona subtitle.

## Kaitan skill lain

Pasangan: `21st-dev-video-effects`, `aceternity-ui-video-effects`,
`magicui-video-effects` (komponen UI), `scrolltide-free-templates`
(hero sinematik), `60fps-ui-motion` (parameter spring),
`awwwards-design-patterns`, `recent-design-inspiration`.
Shadertoy mengisi lapisan yang tidak ada di sana: background prosedural
hidup, objek SDF 3D, fraktal, simulasi, dan transisi post-process.
Kalau butuh shader persis dari galeri: buka halamannya, cek header
lisensi dulu — MIT/CC0 boleh dipakai dengan atribusi; CC BY-NC-SA
hanya dipelajari polanya lalu ditulis ulang sendiri.
