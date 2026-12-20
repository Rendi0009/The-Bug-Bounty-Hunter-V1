---
name: cartoon-3d-animated-shorts
description: Animated story shorts 55-70s karakter 2D di dunia 3D (three.js + Remotion) — beat fakta, voice word-timing, shot plan, ink outline, lens blur, look-match terukur, QA frame-by-frame
---

# Cartoon 3D Animated Shorts (adaptasi mromidev/claude-animated-shorts)

Sumber: github.com/mromidev/claude-animated-shorts, MIT (kode+dokumen; frame referensi hanya buat studi gaya), commit e3b817b, dicek 15 Des 2026. Script/template upstream TIDAK dijalankan/disalin mentah (execution-risk); ini adaptasi pola parafrase orisinal. Inti: short vertikal 55–70 detik, karakter kartun 2D pipih (bean-head, outline tinta) hidup di dunia 3D berwarna (kota lukis, langit jenuh, DOF, kamera meluncur), narasi + SFX/musik sintesis, render three.js di dalam Remotion di mesin sendiri — tanpa generator video AI. Contoh terbukti upstream: short 67 detik soal jembatan Broughton 1831.

Repo berisi: SKILL.md pipeline penuh, `templates/bridge/` (sumber short contoh: world/characters/ink/lens blur/grade/story-camera), `templates/audio/` (SFX+musik march sintesis, mix ducking+loudness), `templates/scripts/` (stills, side-by-side sheet, merge shot, QA frame-by-frame), `references/` (STYLE_BIBLE dari 20 short referensi, 7 laporan terukur motion/depth/textures/characters/lighting/outlines/grade, 38 frame referensi, 20 contact sheet). Referensi = ukur look-nya, JANGAN salin naskah/karakter/shot/channel-nya; cerita, karakter, suara selalu punya sendiri.

## Aturan upstream yang TIDAK diadopsi mentah
- Upstream: tanpa caption/label, Inggris saja, satu nada suara, mix musik +3 dB / SFX −6 dB, ekspor 2K 1440×2560, verifier model terkuat tiap cek. Buat kita: subtitle Indonesia sinkron kata TETAP dipakai (gaya Detektif 777/Web3), narator Ardi tegas bersih, kanvas kerja 720×1280 (naik 1080×1920/2K hanya kalau render sanggup), verifier = cek visual sendiri + contact sheet sebelum klaim bagus.
- Yang diadopsi: lelucon/hook dari fakta nyata teriset, simpan progres tiap langkah, sekali naskah disetujui langsung kerjakan sampai jadi.

## Pipeline
1. **Topik & fakta.** Satu cerita nyata mengejutkan dengan sebab-akibat fisik yang kelihatan, plus analogi sehari-hari sederhana buat menjelaskannya. Fakta + sumbernya ditulis di atas SCRIPT.md sebelum naskah.
2. **Naskah** (~3,7 kata/detik, 55–70 detik). Rumus beat: Hook (fakta absurd satu baris) → Setting (tahun, tempat, kebanggaan) → Aksi (eskalasi 3–4 beat makin besar) → Snap (momen patah) → Deadpan double line ("Untungnya… / Sialnya…") → Penjelasan (satu ide fisika lewat analogi) → Konsekuensi (aturan yang lahir) → Callback twist penutup. Jangan narasikan yang sudah kelihatan di layar.
3. **Suara dulu, gambar ngikut.** Rekam/generate voice.wav, buat word timing words.json (STT apa pun yang ada timing per kata), betulkan timing manual. Semua shot, reaksi visual, dan SFX dikunci ke timing kata ini — reaksi visual mendarat 0–3 frame SEBELUM katanya.
4. **Shot plan sebagai data** (story.ts): SHOTS (id, frame awal/akhir, cahaya siang/golden, mode crowd, tau waktu cerita), XFADE di ganti tempat/waktu, FLASH sesudah hook, CAMS per shot (key posisi/look/fov/roll), KICKS guncangan impak, DOF per beat, FOREGROUND prop dekat kamera. Satu file data = sumber kebenaran timing.
5. **Dunia 3D.** Preset cahaya siang vs golden-hour (matahari relatif kamera, dibekukan per shot), shading dua-tone, kota/bangunan + prop kit CC0 diwarnai ulang, tekstur lukis Canvas2D resolusi tinggi dengan seam digambar gelap, shader langit, fog = warna horizon, culling garis pandang (buang apa pun yang menghalangi ray kamera — kamera jangan sampai masuk rumah).
6. **Karakter 2D.** API gambar Canvas2D (kanvas desain 600×1000, telapak di y=975): kepala bean, tungkai stick, outline plum tebal-tipis, pustaka ekspresi wajah. Di scene jadi billboard hadap kamera + crowd + kartu efek, kedip, siklus jalan; kartu diterangi cahaya scene (bukan emissive). Billboard karakter di layer khusus supaya tidak kena outline dunia (mereka bawa tinta sendiri).
7. **Post berurutan tetap:** ink outline → lens blur pre → lens blur main → bloom → tone map netral → grade, MSAA 4. Tiap parameter piksel diskalakan ke tinggi output. Grain film OFF (referensi tidak ada grain; file membengkak 3–4× dan jadi bubur di platform).
8. **Suara sesudah timing gambar terkunci.** Tabel event → SFX sintesis + skor orisinal di-duck di bawah narasi; output mix 48 kHz panjang persis + stem + cue sheet. Timing gambar berubah = suara dibuat ulang.
9. **Look check.** Render still setengah ukuran di frame kunci, buat side-by-side lawan frame referensi, nilai per area (warna/lighting/ink/tekstur/karakter/depth/komposisi) + daftar fix bernomor frame. Ulangi ronde sampai skor naik, jangan klaim dari poster diam.
10. **Render final + QA.** H.264 CRF rendah, mux audio manual (Remotion menulis track audio senyap — map video dari render, audio dari mix). QA tiap frame: hitam, putih, beku, loncat/pop, plus loudness + contact sheet. Fix temuan, audit akhir, baru serahkan.

