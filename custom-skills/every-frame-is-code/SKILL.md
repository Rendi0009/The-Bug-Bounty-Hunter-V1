---
name: every-frame-is-code
description: Every Frame Is Code (kiselas/every-frame-is-code, motion-kit) — code-drawn film/motion graphics, frame as pure function draw(t), Canvas/WebGL/Three.js/GLSL, kinetic typography, character dialogue, pixel retro, deterministic MP4 render + contact-sheet QA for smooth 9:16 video
---

# Every Frame Is Code / motion-kit (adaptasi kiselas/every-frame-is-code)

Sumber: github.com/kiselas/every-frame-is-code (link user "kiselas/every-" terpotong; repo aslinya every-frame-is-code, nama skill di dalamnya motion-kit), MIT, commit b69a65a, dicek 15 Des 2026. Repo kena execution-risk check: script/render/installer upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Isinya 33 file pengetahuan bernomor (00–33, tanpa 18–19) + runtime + contoh film + alat render/QA.

## Ide inti (yang paling kepakai buat kita)
- **Frame = fungsi murni dari waktu**, `draw(ctx, t)`: frame tidak mengingat frame sebelumnya. Akibatnya: bisa seek ke detik mana pun dan dapat frame yang sama persis, render headless per frame tanpa patah walau satu frame berat, dua render identik, edit satu kurva/warna lalu render ulang hasilnya sama kecuali satu beda itu.
- **Rencana sebagai data dulu, kode belakangan**: grid beat, daftar shot, daftar event ditulis sebagai tabel/array; gambar DAN suara membaca struktur timing yang sama, jadi sinkron bukan hasil tebakan.
- **Acak hanya seeded** (mulberry32 sejenis): parameter partikel dibuat sekali dari seed tetap, posisi dihitung dari parameter + t. `Math.random()` di kode gambar = flicker dan render tidak reproduksibel.
- **Dua mode satu halaman**: preview live (rAF, spasi pause, panah seek) dan mode render (`__draw(t)` dipanggil dari luar, `__meta` ukuran/fps/durasi, `__ready` sesudah font siap). Font wajib siap sebelum frame pertama.
- Efek yang butuh masa lalu (trail, motion blur) jangan pakai sisa frame sebelumnya: gambar objek di beberapa waktu lampau `t-k·dt` dengan opacity menurun (6–10 sampel cukup). Simulasi beneran (fluid/cloth): langkah dt tetap urut frame saat render, snapshot berkala buat seek live.

## Peta 33 file (pilih yang relevan, jangan baca semua)
- Fondasi: 00 brief agen (aturan wajib), 01 pipeline, 02 prompting, 03 gaya visual, 04 motion/easing, 05 transisi, 06 montage, 12 render+QA, 13 performa.
- Efek & teks: 07 cookbook efek (api, partikel, glow, grain, shader), 08 kinetic typography, 09 sinkron audio, 17 demoscene (plasma/tunnel/metaball sebagai rumus x,y,t).
- 3D & game: 11 Three.js, 10 game juice (hitstop, shake, squash-stretch), 24 anatomy (cutaway meledak, turntable produk), 25 diorama (dunia mini/isometrik/blueprint/halftone).
- Film panjang & karakter: 14 long-form (tesis, through-line, bab, callback), 29 dialogue (lip-sync, dubbing, maskot), 30 character factory (casting, kostum, temperamen), 31 acting (gestur pembicara/pendengar), 32 director (pilih shot otomatis), 33 voice studio (TTS lokal, kunci audio sebelum timing animasi).
- Gaya tangan & material: 22 style studies, 23 papercraft pop-up berengsel, 26 paint (cat air, pensil, hatching, tekanan pena), 27 craft (relief berlapis, felt, kayu, clay, ASCII), 28 studio (motion blur adaptif, beat alignment, catatan per frame, cek grafik).
- Retro: 15 pixel (framebuffer palet terindeks, dither, Mode 7), 16 chiptune (skor MML teks 4 kanal + SFX 8-bit).
- Motion khusus: 20 motion design (koreografi beat baru), 21 motion review (audit/sederhanakan/diagnosis performa animasi yang sudah ada).

