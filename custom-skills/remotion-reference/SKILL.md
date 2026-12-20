---
name: remotion-reference
description: Remotion useCurrentFrame interpolate spring TransitionSeries ThreeCanvas caption — video React deterministik anti-patah
---

# Remotion — video React sebagai fungsi frame
Adaptasi pola orisinal dari remotion-dev/remotion (commit 6334849, dicek 15 Des 2026). Bukan MIT: lisensi khusus Remotion — gratis untuk individu (termasuk komersial), tim/organisasi ≤3 orang, nonprofit, dan evaluasi; organisasi for-profit 4+ orang butuh Company License (Creators $25/seat/bulan atau Automators $0,01/render min $100/bulan). Cartiman sebagai individu masuk Free License. Script/installer upstream tidak dijalankan/disalin mentah di tugas pengambilan ini.

## Model mental (akar anti-patah)
- Video = fungsi murni `frame -> piksel`. Frame yang sama harus selalu menghasilkan gambar yang sama, di mesin mana pun, urutan render apa pun (worker paralel me-render chunk tidak berurutan).
- Satu-satunya jam: `useCurrentFrame()`. `useVideoConfig()` memberi fps, durasi, lebar, tinggi. Tulis timing sebagai `detik * fps`, jangan angka frame mentah berserakan.
- DILARANG untuk gerak: CSS transition/animation, Tailwind `animate-*`, setTimeout/setInterval, requestAnimationFrame, jam dinding, `Math.random()` per frame. Semua itu jalan di preview tapi flicker/desync di render final. Acak hanya seeded dan dihitung sekali saat build.
- State React tidak boleh jadi sumber animasi; turunkan semua nilai dari frame saat render komponen.

## Composition
- Daftarkan tiap video di root: `<Composition id component durationInFrames fps width height defaultProps calculateMetadata />`. Id hanya huruf/angka/tanda hubung. Lebar-tinggi genap untuk H.264/yuv420p.
- `calculateMetadata` untuk durasi/dimensi/props dinamis dari media/data sebelum render (mis. durasi mengikuti audio narasi).
- `<Still>` untuk gambar tunggal (thumbnail/poster), `<Folder>` mengelompokkan composition. Satu scene substansial = satu file + composition sendiri biar bisa di-render/QA per segmen.
- Props masuk lewat defaultProps/schema — satu template, banyak varian data (angka reward, judul kasus) tanpa edit komponen.

## Animasi inti
- `interpolate(frame, [in...], [out...], opsi)`: rentang input naik monoton; multi-stop = keyframe (fade-in, hold, fade-out dalam satu panggilan). Ekstrapolasi default = extend, jadi SELALU clamp dua sisi untuk opacity/volume/nilai terbatas: `extrapolateLeft/Right: 'clamp'`.
- `spring({frame, fps, config, delay, durationInFrames})`: gerak fisik 0→1. `damping: 200` = dorongan mulus tanpa bounce (default kita); damping 12–15 = bounce playful (komedi saja); mass 0,5 lebih snappy; `durationInFrames` memaksa spring selesai tepat waktu; `delay: i * 3` stagger. Petakan hasil spring ke rentang nyata pakai interpolate lagi.
- `Easing.bezier(...)` untuk kurva custom; masuk expo/power3-out terasa premium, bounce/elastic hanya aksen.
- Warna: `interpolateColors`. Angka count-up: interpolate angka lalu format — jangan animasikan string.

## Sequencing & transisi
- `<Sequence from durationInFrames>`: frame anak jadi lokal (mulai 0 saat sequence mulai) — tulis animasi anak dari 0. Anak unmount di luar jendela.
- `premountFor`: selalu premount sequence berisi media/komponen berat supaya aset termuat sebelum tampil; tanpa ini frame pertama scene bisa kosong/kedip.
- `<Series>` + `<Series.Sequence>`: scene berurutan tanpa hitung offset manual; offset negatif untuk overlap.
- `<TransitionSeries>` (@remotion/transitions): fade/slide/wipe/flip antar scene. MATEMATIKA DURASI: total = jumlah scene − jumlah durasi transisi (transisi meng-overlap dua scene). Salah hitung = audio/caption geser di akhir.
- Backdrop/chrome persisten taruh DI LUAR TransitionSeries supaya background tidak ikut cut (satu film, bukan slideshow).

