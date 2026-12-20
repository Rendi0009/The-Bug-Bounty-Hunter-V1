---
name: theatrejs-motion-design
description: Theatre.js motion design editor for web — Project Sheet Object Sequence keyframes graph editor, @theatre/core studio r3f, deterministic scrub sequence.position for smooth 9:16 video and Upin GLB rotation
---

# Theatre.js — motion design editor (adaptasi theatre-js/theatre)

Sumber: github.com/theatre-js/theatre, dicek 15 Des 2026, commit publik 6ea82b9. Ini adaptasi pola parafrase orisinal; script/installer upstream TIDAK dijalankan/disalin mentah. Lisensi penting: `@theatre/core` Apache-2.0 (runtime produksi), `@theatre/studio` AGPL-3.0 (editor dev saja — jangan masuk bundle final). README bilang pengembangan 1.0 sementara di repo privat, lisensi tetap OSS; versi publik terakhir yang umum dipakai 0.7.x — pin versi persis kalau dipakai, jangan `latest` membabi buta.

## Inti: editor keyframe visual, runtime cuma sumber nilai
Theatre.js TIDAK me-render apa pun. Ia menginterpolasi prop dari keyframe lalu menyerahkan nilai polos ke host (Three.js, DOM/CSS, canvas) lewat callback. Yang dipecahkan: menempatkan & membentuk keyframe **dengan mata** di timeline/graph editor, bukan menebak angka easing di kode — persis celah pipeline code-only kita (Remotion/Motion Canvas/renderAt) yang lemah di rasa gerak.

Hierarki wajib hafal:
- **Project** = file simpan. `getProject('Nama', { state })`, idempotent per nama; nama harus sama persis dengan state JSON yang diekspor. `project.ready` promise — tunggu sebelum play/scrub produksi.
- **Sheet** = scene/komponen yang dianimasikan bersama; satu sheet punya tepat satu **Sequence** (timeline-nya). `project.sheet('Scene')`, boleh instanceId buat sheet yang sama dipakai berkali-kali.
- **Sheet Object** = entitas bernama berisi prop bertipe. `sheet.object('Upin', { ...props })`. Kunci/nama stabil = alamat data di state JSON; ganti nama = keyframe yatim.
- **Props** dideklarasikan pakai `types`: `number` (dengan `range`, `nudgeMultiplier`), `compound` (grup xyz), `rgba`, `boolean`, `string`, `stringLiteral`, `image` (asset handle + `project.getAssetUrl`), dll. Nilai awal + range yang masuk akal = slider editor yang enak, bukan angka liar.
- **Sequence** = keyframe + posisi playhead. `sequence.play({iterationCount, range, rate, direction})`, `pause()`, `position` (detik, bisa di-set), `pointer.length`, `attachAudio({source})` buat sinkron musik/narasi di editor.
- Baca nilai: `obj.onValuesChange(cb)` (return unsubscribe — wajib dipanggil saat detach/unmount), `obj.value`, pointer `obj.props.x` + `onChange`/`val` dari core buat nilai tunggal.

## Workflow authoring → produksi
1. Dev: `studio.initialize()` hanya di development (dynamic import / guard NODE_ENV), core + studio terpasang. Keyframe kesimpan otomatis di localStorage browser.
2. Di Studio: pilih object → klik kanan prop → *Sequence* / *Sequence all* → playhead di detik X → tombol diamond kuning = keyframe di nilai saat itu. Graph editor (tombol di samping prop) buat kurva bezier per prop: ease masuk/keluar dibentuk visual, bukan preset buta.
3. Export: menu project di Studio → Export to JSON → `state.json` di-commit bareng kode (isinya data saja, aman di-diff).
4. Produksi: `getProject('Nama', { state: stateJson })`, TANPA studio di bundle. `project.ready.then(...)` baru play/scrub. Catatan jebakan: kalau state dipasang tapi Studio masih aktif, editan Studio tetap kesimpan ke localStorage dan bisa menimpa tampilan — bedakan mode dev vs render final secara eksplisit.

