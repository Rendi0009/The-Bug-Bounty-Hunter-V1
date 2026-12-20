---
name: lottie-web-vector-animation
description: Lottie lottie-web bodymovin After Effects JSON vector animation svg canvas html renderer loadAnimation goToAndStop playSegments subframe expressions eval light build deterministic seek renderAt(t) animated icon checklist loader micro-interaction 9:16 video
---

# Lottie Web — animasi vektor JSON buat web & video (adaptasi airbnb/lottie-web)

Sumber: github.com/airbnb/lottie-web, commit bede03d, dicek 15 Des 2026, lisensi **MIT**. Ini adaptasi pola parafrase orisinal; kode upstream tidak disalin mentah dan installer/package-nya tidak dijalankan di tugas pengambilan ini. Kalau nanti dipakai: pin versi di package.json, bundle lokal, jangan muat CDN saat render.

## Apa itu, kapan dipakai, kapan jangan
- Lottie = format animasi vektor sebagai JSON (asalnya ekspor After Effects lewat plugin Bodymovin), diputar player `lottie-web` jadi SVG / canvas / HTML di browser. Tajam di semua ukuran, file jauh lebih kecil dari GIF/video untuk ikon dan micro-interaction.
- Cocok buat: ikon hidup (checklist centang menggambar dirinya, loader, tombol sukses/gagal, hati/like), ilustrasi kosong (empty state), onboarding, aksen panel video, stiker vektor 2D yang loop bersih.
- **Bukan** buat: putaran 3D (Upin 360 tetap mesh GLB — Finn + Voxa3D; Lottie itu 2D, memutar gambar pipih di Lottie = penyakit kentang tipis v6 lagi), footage, partikel ribuan, teks panjang (caption tetap sistem kita), audio/video/image-sequence (tidak didukung formatnya).
- File `.lottie` (dotLottie, arsip ZIP berisi animasi + aset) **tidak bisa** dibaca lottie-web — itu player terpisah LottieFiles (`@lottiefiles/dotlottie-web`, canvas + WASM). Jangan janji `.lottie` jalan di player ini; minta/buat JSON polosnya.
- Lisensi player MIT ≠ lisensi animasinya. JSON dari LottieFiles/orang lain lisensinya milik pembuatnya — cek sebelum dipakai di video monetisasi; paling aman gambar sendiri / generate JSON sendiri (di bawah).

## Keamanan dulu: expressions = eval
- Build penuh mengevaluasi **expression After Effects yang tersimpan di dalam JSON** lewat mekanisme eval. Artinya JSON dari sumber tidak tepercaya bisa menjalankan kode di halaman, dan CSP ketat butuh `unsafe-eval`.
- Aturan kita: JSON pihak ketiga / tidak dikenal → pakai **build light** (tanpa mesin expression, expression dilewati) atau tolak. JSON buatan sendiri: bake gerakan jadi keyframe, jangan pakai expression sama sekali — deterministik dan aman.
- Effect AE tertentu juga tidak jalan di build light; animasi yang bergantung expression/effect akan tampil salah di light. Itu trade-off yang disengaja, bukan bug.

## Build & renderer — pilih dengan sadar
- `lottie-web` (full): tiga renderer (svg/canvas/html) + expression. Paling besar (~299 kB minified di 5.13).
- `lottie-web/build/player/lottie_light`: SVG saja, tanpa expression (~148 kB minified). **Default kita.**
- `lottie_light_canvas`: canvas saja, tanpa expression — buat animasi kompleks/partikel yang node DOM-nya kebanyakan.
- `lottie_svg`: SVG + expression, tanpa canvas/html.
- Renderer `svg`: paling tajam, cakupan fitur terluas, tapi satu node DOM per shape — animasi ribuan shape = DOM berat. Ukur jumlah node hasil render, bukan cuma ukuran file.
- Renderer `canvas`: satu elemen, lebih ringan buat yang kompleks, tapi ada celah fitur (beberapa mask/matte/effect beda). `html` (hybrid DOM): jarang perlu.
- Container menentukan ukuran tampil (SVG 100% container) — set dimensi container di CSS, jangan berharap JSON mengatur layout.

