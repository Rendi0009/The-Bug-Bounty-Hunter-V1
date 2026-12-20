---
name: manim-explainer
description: Manim Community Edition (ManimCommunity/manim) Python mathematical animation, Scene construct, Mobject VMobject, Create Write Transform, ValueTracker updaters always_redraw, Axes plot graph, rate_func lag_ratio, 3Blue1Brown style explainer render for 9:16 video
---

# Manim — animasi explainer matematis gaya 3Blue1Brown (adaptasi ManimCommunity/manim)

Sumber: github.com/ManimCommunity/manim, MIT ganda (3blue1brown LLC + Manim Community Developers), versi 0.22.1, commit 637c86f, dicek 15 Des 2026. Ini adaptasi pola parafrase orisinal; script/installer upstream tidak dijalankan/disalin mentah, clone sumber di `~/workspace/skill-sources/manim/` buat update. Manim **belum terpasang** di VM (cek 15 Des 2026: import gagal, ffmpeg ada, LaTeX tidak ada) — install butuh izin/cek dulu karena dependensinya berat (lihat bawah).

## Inti alatnya
Manim = mesin animasi **Python** buat video penjelasan presisi: bentuk, rumus, grafik, dan diagram digambar & digerakkan pakai kode, bukan timeline drag-drop. Lahir dari 3Blue1Brown (Grant Sanderson); edisi komunitas (ManimCE) fork yang dirawat komunitas dengan dokumentasi/test lebih rapi. **Jangan campur instruksi install ManimCE dengan 3b1b/manim** — dua proyek beda, dicampur pasti rusak.

Kekuatan khasnya yang tidak dimiliki stack JS kita:
- **Transform antar bentuk/rumus** yang menginterpolasi titik demi titik (persegi jadi lingkaran, rumus berubah suku demi suku) — bahasa visual "ini berubah jadi itu" paling bersih.
- **Matematika beneran**: sumbu, plot fungsi, bidang bilangan yang terdistorsi fungsi non-linear, vektor, matriks, permukaan 3D.
- **Write/Create**: teks & bentuk digambar goresan demi goresan kayak ditulis tangan di papan.

Batas jujur: Manim itu 2D vektor (3D-nya permukaan/kamera sederhana, bukan mesh karakter). **Putaran Upin 360° tetap mesh GLB di Three.js/Blender** (skill Finn + Voxa3D) — Transform Manim atas gambar Upin sama penyakitnya dengan morph 2D v6–v11: patah/ghosting. Manim dipakai buat scene diagram/grafik/rumus di sekeliling Upin.

## Model scene
- Satu video = class turunan `Scene` dengan method `construct(self)`; isinya urutan perintah yang dibaca atas ke bawah kayak naskah: buat objek → `self.play(animasi)` → `self.wait(detik)` → ulangi.
- `self.add(obj)` menaruh objek tanpa animasi; `self.play(...)` menganimasikan; `self.remove(obj)` membuang. Objek yang sudah di-play tetap di layar sampai di-fade/remove — scene adalah panggung yang menumpuk, kelola sendiri siapa masih tampil.
- Varian scene: `Scene` biasa; `MovingCameraScene` (kamera bisa pan/zoom ke detail); `ThreeDScene` (kamera orbit, sumbu 3D, permukaan); `ZoomedScene` (kaca pembesar inset). Buat Shorts kita default `Scene`, kamera gerak hanya kalau detail memang harus diperbesar.
- Satu file bisa banyak scene; render pilih nama scene-nya. Pecah video panjang jadi scene per beat biar render ulang per segmen murah (nyambung pola render-per-segmen skill Vincentwei).

## Mobject — semua yang tampil
- Semua elemen = **Mobject**; yang berbasis kurva vektor = **VMobject** (bentuk, teks, garis). Punya posisi/skala/rotasi/warna/fill/stroke, bisa di-`shift/scale/rotate/flip`, di-`next_to/align_to/move_to/to_edge/to_corner` relatif objek lain atau tepi frame.
- `VGroup(a, b, c)` mengelompokkan; `.arrange(DOWN/RIGHT, buff=...)` menata berbaris dengan jarak konsisten — jangan hitung koordinat manual kalau arrange/next_to bisa.
- Bentuk siap pakai: Circle, Square, Rectangle, Triangle, Polygon, Line, Arrow, Dot, Brace, SurroundingRectangle (kotak highlight), Underline. Warna konstanta bertingkat (BLUE_A..E, YELLOW, PINK, dll) + hex sendiri.
- Koordinat: satuan Manim, asal di tengah frame, frame default 16:9 lebar ±14,22 × tinggi 8. Buat 9:16 atur config (bawah) lalu sadari lebar menyempit — tata letak vertikal (arrange DOWN), teks pendek per baris.
- `set_default` per class buat gaya konsisten satu proyek (stroke width, warna) — satu sumber kebenaran visual.