## Aturan visual & gerak
- Satu dunia kontinu, kamera bergerak menembusnya — bukan slide yang berganti. Minimal 3 lapis kedalaman (latar/tengah/depan) dengan parallax. Satu sumber cahaya per scene, konsisten.
- Berani di satu tempat saja: satu pilihan memorable per video, sisanya disiplin. Hindari default AI: latar navy gelap + aksen amber, gradien neon, semua teks di tengah, partikel acak pengisi kosong, crossfade sebagai satu-satunya transisi. Gaya diturunkan dari subjeknya.
- Tiap gerakan punya tugas: hubungkan dua state, jelaskan sebab, arahkan perhatian, atau akui input. Kalau diam/cut lebih jelas, pakai itu. Peran elemen: lead (yang harus dilihat duluan), support, ambient, static anchor (judul/wajah yang menjaga orientasi & waktu baca).
- Relasi cue: bersama (flash + bunyi impact di frame kontak yang sama), overlap/stagger (urutan baca/rambatan/kedalaman), urutan (label sesudah targetnya muncul), carry (objek/framing dikenali lintas cut). Tulis tabel event: peran, mulai, tiba/kontak, tahan, keluar, dan jangkarnya (beat/kata/frame persis).
- Kurva sesuai aksi: tiba & menetap cepat = ease-out jarak pendek; diam-ke-diam terlihat = ease-in-out; jatuh/kontak = kurva mempercepat dengan frame kontak ditandai; proses stabil = linear; momentum/elastis = overshoot hanya kalau aksinya mendukung, pakai kurva deterministik/spring closed-form buat ekspor.
- Tahan frame saat diam membantu baca/antisipasi/penekanan; ambient halus kalau jeda terasa beku tak sengaja. Cut & aksen dijangkar ke cue yang penting (kontak, narasi, beat kuat).
- Teks: jangan menimpa objek penting/titik paling terang, zona aman 5–8% dari tepi, waktu baca minimal ±0,3 dtk per kata + 1 dtk margin.

## Film panjang & karakter bicara
- Di atas ±45 dtk: tesis satu kalimat, hook mengajukan pertanyaan di 2–4 dtk pertama, through-line yang membawa state lintas film (metrik HUD/motif/hitungan) dan berbalik minimal sekali, satu ide per pernyataan dengan gambar yang membuktikannya, angka disertai hitungan/sumber di caption, akhir memanggil balik gambar pembuka dan membingkai ulang tesis.
- Shot makin pendek menuju puncak, jeda sebelum puncak; 20–70 shot terasa satu film lewat tempo map (shot diukur dalam bar), transisi, HUD pembawa state, skor di clock yang sama.
- Karakter bicara: kunci audio final DULU, baru timing animasi mengikuti; gestur pembicara vs pendengar dibedakan; reaksi (mata mengikuti objek, menoleh) dijangkar ke kata/frasa; audisi suara dan cek kontinuitas antar giliran sebelum produksi. Buat kita: narasi Ardi dikunci, subtitle/gestur Upin mengikuti kata, bukan sebaliknya.

## Performa (biar render tidak patah/lemot)
- Dilarang baca piksel (`getImageData`) di loop frame — canvas pindah ke CPU dan semua gambar melambat berkali lipat; baca piksel hanya di init.
- Blur/glow dibakar ke sprite sekali render: jangan filter/shadowBlur/gradien per partikel per frame. Satu blur satu lapis utuh per frame masih oke.
- Lapis statis dirender sekali ke buffer offscreen; buffer dialokasi di init dan dipakai ulang (2–3 buffer buat transisi/post/mask), jangan bikin baru per frame.
- Komposit mahal (motion blur, whip, bloom) di buffer setengah/seperempat ukuran lalu diskala sekali. Cache dikunci oleh tampilan (glyph/warna/level blur), bukan waktu/urutan frame — worker paralel render chunk tidak berurutan.
- Canvas 2D cukup sampai beberapa ribu primitif; puluhan ribu partikel/bloom/distorsi/volume pindah WebGL/Three.js/shader. Kombinasi enak: gambar 2D lalu jadikan tekstur shader fullscreen buat post.