## API inti
```js
import lottie from 'lottie-web/build/player/lottie_light';

const anim = lottie.loadAnimation({
  container,                 // elemen DOM tujuan
  renderer: 'svg',           // 'svg' | 'canvas' | 'html'
  loop: true,                // true | false | jumlah putaran
  autoplay: false,           // render kita: SELALU false, kita yang seek
  animationData,             // objek JSON terparse — ATAU path: 'data.json', tidak dua-duanya
  name: 'checklist',         // buat target kontrol global
  rendererSettings: {
    preserveAspectRatio: 'xMidYMid meet', // sama seperti atribut SVG
    title: 'Centang selesai',             // aksesibilitas SVG
    description: 'Ikon centang menggambar dirinya',
    progressiveLoad: false,  // svg: muat elemen saat perlu; hati-hati matte/urutan
    hideOnTransparent: true, // svg: sembunyikan elemen opacity 0
    className: 'lottie-check',
  },
});
```
- Jebakan repeater: kalau JSON mengandung repeater dan `loadAnimation` dipanggil berkali-kali dengan objek yang sama, deep-clone dulu objeknya — player memutasi data.
- Kontrol instance: `play()`, `pause()`, `stop()`, `setSpeed(s)` (1 = normal), `setDirection(1|-1)`, `goToAndPlay(nilai, isFrame)`, `goToAndStop(nilai, isFrame)` (isFrame false = milidetik), `playSegments([dari, ke], force)` atau rangkaian segmen, `setSubframe(bool)`, `getDuration(inFrames)`, `destroy()`, `updateDocumentData(...)` buat ganti teks layer.
- Segmen = satu JSON berisi beberapa keadaan (idle → sukses → gagal), diputar per rentang frame. Ini pola tombol/ikon interaktif: jangan bikin tiga file.
- Global (semua instance, atau per `name`): `lottie.play/stop/goToAndStop/setSpeed/setDirection/destroy(name?)`, `lottie.setQuality('high'|'medium'|'low'|angka>1)`, `lottie.freeze()/unfreeze()`, `lottie.resize()`, `lottie.searchAnimations()` (elemen class `lottie` + `data-animation-path`), `lottie.registerAnimation(el)`, `lottie.setLocationHref(location.href)` (mask hilang di Safari karena `<base>`).
- Event: `complete`, `loopComplete`, `enterFrame`, `drawnFrame`, `segmentStart`, `config_ready`, `data_ready`, `data_failed`, `loaded_images`, `DOMLoaded`, `destroy` — pakai `addEventListener`. Buat render, tunggu `data_ready`/`DOMLoaded` sebelum frame pertama; jangan screenshot container kosong lalu klaim jadi.

## Deterministik buat render video — aturan anti-patah kita
Lottie aslinya real-time (requestAnimationFrame + jam dinding). Buat video, perlakukan persis GSAP/Theatre: **jangan pernah `play()` saat render.**
1. `autoplay: false`, `loop: false`.
2. Tiap frame output: `anim.goToAndStop(frameSumber, true)` dengan `frameSumber = t * fr` (fr = fps di JSON), lalu screenshot/capture. Frame = fungsi murni dari t, seek ke mana pun identik, dua render sama.
3. `setSubframe(true)` (default): nilai di antara keyframe diinterpolasi tiap seek, jadi JSON 30fps bisa di-render mulus 60fps dengan frame pecahan (mis. 45.5). `setSubframe(false)`: menghormati fps asli AE — gerakan melangkah per frame sumber, terlihat patah di 60fps. Buat video kita subframe **true**.
4. Sinkron narasi: segmen/frame Lottie dipetakan ke beat kata Ardi sebagai data (frame mulai = kata X), bukan timer. Satu sumber kebenaran timing sama seperti skill motion lain.
5. Verifikasi: contact sheet frame 0 / tengah / akhir + cek jerk antarframe sebelum bilang mulus; poster diam bukan bukti. Snapshot SVG satu frame bisa jadi poster/thumbnail (optimasi SVG-nya).
6. Motion blur kalau perlu: sample seek di t−dt/2 dan t+dt/2 lalu rata-rata — bukan blur CSS.

