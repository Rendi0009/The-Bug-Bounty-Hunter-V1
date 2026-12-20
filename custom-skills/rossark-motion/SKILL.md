---
name: rossark-motion
description: Rossark motion (rossark0/rossark-motion-skill) — bring drawn SVG/illustration/mascot to life calmly at 60fps, live face, full-body acting, never teleport, one clock, flow vs track, follow-through by delay, reference-video measurement; for Upin/Detektif 777 character video
---

# Rossark Motion — gambar diam jadi hidup (adaptasi rossark0/rossark-motion-skill)

Sumber: github.com/rossark0/rossark-motion-skill (MIT, commit a64ec17, dicek 15 Des 2026). Repo kena execution-risk check: script/template/demo upstream TIDAK dijalankan/disalin mentah; ini adaptasi pola parafrase orisinal. Aslinya skill Claude Code buat React Native (react-native-svg + Reanimated) & SwiftUI (TimelineView + Canvas), metodenya jalan juga di web/video kita (HTML/SVG/Canvas + render deterministik per frame).

Inti: gerak gampang, terasa HIDUP susah — harus napas, ngelirik, kedip, geser berat, akting, tanpa freeze/loncat. Kesalahan khas agen: ganti gambar (teleport ekspresi), tween per pose berhenti mati di tiap pose, semua gerak sinkron kayak mesin, kedip flicker, semua bounce, seam garis tipis di muka. Obatnya: satu clock, pivot beneran, bagian ekor telat se-beat, idle life nggak pernah berhenti, jalur mulus lewat pose kunci, amplitudo kecil kurva kuat.

## 0. Catatan proyek dulu
Cari MOTION.md di samping art / aturan proyek / memori animasi — aturan proyek mengalahkan semua di bawah (kode gerak yang ada, kit art, batas rig, larangan owner). Nggak ada catatan: bikin file catatan gerak di samping art, isi sambil jalan, update tiap ronde. Buat kita: Upin resmi hadap audiens, tanpa laptop, leher nyambung, tangan utuh, mulut natural bukan tempelan mangap.

## 1. Prinsip (berlaku buat apa pun)
1. **Jangan teleport.** Interpolasi semua: pupil geser, pintu ayun, api miring; nggak ada snap gambar ke gambar. (Ini penyakit putaran Upin v6–v11: morph antar-view = teleport halus.)
2. **Tenang default.** Gerak timed kurva kuat, tanpa bounce overshoot kecuali brand memang bouncy.
3. **Amplitudo kecil.** Hidup itu halus; ragu → separuhin.
4. **Arc & pivot.** Bagian gerak = layer sendiri, putar di pivotnya: pangkal batang, engsel pintu, leher kepala, kaitan lampu. Geser lurus = mekanis.
5. **Overlap & follow-through.** Bagian nggak gerak bareng: ujung cabang telat & lebih jauh dari pangkal; rambut/ekor lag di belakang kepala; papan gantung tetap ayun sesudah angin berhenti. Praktik: wave sama, phase delay membesar sepanjang rantai.
6. **Variasi tanpa chaos.** Item berulang (hujan, daun, bintang) phase + kecepatan + ukuran beda dari seeded(i). Dilarang Math.random() per frame, dilarang semua sinkron; benda se-layar napas beda phase.
7. **Satu aksi utama per scene + 2–3 idle loop.** Aksi utama cerita; loop cuma bilang "tempat ini hidup". Sampingan/background diam.
8. **Opacity cuma buat muncul/hilang** (uap, tetes, sparkle, notif), jangan buat redup setengah.
9. **Layout nggak gerak.** Gerak di dalam gambar (transform grup), bukan resize/geser view.
10. **Reduced motion = diam.** Loop freeze frame 0 (harus gambar bagus), one-shot tampil frame akhir (harus kebaca sendiri).
11. **Nggak ada yang jalan tak terlihat.** Off-screen/hidden/background: semua clock pause.
12. **Gerak cepat butuh frame cukup.** Di 30fps <100ms = 2–3 frame = flicker. Kedip/kontak/snap dibuat cukup lama, render/export 60fps kalau bisa.