## Pixel/retro (kalau memang mau gaya itu)
- Batas dinyatakan di rencana dan dipegang: mis. 160×90, satu palet tetap, 4–6 warna per scene; gambar pakai indeks palet, bukan warna CSS, supaya palette map/swap jalan. Gerak whole-pixel (posisi/kamera/shake dibulatkan), skala/rotasi nearest-neighbor, smoothing mati.
- Fade/bayangan/transparansi = dither + palette map, bukan alpha. Suara retro = teks MML di tempo map film. Latar demoscene = rumus per piksel (x,y,t), stateless jadi bisa seek & render paralel.

## Render & QA (disiplin bukti visual)
- Iterasi fragmen dengan draft (setengah ukuran, 30fps); render penuh hanya buat final. Render lambat: profile per timecode buat tahu frame termahal, bukan menebak.
- Sesudah tiap render: contact sheet 1 frame per 0,5 dtk, LIHAT dan deskripsikan sebelum mengubah apa pun — cek tumpang tindih, jeda mati, clipping, lompatan brightness, pengulangan komposisi. Sheet mengecilkan frame, jadi cek frame tunggal ukuran penuh di timecode penting.
- Perbaiki per frame spesifik dengan menyebut timecode-nya. Putar interval yang kena buat menilai gerak & hold — poster diam tidak membuktikan mulus.
- Checklist: teks tidak menimpa objek/spot terang, di zona aman, cukup lama dibaca, tiap frame jelas lihat ke mana; tidak ada gerak linear yang harusnya easing; hook 2 dtk pertama (vertikal); palet konsisten aksen tidak beleber; tidak ada flicker acak; cut selaras cue; tidak ada hit keras sendirian sesudah sunyi; suara jelas di atas musik, loudness akhir sekitar −14 LUFS; dua render identik; preview live dan render sama timing-nya.
- Belajar dari video referensi: analisis shot/pace/tempo/cut-vs-beat/loudness + contact sheet + frame tengah tiap shot; cut di latar bersama sering tidak terdeteksi otomatis, hitung dari sheet-nya.
- Ekspor: H.264 yuv420p, CRF ±18, faststart; vertikal 1080×1920 (kita 720×1280) 30/60fps.

## Terjemahan ke proyek kita
- **Putaran Upin**: sudut = fungsi murni sudut(t) atas mesh GLB (nyambung Finn + Voxa3D), trail/motion blur dari sampel waktu lampau, bukan morph gambar 2D dan bukan state menumpuk — itu akar patah v6–v11. Verifikasi contact sheet selama putaran + frame penuh di samping/belakang sebelum klaim mulus; user yang menilai final.
- **Video Detektif 777/Web3 9:16**: rencana shot/event sebagai data, satu dunia marun/cream kontinu, lead-support-ambient-anchor per scene (headline lead, panel support, Upin anchor hadap audiens), caption sinkron kata narasi Ardi, hook 2 dtk, callback penutup.
- **Karakter**: Upin resmi tanpa laptop sebagai anchor; gestur/reaksi dijangkar kata narasi, audio dikunci dulu.
- Free-only: render lokal Node/Chrome/ffmpeg kita; TTS/layanan berbayar di contoh upstream tidak dipakai tanpa izin user (Ardi lokal + musik synth lokal). Lisensi MIT, tapi yang disimpan adaptasi pola, bukan salinan kode/aset contohnya.