## Media, audio, font, data async
- Aset lokal di `public/` diakses `staticFile()`. Pakai komponen Remotion, bukan tag HTML mentah: `<Img>`, `<Audio>`/`<Video>` dari @remotion/media, `<OffthreadVideo>` untuk footage yang harus frame-exact. Tag `<img>/<audio>` mentah tidak dijamin termuat saat frame diambil.
- Audio ditaruh di dalam `<Sequence>` untuk menggeser mulai; volume juga fungsi frame (ducking musik di bawah narasi = interpolate volume).
- Font: `@remotion/google-fonts` / `@remotion/fonts`, `loadFont()` di top-level memblokir render sampai siap. FontFace manual wajib delayRender/continueRender. Ukur teks (`measureText`/`fitText` @remotion/layout-utils) hanya SETELAH font termuat, properti ukur = properti render.
- Data async (fetch JSON, caption, metadata): `useDelayRender()` — ambil handle saat mount, `continueRender(handle)` setelah data siap, `cancelRender(err)` di catch. Selalu beri label; timeout default 30 detik. Tanpa ini render mengambil frame sebelum data datang.

## Caption per kata
- @remotion/captions: impor SRT atau hasil transkripsi jadi token ber-timestamp; `createTikTokStyleCaptions()` mengelompokkan token per halaman, highlight kata aktif dari frame saat ini.
- Buat kita: timing kata dari narasi Ardi dikunci dulu sebagai data, caption + panel + checklist membaca jam yang sama. Subtitle Indonesia huruf besar, zona aman 9:16, jangan tutupi wajah Upin.

## 3D di dalam Remotion
- `<ThreeCanvas>` dari @remotion/three wajib width/height eksplisit. Di dalamnya DILARANG `useFrame()` React Three Fiber (jam sendiri) — baca `useCurrentFrame()` Remotion dan turunkan `mesh.rotation.y = sudut(frame)`.
- Ini jalur putaran Upin yang benar: mesh GLB (Finn + Voxa3D) diputar deterministik per frame di dalam composition yang sama dengan teks/kartu — bukan morph gambar 2D (akar patah v6–v12) dan bukan rekam realtime.
- Canvas 2D/WebGL custom: gambar ulang penuh tiap frame dari frame di layout-effect; jangan simpan state antar frame.

## Render & QA
- CLI: `npx remotion render <composition-id> out.mp4`; still satu frame untuk cek komposisi sebelum render panjang. Programatik: bundle + selectComposition + renderMedia (@remotion/renderer) untuk batch/varian.
- Semua paket `@remotion/*` versinya harus SAMA PERSIS; campur versi = error aneh. Pin versi di proyek, install hanya di folder proyek video yang diminta, bukan global.
- Render lokal saja (free-only): Lambda/Vercel/SaaS berbayar tidak disentuh tanpa izin user.
- Bundle menyalin aset besar ke temp tiap render — cek ruang disk dulu (VM kita /tmp kecil dan pernah penuh); render per segmen menghemat ulang.
- QA sebelum klaim bagus/mulus: still frame persis di beat penting, contact sheet 1 frame/0,5 detik dilihat, cek frame hitam/beku/loncat, dengarkan 1x dengan suara lalu tonton pura-pura tuli, ukur jerk antarframe untuk gerak hero. Poster diam bukan bukti mulus.

## Terjemahan ke proyek kita
- Video Detektif 777/Web3 720×1280: satu composition per video, scene per beat narasi Ardi sebagai Series/TransitionSeries, backdrop persisten, panel modern + checklist progresif dari satu progress frame, caption sinkron kata, Upin resmi half-body hadap audiens tanpa laptop di zona aman, isi Web3/crypto/AI umum bukan bounty doang, @ItemUpin25 untuk X.
- Shot contoh dulu dikonfirmasi user, baru bangun sisanya; render per segmen biar revisi satu shot tidak render ulang semua.
- Pilih alat: Remotion menang untuk React/footage/caption/varian data; Motion Canvas untuk diagram vektor sinkron narasi; Three.js langsung untuk hero 3D murni; Manim untuk grafik/rumus presisi. Jangan paksa satu alat untuk semua.

Sumber: github.com/remotion-dev/remotion commit 6334849 + docs/license FAQ remotion.dev, dicek 15 Des 2026. Versi sebelumnya dari openai/plugins (10 Des 2026) digantikan adaptasi ini. Upstream tidak dijalankan/disalin mentah.