## Animasi inti
- Masuk: `Create` (gambar goresan bentuk), `Write` (tulis teks/rumus), `FadeIn(shift=...)`, `GrowFromCenter`, `DrawBorderThenFill`, `SpiralIn`.
- Keluar: `FadeOut(shift=...)`, `Uncreate`, `Unwrite`, `ShrinkToCenter`.
- **Transform**: `Transform(a, b)` memorf a jadi b di tempat (a tetap identitasnya, bentuknya jadi b); `ReplacementTransform(a, b)` mengganti a dengan b (setelahnya yang hidup b). Salah pilih = objek hantu dobel/hilang di animasi berikutnya — ini bug Manim paling sering. `TransformMatchingTex`/`TransformMatchingShapes` mencocokkan bagian yang sama antar rumus/bentuk biar suku yang tetap tidak ikut meleleh.
- Gerak properti: `obj.animate.shift(UP).scale(2).set_color(RED)` — rantai method jadi satu animasi; target akhir dihitung dari keadaan sekarang.
- Penekanan: `Indicate`, `Circumscribe`, `Flash`, `Wiggle`, `ApplyWave`, `FocusOn` — aksen sekali, jangan diulang-ulang.
- Fungsi titik: `ApplyPointwiseFunction` / `obj.animate.apply_function(...)` mendistorsi seluruh bidang/bentuk (grid melengkung kena fungsi) — jurus khas 3b1b buat nunjukin transformasi ruang; siapkan `prepare_for_nonlinear_transform()` dulu biar kurva cukup rapat.
- Gabungan: beberapa animasi dalam satu `self.play(a, b, c)` jalan bareng; `AnimationGroup`/`Succession` buat urutan dalam satu play; `LaggedStart(*anims, lag_ratio=0.1)` stagger masuk berurutan (checklist/baris rumus muncul satu-satu); `lag_ratio` juga parameter per animasi grup.

## Waktu, easing, sinkron narasi
- `run_time` per play; `rate_func` = kurva easing (smooth default, linear, rush_into/rush_from, there_and_back, wiggle, exponential_decay). Aturan rasa kita: smooth buat hampir semua, linear cuma buat gerak mekanis/angka berjalan, there_and_back buat sorotan yang balik.
- Manim tidak punya timeline editor; sinkron ke narasi Ardi = hitung durasi dari word-timing lalu set `run_time`/`wait` per beat secara eksplisit (beat table sebagai data, sama seperti skill motion lain). Audio bisa ditempel `self.add_sound(file, time_offset=...)`, tapi jalur kita lebih aman: render video senyap per scene → mux narasi/musik/SFX di ffmpeg → cek loudness.
- Plugin voiceover komunitas ada (manim-voiceover) tapi TTS-nya banyak yang berbayar/API-key — **free-only: tidak dipakai**, tetap Ardi lokal + timing manual.

## Updaters & ValueTracker — diagram hidup
- `ValueTracker(0)` = angka yang bisa dianimasikan; `tracker.animate.set_value(10)` menggerakkannya.
- `obj.add_updater(lambda m: ...)` menjalankan fungsi tiap frame: label nempel objek bergerak, angka ngikutin posisi, garis nyambung dua titik. `always_redraw(lambda: ...)` membangun ulang objek dari tracker tiap frame (grafik yang tumbuh, brace yang ngikutin lebar).
- Ini pola diagram hidup Manim: satu tracker menggerakkan angka, bar, titik di kurva, dan warna sekaligus — tidak desync (setara signal Motion Canvas).
- Jebakan: updater yang lupa di-`clear_updaters()` terus melawan animasi berikutnya; updater berbasis `dt` (waktu nyata) bikin render tidak deterministik — pakai tracker, bukan jam.

