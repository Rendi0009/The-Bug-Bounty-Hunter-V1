---
name: threejs-game-skills
description: Adaptasi pola majidmanzarpour/threejs-game-skills (MIT, 10 skill agent untuk game Three.js premium) — director routing gameplay/graphics AAA/VFX/UI/debug/QA + generator 3D/image/audio opsional, playable loop dulu, authored forms sebelum glow, VFX 5-beat, deterministik seeded RNG + evaluateAt(t), motion evidence bukan stills, visual scorecard, budget draw call/mobile. Gunakan saat bikin game browser Three.js, upgrade visual 3D jadi premium, VFX 3D, atau render putaran model GLB (Upin) yang harus mulus dan terbukti dari frame gerak. Pasangan threejs-video-effects, finn-blender-3d-upin-rotation, voxa3d-upin-rotation.
---

# Three.js Game Skills — adaptasi pola (bukan install mentah)

Sumber: https://github.com/majidmanzarpour/threejs-game-skills
(dicek 15 Des 2026, commit def2d5b, lisensi MIT, 10 skill).
CATATAN KEAMANAN: repo kena execution-risk check di environment ini —
installer/script/scaffold-nya TIDAK dijalankan/diinstall mentah, dan
credential probe-nya (baca shell profile buat cek API key) TIDAK dipakai.
Yang disimpan pola workflow-nya (parafrase orisinal). Kalau nanti butuh
isi persis, baca SKILL.md aslinya dari GitHub.
FREE-ONLY: generator eksternal repo ini berbayar/ber-API-key
(Tripo 3D, Gemini image, ElevenLabs audio) — jangan daftar/bayar/
masukin key tanpa perintah user. Jalur gratis kita: procedural lokal,
Three.js lokal (three 0.180.0 di astra-edits/node_modules), Voxa3D
free credits buat GLB Upin.

## Peta 10 skill aslinya → kapan dipakai

1. **threejs-game-director** — pintu masuk kerja besar: routing fase,
   jaga scope/art direction user, verifikasi akhir. Edit kecil tetap
   edit kecil, jangan dipaksa pipeline premium penuh.
2. **threejs-gameplay-systems** — core loop, mekanik, input, kamera,
   fisika, scoring, game feel (hitstop/shake).
3. **threejs-aaa-graphics-builder** — visual premium: model kit
   prosedural, material PBR, lighting/shadow, shader permukaan,
   LOD/instancing, budget render, scorecard 10 kategori.
4. **threejs-aaa-vfx-builder** — VFX signature: combat/ability/
   ledakan/shield/portal/trail, partikel soft depth, post optik.
5. **threejs-game-ui-designer** — HUD, menu, overlay, responsif/touch.
6. **threejs-debug-profiler** — canvas hitam, error runtime/shader/NaN,
   resize/mobile, draw call/triangle/texture/memory.
7. **threejs-qa-release** — build produksi, screenshot + canvas pixel,
   bot playtest, visual regression, risiko rilis.
8. **threejs-3d-generator** — text/image-to-3D GLB/FBX, rigging,
   animasi (aslinya Tripo berbayar → ganti Voxa3D free/prosedural).
9. **threejs-image-generator** — konsep/texture/sky/icon (aslinya
   Gemini → ganti generate_image lokal).
10. **threejs-audio-generator** — SFX/musik/ambience (aslinya
    ElevenLabs → ganti synth lokal/Ardi TTS).

## Workflow inti (yang diambil)

- **Playable loop dulu, baru poles.** Scene representatif dengan aset
  asli dinilai sebelum memperbanyak level/varian. Kata user menentukan
  bar: "premium/AAA/poles/showcase" = pipeline penuh; permintaan kecil
  = kerjakan kecilnya sampai bagus, berhenti.
- **Urutan visual: bentuk → material → lighting → efek.** Glow tidak
  membuat primitif jadi premium. Setiap permukaan yang kelihatan
  (hero, musuh, ground, HUD, background layer) diauthor, bukan cuma
  hero. Kotak generik + fog/glow = placeholder prototype.
- **Scorecard, bukan rasa.** Nilai screenshot active-play per kategori
  (komposisi, hero, material, lighting, VFX, UI, dst) pakai bukti
  terukur; premium = tidak ada kategori lemah. Skor jujur, jangan
  klaim mulus/premium sebelum bukti frame gerak.