## Nilai look terukur (titik mulai, bukan harga mati)
- **Cahaya siang:** matahari az ~75/el ~48 relatif kamera; lit hangat terang, shade dingin kebiruan (tint dingin HANYA di shade); langit biru jenuh ke horizon pucat, fog = horizon 25→300 m, haze biru tipis lewat 60 m. **Golden:** matahari rendah backlit, key oranye, shade violet-biru (jangan cokelat), langit peach ke ungu, fog peach hanya lewat 50 m, disc matahari + bloom, bayangan kontak + bayangan kartu asli.
- **Albedo:** rumah bata/cream/ochre/terracotta muted dengan plinth/cornice/sill/chimney; batu abu-beige hangat desaturasi; kayu ochre seam nyaris hitam; besi gelap desaturasi. Jangan lemon, jangan lavender di muka kena cahaya.
- **Ink dunia:** nyaris hitam, ~5 px dekat → ~3 px jauh di 1080 lebar, hampir konstan terhadap jarak; hanya siluet, lompatan depth, dan crease normal — tidak ada garis di sambungan dinding/lantai atau horizon; tint fog hanya di jauh. **Ink karakter:** plum gelap, lebih tebal di sisi bawah/bayangan.
- **Lens/DOF:** blur latar di ~1/3 durasi (close-up, medium, insert), fokus di mata baris depan; wide/establishing tetap tajam. Nilai blur turun bertahap dari hook/close-up (paling besar) ke wide (nol).
- **Karakter:** ~3,5 tinggi-kepala, kaki 1,4 HH, tungkai stick ~0,055 lebar kepala, tangan titik tinta; kepala bean h/w ~0,94 dagu sempit mahkota runcing; mata ~0,26 W terpisah, tanpa blush/highlight mata, muka terang ~0,93, belasan ekspresi; bob jalan 3–7%, lean 1–7°, kaki planted stride ~0,8 m; kedip tiap 0,5–2,3 detik selama 4 frame; bayangan kontak rapat ~0,5 di bawah kaki + ekor searah matahari; rim golden hanya di dalam (jangan salinan luar offset — jadi bingkai foto).
- **Kamera:** cut keras di lompatan besar, sisanya glide smootherstep 18–40 frame; tiap hold merayap push-in 0,15–0,35%/frame (0,6%/frame di kata punch) — hold statis ≥4 frame dilarang, terbaca beku di QA; roll 4–5°; tanpa float handheld; guncangan impak flip tanda tiap frame, decay ~7 frame; prop foreground di ~1/3 shot.
- **Warna:** luma median siang ~0,57, hitam tidak crushed, chroma lit terkendali; bloom hanya di emissive HDR (threshold 1,0).

