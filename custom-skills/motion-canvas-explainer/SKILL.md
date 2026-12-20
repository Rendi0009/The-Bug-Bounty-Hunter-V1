---
name: motion-canvas-explainer
description: Motion Canvas (motion-canvas/motion-canvas) TypeScript generator scenes, signals, waitUntil voice-over sync, 2D vector explainer, editor timeline, image-sequence/FFmpeg render for smooth 9:16 video
---

# Motion Canvas — explainer vektor sinkron narasi (adaptasi motion-canvas/motion-canvas)

Sumber: github.com/motion-canvas/motion-canvas, MIT, commit 7b91435, dicek 15 Des 2026. Ini adaptasi pola parafrase orisinal; installer/package upstream tidak dijalankan di tugas ini. Library lokal, gratis, tanpa akun/kredensial. Kalau nanti install: vet `package.json` dulu, pin versi, render lokal saja.

## Inti alatnya
Motion Canvas = dua hal yang dirancang bareng:
1. **Library TypeScript** untuk memprogram animasi pakai **generator function**.
2. **Editor** dengan preview real-time, timeline, dan time-event yang bisa digeser.

Targetnya spesifik: **animasi vektor informatif yang disinkronkan ke voice-over** (explainer diagram/teks/kode). Bukan alat 3D, bukan animasi karakter, bukan compositing film. Buat putaran Upin tetap mesh GLB di Three.js (skill Finn + Voxa3D); Motion Canvas dipakai buat scene diagram di sekelilingnya.

Paket monorepo: `core` (runtime, signals, flow, tween, easing), `2d` (node 2D + JSX runtime + layout flex + komponen Code + kamera), `ui` (editor), `vite-plugin` (dev/bundle), `player` (custom element web), `create`/`template` (bootstrap proyek), `examples`, `docs`. Exporter video FFmpeg adalah paket opsional terpisah.

## Model proyek & scene
- Proyek = daftar **scene berurutan**. Tiap scene generator: `makeScene2D(function* (view) { ... })`.
- `view` = root pohon node **retained** (mirip DOM, digambar ulang tiap frame). Bangun pohon pakai JSX, tapi **JSX runtime-nya bukan React** — tag JSX langsung jadi instance node. Jangan import komponen React / hook ke scene.
- Pegangan node pakai `createRef<T>()` (satu) / `makeRef` (array, buat stagger banyak elemen). Baca node-nya dengan memanggil ref-nya: `circle()`.
- Urutan gambar = urutan anak; atur z-order dengan moveUp/moveDown/moveToTop/moveToBottom.
- Komponen 2D: bentuk (Rect, Circle, Line, Polygon, Path, Spline/Bezier), teks (Txt), media (Img, Video), Code (highlight sintaks, animasi edit kode), Layout (flexbox), Camera (pan/zoom dunia), SVG. Komponen custom = class turunan Node/Layout dengan signal sendiri.

## Signals — satu permukaan buat baca/set/tween
Tiap properti node adalah **signal reaktif**. Tiga bentuk panggilan yang sama:
- `node().fill()` → baca nilai.
- `node().fill('#e6a700')` → set langsung.
- `node().fill('#e6a700', 1)` → **tween generator** 1 detik; jalankan dengan `yield*`.
- Rantai tween berikutnya pakai `.to(nilai, durasi)`. Easing bisa diganti per tween.
- Signal sendiri: `createSignal(awal)`; signal turunan: `createSignal(() => ...)` — nilainya ngikutin signal yang dibaca di dalamnya, propagasi malas (lazy). Ini kunci diagram hidup: satu signal `progress`/`radius`/`amount` menggerakkan teks angka, lebar bar, posisi titik, dan warna sekaligus — tidak akan desync antar elemen.
- Signal vektor (posisi/skala) punya sub-signal `.x`/`.y` yang bisa ditween sendiri-sendiri.
- `save()`/`restore()` node buat simpan keadaan lalu balik persis (pose awal scene, highlight sementara).
- Tween ke `DEFAULT` buat balik ke nilai bawaan properti.

## Flow — kode dibaca atas ke bawah kayak naskah
- `yield*` = mainkan animasi sampai selesai (delegasi ke generator lain). `yield` polos = tunggu frame berikutnya.
- Berurutan: `yield*` satu-satu. Bareng: `all(a, b, c)` tunggu semua selesai. Balapan: `any(...)` selesai saat yang pertama selesai.
- `chain(...)` urutan eksplisit, `delay(detik, task)` mulai belakangan (stagger masuk), `sequence(jeda, ...tasks)` stagger berurutan, `loop(n, task)` ulangi (Infinity buat ambient), `every(interval, fn)` panggilan periodik.
- `waitFor(detik)` jeda napas. **`waitUntil('nama-event')` = kunci sinkron narasi**: scene berhenti di titik itu sampai time-event bernama itu di timeline; di editor event-nya bisa digeser nempel ke kata narator tanpa ubah kode. `useDuration('event')` buat tahu jarak ke event berikutnya (atur durasi animasi pas di celah narasi).
- Thread latar: `spawn(task)` jalan sendiri tanpa di-yield (ambient loop, partikel, denyut) sementara alur utama lanjut.
- Fungsi generator sendiri = animasi reusable (`function* flicker(node) {...}` lalu `yield* flicker(...)`), kondisional/loop biasa di dalam scene sah karena ini kode beneran.
- Transisi antar scene dari core: fade, slide, zoom in/out, wait polos; durasi transisi tumpang tindih dengan akhir scene sebelumnya — hitung total durasi dari itu.