## 2. Engine (satu clock kecil)
- **Clock:** loop clock (idle life, muter selamanya) + one-shot clock (scene bercerita, main sekali lalu tahan). Satu clock per karakter/grup/scene, bukan per bagian kecil. Semua yang gerak baca clock yang sama — di video kita: fungsi murni dari t/frame.
- **Track:** keyframe [ms, nilai, 'out'?], tiap segmen ease in-out (atau ease-out kalau ditandai). Key terakhir = key pertama biar loop nggak loncat. Track berhenti di tiap key — bener buat SATU gerak (kedip, kelopak, pintu).
- **Flow:** buat akting/rantai pose (badan, lengan, putar kepala). Lewat tiap key dengan kecepatan kontinu, nggak overshoot. Pakai track buat akting = berhenti mati tiap pose = robot.
- **Helper bentuk:** wave(t,period,phase) -1..1 halus (ayun/bob/napas); loop(t,period,phase) 0..1 (drift/jatuh); bell(p) fade in-out; seg(t,a,b) jendela one-shot jadi 0..1 (satu beat); seeded(i) variasi stabil per item.
- **Kurva:** yang bepergian (tatapan, ayun, pintu, kelopak nutup) ease-in-out cubic-bezier(0.77,0,0.175,1); yang buka/tiba (mulut, kelopak buka lagi, prop muncul, bar tumbuh) ease-out cubic-bezier(0.23,1,0.32,1); ease-in cuma yang pergi/jatuh; loop tanpa akhir (hujan, conveyor, gear, rotasi) linear.

## 3. Resep per subjek (angka = unit gambar + ms, titik mulai)
- Karakter: napas 1–2 unit/3–5 dtk, tilt kepala 3–6°, kedip tiap 3–4 dtk.
- Ekor/telinga/rambut/antena: rotasi di akar, wave phase telat 0,1–0,2 per segmen, 4–10°.
- Tanaman: rotasi di pangkal 1,5–4°, siklus 3–6 dtk, daun ayun sendiri seeded, ujung > pangkal.
- Kain/bendera/syal: potong strip/titik, offset wave phase jalan sepanjang kain, amplitudo membesar jauh dari tepi tetap.
- Api/lilin: miring 2–4° + stretch 3–6% di dua wave beda periode (mis. 700 & 1100ms), api dalam wave ketiga. Tanpa jitter random.
- Asap/uap: naik 8–14 unit sambil bell fade, 2–3 gumpal beda phase.
- Air: ripple ring tumbuh 0→1 fade bell; permukaan path titik wave phase jalan; benda ngambang bob 1–2 unit rock 2°.
- Hujan/salju/daun: loop per item seeded phase, kecepatan ±20%, drift x; salju ayun samping wave lambat; linear.
- Awan/langit: drift horizontal loop 20–60 dtk, layer belakang lebih lambat (parallax); sinar matahari muter 30–60 dtk.
- Lampu/bintang/layar: glow tumbuh 2–5% /2–4 dtk; bintang twinkle scale kecil + opacity dip seeded; LED kedip on/off; layar flicker jarang, jangan konstan.
- Mesin/gear/kipas/jam: gear linear rasio gigi; jarum jam step per detik ease-out, titik dua kedip 0,5 dtk; kipas stabil.
- HP/alarm/notif: buzz ±3° (4 siklus ~0,45 dtk) lalu jeda, garis getar cuma saat burst; notif slide-in ease-out lalu diam.
- Kendaraan: badan bob 0,5–1 unit, roda linear, scenery parallax loop. Jangan shake frame utuh.
- Benda nunggu di-tap: nggak pernah diam — pulse squash-widen kecil 1,5–3% beat 200–350ms, bulge pindah sisi (~1% lebar); stop saat antisipasi tap, balik saat diam lagi.
- Ngambang/levitasi: masuk naik dari jauh di bawah (1/4–1/3 tinggi) melambat, drift turun-balik beberapa % tinggi, pergi naik sambil fade; kaki gantung lemas, bayangan napas ikut tinggi.
- Ikon/logo: main sekali saat muncul (draw-on, putar kecil, kedip) lalu diam; tanpa loop abadi di UI chrome; press = scale 0,97 di tombol, bukan di gambar.
- Chart/diagram: one-shot garis draw stroke-dash, bar tumbuh dari pangkal ease-out stagger 40–80ms, angka count-up ease-out; frame akhir = datanya.
- Scene: satu aksi one-shot saat muncul, lalu idle loop isinya.

