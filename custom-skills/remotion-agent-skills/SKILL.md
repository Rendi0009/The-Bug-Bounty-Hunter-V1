---
name: remotion-agent-skills
description: Remotion official agent skills router best-practices create markup studio render captions elements maps interactivity upgrade — workflow agen resmi Remotion 14 skill
---

# Remotion Agent Skills — router workflow resmi
Adaptasi pola orisinal dari remotion-dev/skills (commit 5aa7ec5, versi skill 4.0.550, dicek 15 Des 2026; clone sumber di `~/workspace/skill-sources/remotion-skills/` buat update). Ini pasangan `remotion-reference`: reference = API inti (useCurrentFrame/interpolate/spring/TransitionSeries), skill ini = routing + workflow agen resmi. Installer upstream (`npx remotion skills add`, `npx skills add`, `gh skill install`) tidak dijalankan; yang disimpan adaptasi pola, bukan salinan mentah.

## Router: 14 skill resmi, kapan yang mana
- `remotion-best-practices` = router payung, mencakup semua; ragu pilih yang mana mulai dari sini.
- `remotion-create` = proyek/composition baru. `remotion-markup` = nulis markup React (composition, animasi, layout, tipografi, media, efek, audio, font, timing). `remotion-interactivity` = markup bisa diedit di Studio.
- `remotion-studio` = buka preview. `remotion-render` = export video/still/OpenTimelineIO. `remotion-captions` = caption/subtitle. `remotion-elements` = komponen reusable dari Element library. `remotion-maps` = animasi peta. `remotion-multimedia` = Mediabunny di browser (metadata/trim/crop). `remotion-saas` = app/Player/rendering server. `remotion-docs` = cari docs terkini. `remotion-license` = lisensi. `remotion-upgrade` = upgrade paket + skill.
- Prinsip routing-nya: muat hanya skill yang relevan tugas itu, jangan baca semua. Tiap skill punya file referensi topik sendiri (markup saja ±30 file: 3d, audio, transitions, motion-blur, lottie, measuring-text, video-matting, dll) — buka file topiknya, bukan seluruh katalog.

## Aturan agen yang paling kepakai
- **Jaga perubahan user**: edit di luar percakapan yang mengejutkan jangan ditimpa; anggap disengaja atau tanya. (Sama seperti aturan kita: revisi hanya shot yang disentuh catatan user.)
- **Preview sebelum bangun**: begitu proyek bisa jalan, buka Studio dulu sebelum nulis/ubah composition, biarkan jalan selama kerja biar user bisa lihat dan mengarahkan. Di VM kita yang headless, padanannya: still frame persis + contact sheet di beat penting sebelum render penuh, shot contoh dikonfirmasi user baru bangun sisanya.
- **Render hanya kalau eksplisit**: resmi-nya render cuma kalau user benar-benar minta ("render/export/kasih MP4"); preview adalah antarmuka render yang lebih intuitif. Buat kita: user minta video jadi = render; user minta cek konsep = still/contact sheet dulu, jangan bakar render panjang.
- **Scaffold hati-hati**: periksa folder termasuk file tersembunyi sebelum milih lokasi; folder kosong → scaffold di situ, folder berisi → subfolder baru. `.env`/`.git` bukan sampah yang boleh dihapus; cuma metadata OS sekali pakai yang boleh dibersihkan. Tailwind hanya kalau diminta.
- Timeline klip: tiap klip yang diedit mandiri dapat node JSX-nya sendiri. Multi-scene: ikuti panduan multi-scene sebelum nulis, bukan improvisasi offset.

## Markup yang bisa diedit (interactivity)
- Markup baru default-nya editable di Studio: pakai komponen `Interactive.*` dengan `name` deskriptif, teks inline (bukan variabel jauh), semua style CSS inline, `interpolate()` inline di prop style (bukan dihitung di variabel lalu ditempel string transform), pakai properti `scale`/`translate`/`rotate` terpisah bukan `transform: scale(...)`.
- Skema props dipilih sadar: field yang memang mau diubah user di Studio saja yang diekspos. Metadata composition inline. Efek juga inline. Path SVG tetap editable (`Interactive.Path`, morph `interpolatePaths()` inline).
- `useCurrentFrame()` taruh di komponen terkecil yang butuh; ekstrak volume audio/judul/overlay jadi komponen sendiri biar seluruh scene tidak re-render tiap frame. Ekstrak lintas batas timing wajib jaga koordinat frame aslinya.
- Timing ditulis `detik * fps` dari `useVideoConfig()` langsung di node JSX (`trimBefore={4 * fps}`) — Studio bisa edit dan tetap benar kalau fps berubah.
- Animasi scale pakai `output: 'perceptual-scale'` biar terasa linear di mata.