## Bikin JSON sendiri tanpa After Effects (jalur gratis kita)
Kita tidak punya AE dan tidak akan beli. JSON Lottie bisa ditulis/digenerate kode — pakai subset stabil saja:
- Kerangka: `{v, fr, ip, op, w, h, nm, ddd:0, assets:[], layers:[...]}` — fr fps, ip/op frame masuk/keluar, w/h kanvas.
- Layer shape `ty:4`, transform `ks`: `o` opacity, `r` rotasi, `p` posisi, `a` anchor, `s` skala. Properti statis `{a:0, k:nilai}`; berkeyframe `{a:1, k:[{t, s:[...], i:{x,y}, o:{x,y}}, ..., {t, s:[...]}]}` dengan kurva bezier i/o per keyframe.
- Shape di dalam layer: `gr` grup, `rc` rect, `el` ellipse, `sh` path bebas, `fl` fill, `st` stroke, `gf`/`gs` gradien fill/stroke, `tm` trim path (ini yang bikin garis/centang menggambar dirinya), `rp` repeater, `rd` round corners, `tr` transform grup.
- Warna format `[r,g,b,a]` 0–1. Anchor di tengah bentuk biar rotasi/skala pivot-nya benar (pelajaran rossark: pivot salah = gerak aneh).
- Hindari: expression, effect AE, layer 3D/kamera/lampu, mask/matte kompleks, teks glyph berat, stretch layer negatif (merusak data). Bake semua gerak prosedural jadi keyframe.
- Gambar raster bisa jadi aset (folder images / base64) tapi menggemukkan file dan kehilangan ketajaman — vektor dulu; layer AI/vektor dikonversi jadi shape.
- Generator JSON kita = script kecil yang menulis keyframe dari parameter (durasi, warna brand, ukuran) — satu ikon checklist bisa di-regenerate warna marun/kuning Upin tanpa gambar ulang.

## Performa & kualitas file
- Ini render real-time: jaga proyek seperlunya. Shape raksasa cuma buat mask bagian kecil = boros; mask (apalagi inverted) kena biaya performa besar; terlalu banyak node = frame rate jatuh.
- Ukur sebelum kirim: byte mentah, byte gzip (JSON + player di-gzip mengecil drastis), jumlah layer, jumlah node SVG hasil render, waktu parse + frame pertama, screenshot frame 0/tengah/akhir, viewport HP.
- `setQuality` turun / angka >1 bisa menolong player lemah, tapi di render video pakai high — kualitas render tidak ditukar kecepatan preview.
- Di web: pause/destroy animasi di luar viewport, hormati `prefers-reduced-motion` (tampilkan frame akhir/poster), kasih `title`/`description`, jangan autoplay belasan Lottie sekaligus.

## Terjemahan ke proyek kita
- Video Detektif 777 / Web3 720×1280: Lottie buat aksen vektor kecil yang loop bersih — centang checklist progresif menggambar dirinya sinkron kata Ardi, loader/spinner panel, ikon sukses/gagal klaim, panah alur, badge. Panel modern + subtitle tetap sistem kita; Lottie bukan pengganti scene.
- Hero Upin: aksen Lottie boleh (sparkle vektor, garis bawah judul trim-path), tapi **putaran Upin tetap mesh GLB** diputar deterministik (Finn + Voxa3D). Lottie tidak menyelesaikan patah v6–v12 dan tidak boleh dipakai memutar gambar pipih.
- Web/space kita: empty state, onboarding, tombol interaktif segmen idle→sukses, ikon hidup — build light, reduced-motion, destroy saat unmount.
- Alur kerja: tentukan satu tugas gerak → tulis/generate JSON subset stabil (keyframe, tanpa expression) → load light, autoplay false → seek per frame di renderAt(t) → contact sheet + jerk → baru render penuh. Sama seperti gate skill cinecode/motion-kit: still dulu, jangan render buta.
- Free-only: player MIT gratis; AE/Bodymovin berbayar tidak disentuh (generate JSON sendiri); aset LottieFiles cek lisensi per file sebelum dipakai, jangan asal unduh buat video monetisasi.