## 4. Karakter dalam: live face + badan
**Muka hidup:** mata putih polos tanpa pupil digambar; di atasnya (koordinat kepala) mata hidup: pupil geser ter-clip ke putih; kelopak & pipi = kulit ter-clip bentuk 2 unit LEBIH BESAR dari putih (pas putih = tepi anti-alias bocor, kelihatan kayak kacamata). Lalu yang nutup kelopak (hidung, poni, kacamata), lalu mulut hidup.
Channel choreo: lookX/lookY (offset pupil), lid/lidRight (0 buka–1 tutup), cheek (squint senang), mouth (dalam mulut buka), tilt (rotasi kepala derajat, terapkan ke layer kepala).
Loop 6–9 dtk: tatapan istirahat + 1–2 lirikan ke sesuatu di scene, glide ~500ms tahan ≥1 dtk. Kedip tiap 3–4 dtk: tutup ~110ms, tahan 30–50ms, buka ~190ms ease-out (buka lebih lambat dari tutup), kelopak bawah naik ~15% ketemu atas (tutup di tengah mata). Kedip saat kepala muter. Kadang double blink. Tutup 70ms di 30fps cuma 2 frame = flicker. Loop nutup: key terakhir = pertama.
Rasa: capek tatap bawah/layar lid istirahat 0,3–0,4 kedip lambat+berat; sedih bawah-menjauh lid 0,1; senang ke penonton+teman cheek naik sekali/loop; ngomong ke lawan bicara mouth suku kata 8–14 (~180ms); fokus tetap tugas lid 0,1 kedip jarang saccade kecil; nggak bisa tidur mata lebar ke langit lalu jam, tutup capek lambat di akhir.
**Badan & kepala:** layer rambut belakang, badan, kepala (+muka hidup), depan (tangan, prop pegangan). Napas layer naik 1–2 unit ease-in-out. Tilt kepala+rambut belakang di pivot leher; jangan tilt kalau tangan nempel muka (copot). Terpotong tepi: gambar beberapa unit di bawah crop biar potongan nggak kelihatan saat naik. Makhluk tanpa rig muka: napas + follow-through telinga/ekor + putar kepala utuh sesekali tetap hidup.