- **Deterministik.** Seeded RNG (bukan Math.random bebas), state dari
  waktu: `evaluateAt(t)`/`renderAt(t)` bisa di-scrub, hook
  setState/pause/reduced-motion. Ini kunci video tidak patah dan QA
  bisa diulang persis.
- **Motion evidence.** Animasi/VFX/putaran dinilai dari urutan frame
  bergerak (anticipation → transisi → impact → aftermath), bukan
  poster diam. Contact sheet + frame-diff/jerk antarframe.
- **Catatan proyek ringkas** untuk kerja besar: intent, keputusan,
  aset selesai + ID job, defect tersisa, next action — biar koreksi
  tidak mengulang generation yang sudah dibayar/selesai.

## VFX premium (hukum ringkasnya)

- Siluet + value terbaca walau bloom mati; bloom selektif HDR
  (threshold tinggi, radius sempit, strength pelan) hanya buat inti
  panas/edge impact.
- Timing 5-beat: anticipation → telegraph → hold+impact climax
  (jeda 50–110ms lalu punch 1–3 frame) → payload → aftermath
  (ember/debu menetap). Bukan loop datar/pop-in instan.
- Tiap efek topologi 3D beda (rail lurus, cone, cage ortogonal,
  tendril spline, wave, swarm) — jangan torus berputar diganti warna.
- Partikel/shield/beam yang menyentuh lantai/karakter di-soften pakai
  depth (fade interseksi + rim kontak), fallback mobile tanpa depth.
- Zero-alloc di update loop (pre-allocate geometry/instancing/scratch
  vector), shader NaN-safe (guard pow/normalize) — satu NaN bisa
  menghitamkan frame bloom.
- Budget: VFX draw call desktop ≤45 / mobile ≤20, texture prosedural
  bersama ≤4, point light dinamis ≤3 pooled (mobile 0–1), overdraw
  transparan ≤3 layer. Anchor VFX ke socket/bone asli, sinkron SFX.

## Terjemahan ke proyek kita

### Putaran Upin (pelajaran v6–v11)
- Hero harus model 3D jadi (GLB Voxa3D), diputar mesh-nya:
  `model.rotation.y = angleAt(t)` deterministik 60fps, kamera
  terkunci, motion blur subframe. Morph gambar 2D turnaround selalu
  ghosting/patah — jangan diulang (nyambung skill Finn + Voxa3D).
- Verifikasi pakai contact sheet frame gerak depan→samping→belakang
  →depan + metrik jerk; jangan klaim "mulus" dari poster. User yang
  vonis akhir.
- Lighting turntable: key + rim kuning, environment IBL pelan,
  tone mapping ACES, bayangan kontak; palet marun v9 dikunci,
  LEARN. CHECK. SHARE., @ItemUpin25, tanpa 777/laptop.

### Video Detektif 777 / Web3
- Satu scene 3D hero per video (aturan 21st: 1 efek hero + 1 teks +
  1 aksen), renderAt(t) per frame 720×1280, seed tetap.
- VFX 5-beat buat hook/reveal/peringatan; bentuk dulu baru bloom.
- QA: cek frame gerak + subtitle sinkron narasi Ardi sebelum render
  penuh; skor jujur per scene.

### Game browser (kalau user minta)
- Director routing: loop → graphics → VFX → UI → debug → QA rilis.
- Scaffold Vite+TS+Three ditulis sendiri lokal (jangan jalankan
  installer repo), test hook deterministik + screenshot viewport
  desktop/mobile, bot playtest sederhana buat klaim playable.
- Aset hero: GLB gratis/prosedural dulu; berbayar hanya atas
  perintah eksplisit user.

## Anti-pattern (jangan)

- Install/run script repo asing tanpa vet; credential probe baca
  shell profile; API key di kode browser/commit.
- Klaim premium/mulus dari stills atau metrik doang tanpa frame gerak.
- Glow/fog menutupi bentuk primitif; torus berputar jadi semua efek.
- Math.random di trajectori VFX; alokasi objek per frame di update.
- Mengulang generation aset yang sudah selesai karena catatan hilang.