## Aturan deterministik buat render video kita (anti-patah)
`sequence.play()` itu wall-clock — buat preview saja, DILARANG buat render final frame-per-frame.
- Render final: scrub manual `sheet.sequence.position = t` di dalam `renderAt(t)` kita, t dari nomor frame/fps. Nilai prop jadi fungsi murni dari t: seek ke detik mana pun, render paralel/tidak berurutan tetap identik, tidak ada jitter timer.
- Satu sumber waktu: narasi Ardi / beat musik menentukan t; Theatre, caption, dan kamera membaca t yang sama (nyambung motion-lab + every-frame-is-code).
- Motion blur: sample position di t−Δ, t, t+Δ lalu blend — bukan mengandalkan blur bawaan player.
- Verifikasi sebelum klaim mulus: contact sheet frame selama gerak + metrik jerk antarframe, bukan poster diam (pelajaran Upin v6–v11).

## Integrasi host
- **Three.js vanilla**: object per mesh/kamera/lampu, `onValuesChange` menulis `mesh.rotation.set(...)`, posisi kamera, intensitas lampu, warna material. Satuan disepakati di awal (mis. rotasi dalam putaran ×2π atau radian langsung) dan ditulis di nama/range prop biar tidak salah tafsir.
- **React Three Fiber** (`@theatre/r3f`): `SheetProvider sheet={...}` membungkus scene, `editable as e` + `theatreKey` wajib di tiap elemen editable (`<e.mesh theatreKey="...">`), `useCurrentSheet()` di dalam provider, kamera pakai `PerspectiveCamera` dari drei yang dibuat editable. Extension diimpor dari `@theatre/r3f/dist/extension` (sengaja terpisah biar studio+extension gampang dibuang dari produksi) lalu `studio.extend(extension)`.
- **DOM/SVG/React**: prop x/y/opacity/scale → `element.style.transform/opacity` di callback. Micro-interaction & panel UI video (kartu kaca, CTA pill, checklist) bisa di-keyframe rasa geraknya di sini, lalu di-scrub deterministik saat render.
- **Scroll-driven**: `sequence.position = scrollOffset * val(sequence.pointer.length)` — pola fly-through kamera; buat video, ganti scroll dengan t.
- **Audio**: `attachAudio` di sequence buat authoring sinkron beat; render final audio tetap di-mux ffmpeg dari file yang sama, jangan percaya playback editor.

## Terjemahan ke proyek kita
- **Putaran Upin**: mesh GLB (jalur Finn + Voxa3D) jadi Sheet Object `Upin` dengan prop compound rotation/position/scale; keyframe rotation.y 0→1 putaran dengan kurva graph editor (ramp accel/decel halus, tahan hadap audiens di awal/akhir), kamera + rim light kuning ikut di-keyframe. Render: scrub position=t per frame 60fps. Ini menggantikan morph gambar 2D yang selalu ghosting/patah — yang diputar mesh 3D beneran, kurvanya dibentuk visual.
- **Video Detektif 777/Web3 9:16**: satu sheet per scene (hook, bab, bukti, checklist, CTA), object buat judul raksasa, panel, kartu Meet Upin/The mood, Upin half-body kanan-bawah; prop opacity/offset/tilt di-keyframe, subtitle tetap sinkron kata Ardi dari timing data, bukan dari Theatre.
- **Kapan TIDAK pakai**: animasi prosedural murni (partikel, shader, fisika) tetap kode; Theatre buat gerak hero yang butuh rasa tangan manusia. Jangan jadikan state JSON sumber kebenaran narasi — beat/shot plan tetap data kita.
- Free-only: core+studio gratis OSS, tidak ada akun/API key; jangan upload aset ke layanan apa pun buat ini. Studio AGPL hanya alat dev lokal.

## Jebakan
- Nama project/sheet/object berubah setelah keyframe dibuat = data tidak nyambung.
- Lupa unsubscribe `onValuesChange` / `detachObject` = callback hantu dobel gerak.
- Studio ikut ke bundle produksi = bloat + lisensi AGPL; pisahkan import-nya sejak awal.
- Keyframe di localStorage belum diekspor = hilang saat browser bersih; export JSON tiap sesi authoring selesai.
- Range prop terlalu lebar = slider tidak presisi; kunci range sesuai gerak nyata (rotasi, opacity 0–1).