## 5. Akting full-body (yang bikin nggak robot)
1. **Pose mengalir, nggak berhenti:** semua channel akting baca flow, bukan track. Tahan pose = ulang nilainya di key; idle layer bikin tahan tetap gerak.
2. **Nggak ada frame beku (moving hold):** selama di layar tiap channel bawa idle kecil walau pose "diam". Periode membagi loop, tiap bagian sendiri: napas tinggi badan ±1–1,5%/2–3 dtk; tungkai ayun beberapa derajat dua periode, kiri-kanan beda phase; sendi beberapa derajat; tilt kepala ±2°/4–5 dtk; berat drift samping 4–5 dtk; putar kepala hint ~5% putaran penuh.
3. **Layer tiap channel:** nilai akhir = pose kunci (flow) + idle (wave) + follow-through (salinan parent telat) + aksen (wave dinyalakan jendela seg: lambaian, kepak sayap, kibas ekor).
4. **Follow-through pakai delay, bukan spring:** anak baca parent sesaat lalu, 60–150ms, kekuatan 0,3–0,6. Counter-motion: kepala = sendiri − 0,45×lean(t−110ms) (kepala tegak lagi se-beat sesudah badan miring). Trailing: sendi += 0,45×(parent(t−90ms)−parent(t)) — lag lalu nyusul, tanpa overshoot. Lengan bawah, tangan, ekor, telinga, rambut semua begitu.
5. **Tungkai ditekuk:** dua segmen satu sendi bundar, dua sudut: akar a + tekuk sendi e (lengan: a sudut bahu keluar, 0 gantung; lengan bawah nunjuk a+e). Lurus cuma ayun pendulum; sendi tempat akting. Segmen sama panjang. Gestur lengan: wave a60 e+110 (lengan bawah naik samping kepala, lambai ±10–15°/0,6–0,9 dtk); tangan di pinggang a30 e−95 (tangan belakang badan, sendi mecah siluet); fist pump a55 e+60; lengan bentang keseimbangan a80–120 e~0; V ke atas a150 e0 (lurus terangkat boleh stretch ~30%).
6. **Muter tanpa gambar baru (2.5D):** yaw −1..1 geser tiap bagian menurut kedalaman: yang paling menonjol (hidung/paruh/moncong) geser paling banyak ~13% lebar kepala; mata+mulut ~10%; outline diam; belakang (telinga, rambut belakang) geser lawan ~9% (yang jauh nyelip belakang kepala); print/garis dada geser 8–12% lebar torso ter-clip. Pupil mimpin putaran, kedip saat muter.
7. **Geser berat:** pinggul geser samping bawa semua di atasnya; kaki rotasi dari pinggul biar telapak tetap napak (sudut ≈ geser/panjang kaki radian); kaki tanpa beban ngangkat dikit.
8. **Mendarat kayak badan:** hover sesaat, jatuh gravitasi lift=top×(1−k²) stretch 5–10%, sebelum kontak lengan naik; kontak squash 15–20%, lengan snap keluar, pulih satu overshoot kecil, settle. Hop: crouch 5–10%, stretch 5–10%, parabola, squash sama.
9. **Volume dijaga:** tinggi scale sy → lebar scale 1/sy^0,6.
10. **Pecah simetri:** kiri-kanan nggak pernah mirror (sudut/phase/tekuk beda). Simetris = manekin.
11. **Di udara kaki gantung:** apa pun ditahan ketiadaan menggantung: kaki lemas rapat, jari kaki nunjuk bawah (kaki muter 60–80° di pergelangan), satu lutut tekuk dikit (kaki itu lebih pendek), dua kaki tukar lambat, lengan gantung agak keluar ayun. Ratakan kaki sesaat sebelum napak.
12. **Bayangan ikut tinggi:** tetap di lantai, gap kelihatan di bawah yang di udara, ukuran scale ikut jarak (mis. 1−tinggi/220 unit) — napas saat ngambang, membesar saat jatuh. Bayangan tetap = badan kepaku tanah. Bentuk ikut kamera: pill tipis view datar, oval lebar view dari atas.
13. **Prop & kontak:** prop masuk sudah gerak dari luar tepi terlihat (frame device: luar tepi layar). Menggelinding: putar jarak/radius, melambat ease-out. Mata+kepala ngikutin prop datang & pergi, kedip saat muter ke dia. Pukulan/tendangan: berat ke sisi tumpu, tungkai bebas buka keseimbangan; tungkai pemukul wind-up berhenti di puncak; ayun lewat prop tercepat — kontak di TENGAH ayunan, bukan akhir; follow-through balik, lengan lawan ayun melawan. Prop terlempar: x=x0+vx·s, y=y0−vy·s+g·s²/2, muter; squash 60–100ms saat kontak (~15% sepanjang hantaman, 10% lebih lebar melintang). Sesudahnya karakter nonton pergi, lalu reaksi.
14. **Sudut kamera = build, bukan tweak.** View datar samping: proporsi gambar sendiri + bayangan pill tipis. Kamera dikit di atas (ramah mainan, game/avatar/reward) ganti build utuh — nudging badan samping beberapa % cuma kelihatan stretch. Dalam lebar kepala: kepala 40–50% tinggi total; torso pendek ~0,6 lebar kepala, lebih sempit dari kepala, taper ke pinggang; kepala langsung di kerah tanpa leher; kaki pendek ≤1/4 tinggi rapat; lengan gantung sampai pinggul; telapak bundar gelap dari atas, atasnya nyelip bawah kaus kaki/celana; lantai kelihatan, bayangan oval lebar 1,3–1,5 lebar kepala, tinggi ~1/3 lebar, kaki di paruh bawahnya. Angka di satu objek build, hitung titik napak dari situ.
15. **Frame buat tempat dilihat:** di HP karakter sebesar layar izinkan, ruang buat pose terlebar & lompat tertinggi, kaki di bagian bawah layar. Figur kecil hilang di tengah = placeholder.

Bentuk kode: pose(t) murni; key pose data bersama (satu array per channel) biar "tahan lambaian lebih lama" = edit satu baris; idle cuma saat terlihat.
Checklist sebelum bilang hidup: nggak ada beku di layar walau tahan; nggak ada momen semua berhenti bareng; kepala & ujung tungkai tiba sesudah badan; kiri-kanan nggak mirror; berat pindah sisi minimal sekali; kepala muter minimal sekali + kedip saat muter; mendarat squash volume utuh; di udara kaki gantung + bayangan berubah ikut tinggi; prop masuk luar layar sudah gerak + mata ngikutin.