## Tween & easing
- Tween properti cukup kasih durasi; interpolasi angka/warna/vektor otomatis.
- Tween custom: `tween(durasi, value => {...})` dengan `value` 0–1, petakan sendiri pakai timing function + `map`/`lerp`. Pakai buat gerak sepanjang kurva, orbit, angka count-up dengan format sendiri.
- Easing bawaan lengkap (quad/cubic/quart, sine, expo, circ, back, bounce, elastic, linear). Aturan rasa kita: masuk pakai ease-out cubic/back ringan, keluar ease-in, gerak kamera smootherstep; bounce/elastic cuma buat aksen lucu, jangan buat panel bukti.
- Animasi angka selalu tween **angkanya** (signal), teksnya signal turunan yang memformat — jangan tween string.

## Audio & editor
- Satu trek audio per proyek (narasi). SFX per momen tidak native — mux belakangan di ffmpeg/editor. Buat kita: narasi Ardi jadi trek utama, musik + SFX digabung saat encode final.
- Alur sinkron yang bener: kunci audio dulu → tandai time-event per beat/kata kunci → scene `waitUntil` event itu → geser event di editor sampai nempel, kode tidak berubah.
- Editor buat scrub/preview/still snapshot dan geser time-event/variabel; keputusan timing akhir tetap dicek dari frame render, bukan perasaan preview.

## Render
- Video Settings: range, resolusi, fps, scale, color space. Buat kita: 720×1280, 30fps (60 cuma kalau gerak cepat memang butuh), scale 1 (supersample 2 lalu turunkan kalau teks kecil).
- Exporter bawaan = **image sequence** PNG ke folder output; exporter FFmpeg opsional = MP4 langsung + audio + fast-start. Jalur kita yang aman: image sequence → ffmpeg lokal mux narasi/musik/SFX → cek loudness.
- Render jalan frame demi frame deterministik dari play-head; hasil sama tiap render asal tidak ada sumber acak/waktu dinding di scene.

## Aturan anti-patah (pelajaran Upin v6–v11)
1. Gerak hanya dari tween/signal/generator. Dilarang `Date.now()`, `Math.random()` tanpa seed, timer, CSS transition di dalam scene.
2. Setup scene harus idempoten: editor scrub dan render mengulang scene; side-effect di luar signal (fetch, mutasi global) bikin frame beda antar render.
3. Satu sumber kebenaran per nilai: turunkan elemen lain dari signal yang sama, jangan tween dua properti yang harusnya selalu sama secara terpisah.
4. Stagger pakai `delay`/`sequence` dengan jeda tetap, bukan hitung manual yang meleset.
5. Verifikasi sebelum render penuh: still di beat penting + contact sheet, lihat gambarnya; sesudah render cek frame hitam/beku/loncat dan jerk antarframe. Jangan klaim mulus dari poster diam.

## Kapan pilih alat ini
- **Motion Canvas**: diagram alur (wallet → kontrak → pool), bedah kode/highlight baris, grafik angka count-up, checklist yang tercentang sinkron kata, peta/node jaringan 2D, panel bukti vektor.
- **Remotion** (skill motion-lab/marketing-videos): komposisi React, footage, caption per kata dari file, edisi aspek/tema.
- **Three.js/GLB**: apa pun 3D beneran termasuk putaran Upin.
- **Canvas draw(t) polos** (skill every-frame-is-code): efek prosedural bebas yang tidak butuh pohon node/editor.

## Terjemahan ke proyek kita
- Video Web3/Detektif 777 9:16: satu scene per beat narasi Ardi, `waitUntil` per kata kunci, panel modern di belakang (bukan kuno), checklist progresif dari satu signal, angka reward count-up jujur, Upin half-body hadap audiens sebagai Img statis di zona aman kanan-bawah (gerak halus float dari tween posisi, tanpa laptop), subtitle besar sinkron kata.
- Isi umum Web3/crypto/AI, bukan bounty doang; nama di video @ItemUpin25 buat X.
- Alur kerja: naskah → audio Ardi + timing kata → time-event → scene → still/contact sheet dicek → render image sequence → ffmpeg mux musik/SFX → QA frame + loudness → baru tunjukkan ke user.