## Teks & rumus
- `Text("...")` render via Pango (font sistem, tanpa LaTeX) — **jalur kita buat teks Indonesia**; atur font/weight/warna per kata pakai t2c/t2w, tapi cek glyph & lebar di still dulu.
- `Tex`/`MathTex` butuh **LaTeX terpasang** (berat, belum ada di VM) — hanya kalau rumus memang perlu; alternatif ringan: tulis rumus sebagai Text biasa atau render Typst (extra opsional). Jangan install LaTeX diam-diam; minta izin user dulu (unduhan besar).
- `DecimalNumber`/`Integer` angka hidup yang bisa di-updater; `Code` buat potongan kode ber-highlight.
- Teks panjang = musuh 9:16: pecah baris manual, font_size konsisten per peran (judul/isi/caption), cek safe-area atas-bawah Shorts.

## Grafik & data
- `Axes` (x_range/y_range, label), `ax.plot(lambda x: ...)` kurva fungsi, `ax.get_area` arsir di bawah kurva, titik/label ngikutin kurva via tracker + always_redraw.
- `NumberLine`, `NumberPlane`/`ComplexPlane` bidang grid; `BarChart`, `Table`/`MathTable` buat data; `Graph`/`DiGraph` buat simpul-tepi (alur wallet/kontrak/validator).
- Angka di grafik wajib jujur & bersumber (aturan kita): sumbu mulai dari nol kecuali dinyatakan, count-up berhenti di angka asli, label satuan nempel.

## Render & config
- CLI: `manim render -qm file.py NamaScene` (kualitas l/m/h/k = 480p/720p/1080p/4K), `-s` simpan frame terakhir saja (still buat cek), `-n` lompat ke animasi ke-N, `-r lebar,tinggi` resolusi bebas, `--format=mp4/gif/webm`, `-t` latar transparan (buat komposit di atas scene lain), `--fps`.
- 9:16 kita: set di file `config.pixel_width=720`, `config.pixel_height=1280`, `config.frame_width/height` ikut rasio (mis. 4,5 × 8) — atau manim.cfg per proyek. Draft `-ql` buat iterasi, final `-qh` (1080×1920) lalu turunkan, atau langsung 720×1280.
- Renderer: Cairo (CPU, default, stabil) vs OpenGL (lebih cepat, sebagian fitur beda, rawan di headless) — default Cairo buat kita; OpenGL hanya kalau terbukti jalan di VM.
- Cache: Manim menyimpan partial movie per animasi; ubah satu beat tidak render ulang semua — tapi cache basi bisa menipu, bersihkan folder media proyek kalau hasil tidak masuk akal.
- Deterministik: render sama tiap kali asal tidak ada random tanpa seed/updater dt; seed eksplisit kalau pakai acak.

## Install & keamanan (free-only)
- MIT, gratis penuh, lokal, tanpa akun. Tapi dependensi sistem berat: ffmpeg (sudah ada), Cairo, Pango, pkg-config; LaTeX opsional sangat besar. Di VM belum terpasang — **install = unduhan + paket sistem, minta izin user dulu**, pin versi (0.22.1), vet pyproject (numpy/scipy/pycairo/manimpango/moderngl dll, tidak ada kredensial/eksfiltrasi), jangan jalankan script upstream mentah.
- Docker image resmi ada tapi menarik image besar — sama, izin dulu.
- Jupyter magic `%%manim` ada buat coba-coba; jalur produksi kita file .py + CLI.

## Terjemahan ke proyek kita
- **Kapan Manim menang**: grafik angka reward (klaim Rp50jt vs asli Rp5jt sebagai bar/area yang tumbuh jujur), kurva harga/supply, diagram alur transaksi/validator (Graph), rumus tokenomics yang bertransformasi suku demi suku, bidang grid yang melengkung buat konsep "ruang keadaan", checklist/baris bukti yang Write satu-satu sinkron kata Ardi.
- **Kapan jangan**: putaran/karakter Upin (mesh GLB), panel UI modern/footage/caption kinetik (Remotion/GSAP), thumbnail (Satori), efek anime (sakuga). Manim = satu scene diagram di dalam video, bukan seluruh video.
- Format tetap: 720×1280, Upin resmi hadap audiens tanpa laptop di zona aman (komposit PNG/GLB di luar Manim atau ImageMobject diam), isi Web3/crypto/AI umum bukan bounty doang, @ItemUpin25, subtitle Indonesia sinkron Ardi di lapisan edit akhir.
- Alur kerja: beat table dari narasi → scene per beat → still frame terakhir tiap scene (`-s`) dicek visual → draft `-ql` contact sheet → final → mux audio ffmpeg → QC jerk/loudness. Jangan klaim mulus dari poster diam; Manim memang frame-accurate, tapi Transform antar bentuk yang titiknya beda jauh tetap bisa terlihat meleleh — cek frame tengahnya.