## 6. Scene bercerita
Clock one-shot beberapa detik mulai saat scene muncul. Beat = jendela seg(t,a,b) jadi 0..1, ditulis data {ring:[0,900], reach:[900,1500], stop:[1500,1700]}. Beat berikutnya mulai dikit sebelum sebelumnya selesai (overlap). Akhir tahan frame final, cuma idle loop jalan. Carousel scene: yang pergi selesaikan exit sebelum berikutnya mulai (atau crossfade di atasnya, jangan lewat frame kosong/gelap); cuma scene di layar yang jalan.

## 7. Gerak di interface
Ikut aturan Emil Kowalski + Family values Benji Taylor (simpel, fluid, delight).
- Frekuensi nentuin kadar: ratusan kali/hari (shortcut, ngetik, scroll list) tanpa animasi; puluhan (hover, tab, toggle) minimal cepat; sesekali (sheet, toast, ganti layar) transisi standar; jarang (onboarding, reward, perayaan, empty state) delight penuh. Delight = penekanan selektif.
- Tiap gerak ada tujuan: nunjukin asal-tujuan, state berubah, konfirmasi sentuh, jelasin cara kerja, rayakan momen langka. "Kelihatan keren" bukan tujuan di layar sering.
- Kontinuitas: elemen di dua layar jalan/morph, nggak dihapus-digambar ulang; transisi searah aksi; label ganti makna morph (Continue→Confirm), nggak swap.
- Durasi UI: press 100–160ms, popover/tooltip kecil 125–200ms, menu 150–250ms, sheet/modal 200–500ms; di bawah 300ms kalau bisa. Idle loop ilustrasi detik-an bebas.
- Kurva: masuk/respons ease-out kuat; gerak di layar ease-in-out kuat; konstan linear; jangan ease-in buat yang ditunggu user (cuma jatuh pergi/gravitasi).
- Timing asimetris: lambat saat user mutusin (tahan konfirmasi), cepat saat sistem jawab (lepas, dismiss); exit lebih cepat dari entrance; kedip tutup lebih cepat dari buka.
- Nggak ada muncul dari ketiadaan: masuk scale 0,9–0,97 + opacity, jangan scale 0 (sparkle/titik kecil kecuali).
- Press: scale ~0,97 lalu balik, gambar di dalam tetap.
- Bisa diinterupsi: aksi lagi tengah animasi → lanjut dari nilai sekarang ke target baru, jangan restart nol/loncat.
- Glitch makan kepercayaan: seam rambut, frame drop, loncat di sambungan loop, kedip flicker = produk nggak hati-hati. Cek resolusi & frame rate penuh sebelum bilang selesai.

## 8. Performa & jebakan
Satu clock per karakter/grup/scene, sisanya fungsi waktunya. Pause off-screen/hidden/background/reduced-motion (loop di balik opacity 0 tetap makan). Item banyak (partikel, daun, bintang): satu SVG/Canvas dihitung dari clock sama, bukan view animasi satu-satu. Id SVG unik (clip path global se-layar). Canvas engine berat jangan digandakan/dijalankan di balik yang lain.
Jebakan gambar yang muncul saat gerak: seam dua tepi anti-aliased di garis sama = garis rambut (cutout even-odd berakhir di outline, tepi clip di atas tepi lain) — gambar bentuk SATU outline (U terbalik keliling muka, bukan cap berlubang), zoom cek. Bagian tumpang tindih satu path: union subpath bisa cancel arah beda (nonzero winding) bolong — fill tiap bagian sendiri. Cincin kacamata keliling mata tutup: clip kelopak 2 unit lebih besar dari putih.
Platform: RN motion.ts + react-native-svg/Reanimated (live di deps tiap useAnimatedProps; withRepeat restart dari nilai sekarang → reset 0 sebelum mulai, cancel cleanup; easing deklarasi atas modul karena worklet capture saat dibuat); SwiftUI Motion.swift + TimelineView/Canvas (redraw tiap frame saat jalan — pause, satu per scene); Web matematika sama di rAF/Motion value, SVG attr atau CSS transform grup, prefers-reduced-motion.