## Look-match loop (buat "bikin mirip X" apa pun)
1. **Ukur referensi dulu.** Satu laporan per topik (motion, depth, textures, characters, lighting, outlines, grade) berisi ANGKA, bukan kata sifat; brief bersama; laporan = sumber kebenaran semua agen sesudahnya.
2. **Sandbox satu pemilik per file.** Salin proyek per area (cam/world/mat/char/post), tiap agen hanya edit file miliknya di sandbox-nya dan render still dari sana. Kontrak antar-area hidup di konstanta ekspor (layer NOINK, tabel DOF, preset LIGHTS/LOOK) — ubah kontrak = kabari semua pembacanya.
3. **Merge terarah.** Gabung hanya file milik area yang dipilih (backup main dulu), typecheck, sinkronkan ulang semua sandbox dari main sebelum ronde berikutnya.
4. **Verify segar.** Penilai independen lihat side-by-side, skor per area /10 + fix bernomor frame; petakan fix ke pemilik file, lanjutkan agen pemilik itu (konteksnya utuh). Skor contoh upstream naik dari 5/3/4/5/4/7/4/6 ke 7/5-6/5-6/6/5-6/7/6-7/6-7 dalam 4 ronde.

## Gotcha
- Material kit CC0 sering teal: warnai ulang per nama material.
- Ink satu pass dengan DOF akan tertimpa blur: ink pass sendiri SEBELUM blur.
- Parameter post berbasis piksel wajib diskalakan resolusi (still 0,5× vs final 1,33×); renderer bisa clamp dpr ≥1 jadi still "setengah" tetap buffer penuh — cek ukuran buffer sebenarnya.
- **Disk:** tiap bundle Remotion menyalin public/ (~1,3 GB) ke folder temp dan tidak menghapusnya; puluhan GB bisa penuh dan render mati ENOSPC. Arahkan TEMP/TMP render ke drive besar, bersihkan bundle/profile lama sesudah proyek selesai dan tidak ada render jalan. Di VM kita /tmp kecil (512 MB) — jangan render Remotion berat sebelum cek ruang; still dulu.
- Versi paket postprocessing tertentu pernah dilaporkan render frame kosong/flat di instalasi segar — pin versi yang terbukti jalan dan tes still sebelum render panjang.
- Render 2K lambat (~4 fps, ±10 menit/67 detik); still setengah ukuran 3–8 detik sesudah bundle ~40 detik. Rencanakan ronde cek dari still, bukan render penuh berulang.
- File scratch .ts di folder output merusak typecheck: namai .txt.

## Jebakan keterbacaan (cek tiap prop/shot baru)
- Ayunan satu tali yang hilang di belakang anak terbaca seperti GANTUNGAN: selalu dua tali ke papan lebar, anak di tengah, rangka A di tiap ujung.
- Prop/flotsam <2 m dari lensa jadi blob raksasa terpotong di tepi frame; kamera bergerak = cek ulang semua prop dekat posisi barunya.
- Semak foreground terpotong tepi frame terbaca "bola hijau": prop foreground harus dikenali atau dibuang.
- Bendera/warna bisa salah baca negara/era: pakai yang benar periode.
- Papan lukis kena matahari samping jadi abu-biru tak terbaca: muka papan material unlit.
- Rim light salinan luar offset mengubah topi jadi bingkai: rim dalam saja, kepala/torso saja.
- Railing setinggi dada menembus karakter: lensa ~2,5 m supaya rail melintasi kaki, bukan torso.
- Hold datar terbaca freeze di QA (span beku ≥12 frame): tiap hold wajib creep push-in.

## Terjemahan ke proyek kita
- Format cerita fakta 55–70 detik ini cocok buat Kasus Detektif 777 versi cerita (satu kasus nyata, sebab-akibat kelihatan, analogi sederhana, callback) dan kartun hewan lucu (karakter 2D bean di dunia 3D lukis) — tapi karakter kita sendiri: Upin resmi hadap audiens tanpa laptop / Mimi-Lili-Bobi, bukan karakter referensi.
- Suara dikunci dulu (Ardi + word timing) baru shot plan; reaksi visual 0–3 frame sebelum kata; subtitle Indonesia sinkron kata tetap jalan di atasnya.
- Dunia 3D lukis + ink + DOF + kamera glide = alternatif panel modern Web3 v12 kalau mau scene hidup; putaran Upin tetap mesh GLB 3D (skill Finn+Voxa3D), billboard 2D hanya buat karakter yang memang pipih by design.
- Look-match loop + sandbox per file + skor per area = cara benerin video tanpa render buta berulang (pelajaran Upin v1–v11): ukur, still, side-by-side, fix bernomor frame.
- Free-only: render lokal three.js/Remotion, SFX/musik sintesis lokal, prop CC0; tidak ada generator video berbayar. Cek lisensi Remotion buat pemakaian komersial sebelum monetisasi.
- Nyambung: cinecode-film-in-code (gate plan/still), every-frame-is-code (frame fungsi murni t), motion-lab-video (Remotion anti-jitter), vincentwei-video-craft (SHOTBOOK + shot contoh), threejs-video-effects, marketing-videos-remotion.