## Render yang benar
- Selalu sebut composition ID eksplisit; tanpa ID muncul picker interaktif / gagal di terminal non-interaktif. Daftar ID: `npx remotion compositions`.
- Pakai browser bawaan Remotion buat render (termasuk HtmlInCanvas); jangan paksa `--browser-executable`/chromeMode kecuali user minta eksplisit.
- Props masuk lewat `--props` JSON inline/file, shallow-merge di atas defaultProps — satu template banyak varian (judul kasus, angka reward) tanpa edit kode.
- Still buat cek komposisi; `render --frames=0,30,90` buat beberapa frame gambar sekali jalan (nama file di-padding, daftar foldernya jangan tebak nama).
- Video transparan dan export OpenTimelineIO (timeline editable buat DaVinci/Premiere) hanya kalau diminta; render biasa tidak butuh itu.
- Lisensi: individu/≤3 orang gratis (Cartiman masuk Free License, lihat remotion-reference). Jalur checkout/Stripe/MCP license di skill resmi TIDAK disentuh tanpa perintah user — free-only.

## Caption, Elements, Maps, Multimedia
- Caption semua diproses sebagai JSON tipe `Caption` (`text/startMs/endMs/timestampMs/confidence/pageBreakAfter`): transkripsi, impor SRT, dan tampilan adalah tiga jalur terpisah. Buat kita timing kata Ardi dikunci sebagai data JSON itu, caption + panel + checklist membaca jam sama.
- Elements = komponen React reusable; install menyalin source-nya ke proyek (jadi milik user, bisa diedit). Alur aman resminya: install library dulu → dry-run (`elements use <url> --composition <id> --dry-run`) baca file/paket/aset yang akan dibuat → baru install `--yes` → adaptasi teks/warna/props → cek di Studio. **Source Element jalan di proyek kita: hanya dari URL yang user kasih atau library tepercaya, vet dulu sebelum install** (sama kayak aturan skill kita). `--overwrite` hanya dengan persetujuan user.
- Maps: pilih tepat satu teknik dari shot-nya — static map (gambar satelit + animasi di atas), MapLibre (tanpa API key, gratis penuh — default kita), Mapbox/MapTiler (butuh key, gaya/3D building lebih bagus), CesiumJS (flythrough terrain 3D). Key berbayar tidak dimasukkan tanpa izin user.
- Multimedia/Mediabunny: metadata durasi/dimensi audio-video dan trim/crop di browser; video matting/background removal masuk wilayah markup.

## Docs & upgrade
- API jangan dari ingatan: cari docs terkini lalu baca halamannya sebagai Markdown (tambah `.md` di URL docs) sebelum implementasi. Kunci pencarian di skill resmi tidak disalin ke sini.
- Upgrade: `npx remotion upgrade` kalau CLI lokal ada (sekalian update skill proyek); manual = semua `remotion` + `@remotion/*` ke satu versi persis sama, paket bantu (zod/mediabunny/transformers) diselaraskan versi rekomendasi `@remotion/studio`, lockfile diperbarui, diff manifest ditinjau, `npx remotion versions` buat cek. Jangan upgrade di tengah proyek video yang sedang jalan tanpa alasan.

## Batas free-only & terjemahan ke proyek kita
- SaaS/Lambda/Vercel/Cloudflare rendering, checkout lisensi, Mapbox/MapTiler key, Element library berbayar: tidak disentuh tanpa perintah user. Render lokal saja.
- Video Detektif 777/Web3 720×1280: create → markup+interactivity (editable, interpolate inline) → still/contact sheet (padanan Studio) → render eksplisit per segmen; caption JSON sinkron kata Ardi; Upin resmi half-body hadap audiens tanpa laptop; isi Web3/crypto/AI umum, @ItemUpin25.
- Putaran Upin tetap mesh GLB (Finn + Voxa3D) diputar `rotation.y = sudut(frame)` di ThreeCanvas — skill resmi pun tidak mengubah morph 2D jadi mulus; akar patah v6–v12 tetap di situ.
- Pilih alat tetap: Remotion buat React/footage/caption/varian; Motion Canvas diagram vektor; Three.js hero 3D murni; Manim grafik presisi.

Sumber: github.com/remotion-dev/skills commit 5aa7ec5, dicek 15 Des 2026. Upstream tidak dijalankan/disalin mentah.