## 9. Dari video referensi (ukur, jangan nebak)
1. Baca fps & panjang (ffprobe width/height/r_frame_rate/duration).
2. Contact sheet frame rate PENUH, crop subjek, 1–2 detik per sheet. Sheet 2fps cuma pose; cuma frame rate penuh nunjukin timing, follow-through, moving hold — itu yang bikin hidup.
3. Ukur gerak pakai angka: gerak 1–5% (jiggle, napas, float, ayun) nggak kelihatan di sheet dan sering persis yang bikin referensi hidup; yang kelihatan diam mungkin nggak. Track tepi subjek per frame di fps sumber pakai warna subjek sendiri: tepi atas di beberapa kolom = bob/squash/tilt; tepi kiri-kanan satu baris = melebar/ayun/miring. Baca amplitudo % ukuran subjek + periode, pakai angka itu.
4. Beat ditulis data start/end ms.
5. Bagian per bagian: kaki, tangan, kepala, mata, bayangan, prop, background — referensi ngapain, kita samain. Bagian diam saat sisanya gerak = mati (kaki datar di bawah badan ngambang, bayangan tetap, mata cuek).
6. Proporsi rasio satu unit (lebar kepala): share kepala, tinggi/lebar torso, panjang kaki, ukuran telapak & bayangan; bandingkan punya kita. "Kelihatan stretch/off" hampir selalu rasio jauh, bukan beberapa %.
7. Gambar harus persis: crop subjek, scale 2x, grid di atasnya, baca sudut/kurva tiap bentuk satu sistem unit.
8. Warna sample piksel, jangan nebak; state nyala/glow sample momen itu juga, blend antar warna jangan swap.
9. Bandingkan berdampingan momen sama: render kita waktu sama, tumpuk di bawah referensi, cari beda timing/amplitudo/pose; track render sendiri juga, bandingkan angka.
10. Publish = bikin sendiri: ukur+copy persis oke tes privat; demo/repo/produk publish butuh karakter & art orisinal (maskot brand = trademark/copyright).
Cek tanpa device: render frame offline PNG → ffmpeg MP4/GIF, baca contact sheet frame sendiri sebelum nunjukin; crop pakai ukuran piksel PNG (scale 2 = 720pt jadi 1440px). Frame device: scene punya height, stage di dalamnya, background isi penuh, aksi tetap; scale ke layar dalam frame, subjek sebesar layar izinkan + ruang pose terlebar/lompat tertinggi, kaki bawah layar bukan ngambang tengah; status bar gelap di layar terang & sebaliknya; masuk "dari luar layar" mulai di luar tepi layar device.
Export sosial: render 2x 60fps, scale turun filter bagus, cek limit platform (X: square paling lega, cap 1920×1200 / 1200×1900), H.264 high CRF18 faststart.

## 10. Workflow
Baca catatan proyek + header art (keputusan di situ hukum); referensi video dipelajari dulu. List yang bisa hidup: subjek, bagian+pivot, item berulang, cahaya, background. Pilih SATU aksi utama + 2–3 idle loop, potong sisanya. Pecah art layer di pivot tanpa ubah tampilan frame 0. Tuning: semua angka token object atas file ("lebih lambat/kecil/kurang" = satu baris). Cek frame 0, frame akhir one-shot, loop nutup tanpa loncat; karakter: checklist hidup + contact sheet tiap frame ke-4 render sendiri. Jalanin typecheck/lint/test proyek. Serah terima kata polos: apa yang gerak, apa sengaja diam, apa belum dilihat di device beneran.

## Terjemahan ke proyek kita
- Upin video: jangan morph gambar 2D antar-pose (teleport/ghost, akar patah v6–v11). Karakter hidup dari layer+pivot: napas, kedip (tutup 110/tahan 40/buka 190ms), pupil glide + lirikan, tilt leher 3–6°, antena/hoodie follow-through delay 60–150ms, tangan tekuk dua segmen, berat geser, bayangan ikut tinggi. Putaran 360 tetap mesh GLB (Finn+Voxa3D); rossark buat idle/akting di sekitarnya biar nggak beku.
- Satu clock deterministik pose(t) per frame 60fps, flow buat akting, track buat kedip/pintu, seeded buat partikel/sparkle, amplitudo kecil, kurva travel/open di atas.
- Referensi (anjing SIT STAY JUDGE, satyaXBT): contact sheet fps penuh + ukur tepi/amplitudo/periode pakai angka sebelum bangun; beat data; bandingkan render berdampingan momen sama; jangan klaim mulus/hidup sebelum contact sheet + angka dicek, dan user cek sendiri.
- Nyambung: motion-lab-video, every-frame-is-code, cinecode-film-in-code, vincentwei-video-craft, finn-blender-3d-upin-rotation, voxa3d-upin-rotation, 60fps-ui-motion.
