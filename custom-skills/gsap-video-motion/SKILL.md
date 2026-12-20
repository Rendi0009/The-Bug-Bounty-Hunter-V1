---
name: gsap-video-motion
description: GSAP (greensock/GSAP) tween timeline stagger easing ScrollTrigger SplitText Flip MorphSVG DrawSVG MotionPath ScrambleText deterministic seek renderAt(t) for smooth 9:16 video and web motion
---

# GSAP — mesin tween/timeline buat video & web (adaptasi greensock/GSAP)

Sumber: github.com/greensock/GSAP, commit 5e6c35f, dicek 15 Des 2026. Ini adaptasi pola parafrase orisinal; kode upstream tidak disalin mentah. Sejak diakuisisi Webflow, GSAP **100% gratis termasuk semua plugin bonus** (SplitText, MorphSVG, ScrollSmoother, dll), juga buat komersial — tidak perlu lagi token registry Club/`.npmrc` berbayar. Lisensinya lisensi standar "no charge" GreenSock (gsap.com/standard-license), **bukan MIT** — baca lisensinya sebelum redistribusi library-nya; memakai buat video/produk sendiri termasuk yang diizinkan. Install resmi: `npm install gsap` atau CDN jsdelivr `gsap@3.15/dist/gsap.min.js` (versi di README saat dicek). Di proyek kita: pin versi di package.json, bundle lokal, jangan muat CDN saat render (render harus offline & identik).

## Inti alatnya
GSAP = manipulator properti berkecepatan tinggi: menganimasikan apa pun yang bisa disentuh JavaScript — CSS, atribut SVG, canvas, objek polos `{x: 0}`, warna, string, WebGL/Three.js. Nol dependensi, framework-agnostic (React/Vue/vanilla sama). Kekuatan utamanya bukan tween satuan, tapi **sequencing**: timeline yang bisa di-seek, dibalik, dipercepat, dan disusun pakai label — persis yang dibutuhkan render video deterministik.

## Tween — satuan gerak
- `gsap.to(target, vars)` dari nilai sekarang ke tujuan; `gsap.from()` dari nilai kasih ke sekarang (masuk); `gsap.fromTo()` dua-duanya eksplisit — paling aman buat render karena tidak bergantung keadaan awal DOM.
- `vars`: `duration`, `delay`, `ease`, `repeat`/`repeatDelay`/`yoyo`, `stagger`, `overwrite`, `onUpdate`/`onComplete`, `immediateRender`.
- Target: selector, elemen, array, atau **objek polos** — tween objek `{angle: 0, value: 0}` lalu `onUpdate` menulis ke Three.js/canvas/teks count-up. Ini jembatan GSAP ke semua renderer kita.
- Properti khusus: `x/y/z`, `xPercent/yPercent`, `scale`, `rotation`, `rotationX/Y` (3D transform CSS), `transformOrigin`, `svgOrigin`, `autoAlpha` (opacity + visibility), `drawSVG`/`morphSVG` (plugin), nilai relatif `"+=100"`, nilai fungsi `(i, target) => ...` per elemen, `keyframes: [...]` rangkaian pose dalam satu tween, `modifiers` buat membungkus nilai tiap tick (wrap putaran, snap grid).
- Jebakan `from()`: di dalam timeline, `from`/`fromTo` default `immediateRender: true` — pose awal langsung diterapkan saat timeline dibuat, bisa menimpa tween sebelumnya yang belum jalan. Kalau scene bertumpuk aneh, set `immediateRender: false` pada from yang bukan pertama.
- `overwrite: "auto"` kalau tween baru harus membunuh properti yang sama dari tween lama (interaksi web); di render terjadwal jangan andalkan overwrite, jadwalkan bersih dari awal.

## Timeline — naskah gerak sebagai data
- `gsap.timeline({defaults: {ease, duration}, paused: true})` lalu `.to()/.from()/.fromTo()` berurutan.
- **Position parameter** (argumen terakhir): angka absolut detik, label `"hook"`, `"hook+=0.2"`, `"<"` (bareng tween sebelumnya), `"<0.15"` (0,15 dtk setelah awal sebelumnya), `">"` (setelah sebelumnya selesai), `"+=0.3"`/`"-=0.2"` relatif akhir timeline. Ini cara menulis beat: headline masuk di label `hook`, panel menyusul `"<0.12"`, checklist per baris stagger.
- `addLabel()`, `addPause()`, `call(fn, params, posisi)` buat cue SFX/teks pada detik persis.
- Kontrol: `play/pause/reverse/restart`, `seek(detik)`, `progress(0–1)`, `timeScale()`, `totalDuration()`. **Buat render: timeline selalu `paused: true`, tiap frame `tl.seek(t)`** — tidak pernah `play()` wall-clock.
- Timeline bersarang: satu timeline per scene, digabung ke master timeline per label. Ubah satu scene tidak menggeser scene lain kalau labelnya tetap.
- `repeat: -1` + `yoyo` buat ambient loop di web; di render hitung total durasi eksplisit, loop tak berujung bikin `totalDuration()` tak hingga dan seek kacau.

## Stagger — banyak elemen, satu perintah
- `stagger: 0.08` jeda antar elemen; bentuk objek: `{each, amount, from: "start|center|end|edges|random|index", grid: [baris, kolom], axis, ease}`.
- Grid stagger buat bento/kartu: gelombang menyebar dari tengah/pojok. `from: "random"` dilarang di render (tidak deterministik) — acak seeded sendiri lalu urutkan array-nya.
- Stagger juga bisa di properti: nilai fungsi per index buat durasi/ease beda tiap elemen.

## Easing — rasa gerak
- Keluarga: `power1–power4` (quad→quint), `sine`, `expo`, `circ`, `back` (overshoot, atur `back.out(1.7)`), `elastic`, `bounce`, `steps(n)`, `none`/linear. Akhiran `.in`, `.out`, `.inOut`.
- Aturan rasa kita: masuk `power3.out`/`expo.out`; keluar `power2.in`; kamera/panel besar `power2.inOut` atau smootherstep custom; aksen lucu `back.out(1.4)`; bounce/elastic cuma buat momen komedi, jangan buat panel bukti (terasa murahan/AI).
- Plugin ease: `CustomEase` (kurva bezier sendiri dari path SVG — bikin kurva tanda tangan sekali, pakai konsisten), `CustomBounce`, `CustomWiggle`, `RoughEase`/`SlowMo`/`ExpoScaleEase` (EasePack). Wiggle/rough buat getar organik terkendali, bukan random per frame.

## Utilitas (`gsap.utils`)
- `clamp`, `mapRange`, `normalize`, `interpolate` (angka/warna/objek), `snap`, `wrap`/`wrapYoyo` (putaran 360 mulus), `pipe` (rantai fungsi), `distribute` (nilai menyebar per index), `toArray`, `selector` (scoped query), `unitize`, `getUnit`, `splitColor`.
- `gsap.utils.random(min, max)` **tidak seeded** — dilarang di jalur render; pakai RNG seeded sendiri (skill motion-lab/every-frame) lalu tween hasilnya.
- `gsap.getProperty(target, prop)`, `gsap.quickTo()`/`quickSetter()` buat nilai yang diubah tiap frame dari luar (mouse follower, scrub manual) tanpa bikin tween baru terus.

## Plugin — katalog & kapan dipakai
Daftarkan sekali: `gsap.registerPlugin(ScrollTrigger, Flip, ...)` sebelum dipakai. Import per plugin (`gsap/ScrollTrigger`) atau `gsap/all`.

### Scroll & gestur (web; di video jadi scrub timeline)
- **ScrollTrigger**: animasi terikat scroll — `trigger`, `start/end` ("top 80%"), `scrub` (ikat progress ke scroll, angka = smoothing detik), `pin`, `snap`, `toggleActions` (play/pause/reverse/reset per arah), `batch` (banyak elemen masuk berkelompok), `containerAnimation` (scroll horizontal di dalam vertikal), `onUpdate(self.progress/direction/velocity)`. `ScrollTrigger.refresh()` sesudah layout/font berubah.
- **ScrollSmoother**: smooth-scroll native + parallax `data-speed`/`data-lag` (butuh ScrollTrigger).
- **ScrollToPlugin**: scroll programatik halus ke posisi/elemen.
- **Observer**: normalisasi wheel/touch/pointer/drag jadi callback arah/velocity — buat swipe scene, scroll-jacking terkendali.
- Terjemahan video: "scroll" kita adalah **waktu narasi** — progress timeline dipetakan dari detik kata Ardi, persis scrub tapi sumbernya playhead, bukan roda mouse.

### Teks
- **SplitText**: pecah teks jadi chars/words/lines (masing-masing elemen) buat stagger reveal per huruf/kata/baris; atur `type`, `charsClass` dll; wajib `revert()` sebelum split ulang/resize. Ini alat headline hook kita: kata raksasa masuk per huruf blur+naik.
- **ScrambleText**: teks acak-decode jadi kata asli — efek "detektif membuka berkas"/terminal; atur charset, kecepatan, reveal delay.
- **TextPlugin**: ketik/ganti string per karakter (typewriter) dengan delimiter.

### Layout & interaksi
- **Flip**: FLIP layout transition — rekam keadaan (`Flip.getState`), ubah DOM/layout, `Flip.from(state)` menganimasikan perpindahannya mulus (grid reorder, kartu membesar jadi modal, klaim-vs-fakta bertukar tempat). `absolute: true`, `nested`, `scale` buat hindari distorsi teks.
- **Draggable** + **InertiaPlugin**: seret dengan batas, snap, lemparan bermomentum/velocity — carousel, kartu swipe, dial putar.
- **GSDevTools**: panel scrub timeline buat debug timing di browser (dev saja, jangan masuk bundle final).

### SVG & jalur
- **DrawSVGPlugin**: gambar garis stroke (`drawSVG: "0% 100%"`) — underline stabilo, rute peta, tanda tangan, diagram alur wallet→kontrak.
- **MorphSVGPlugin**: morph satu path SVG ke path lain (ikon berubah bentuk, logo cair) — jumlah titik tidak harus sama.
- **MotionPathPlugin** (+ MotionPathHelper dev): elemen mengikuti path SVG/kurva dengan `align`, `autoRotate`, start/end sebagian jalur — titik data mengalir, kamera mengikuti rute.
- **Physics2DPlugin/PhysicsPropsPlugin**: lemparan gravitasi/gesekan/velocity buat partikel & confetti fisik.

### Lainnya
- **PixiPlugin/EaselPlugin**: properti PixiJS/CreateJS. **AttrPlugin/CSSPlugin** sudah inti. **CustomEase** dkk di atas.

## Konteks, responsif, React
- `gsap.context(() => {...}, scopeEl)` mengumpulkan semua animasi di dalamnya; `ctx.revert()` membersihkan total (wajib di React/SPA biar tidak dobel saat remount). Paket `@gsap/react` menyediakan `useGSAP()` pengganti useEffect dengan cleanup otomatis.
- `gsap.matchMedia()`: animasi beda per breakpoint + `prefers-reduced-motion` — hormati reduced-motion di web; di video tidak relevan tapi jangan jadikan alasan gerak berlebihan.
- SSR: GSAP menyentuh window — jalankan hanya di client/effect, jangan di render server.

## Render video deterministik (jalur kita)
1. Bangun master timeline `paused: true`, semua scene per label, durasi total = durasi narasi.
2. Matikan sumber waktu dinding: jangan `play()`, jangan CSS transition/animation di elemen yang sama, jangan `setTimeout` buat beat. `gsap.ticker.lagSmoothing(0)` supaya tidak ada lompatan kompensasi lag.
3. Per frame: `renderAt(t)` → `tl.seek(t)` → gambar canvas/screenshot headless → frame PNG → ffmpeg. Seek ke detik yang sama harus menghasilkan gambar identik; kalau tidak, ada random/wall-clock yang bocor.
4. Motion blur: sample `tl.seek(t - dt/2)`, `t`, `t + dt/2` lalu rata-ratakan — timeline yang bisa di-seek membuat ini gratis.
5. Font & gambar dimuat penuh sebelum frame pertama (SplitText/Flip mengukur layout; font telat = teks loncat).
6. Sinkron narasi: label timeline = beat kata Ardi; cue SFX pakai `call()` di posisi label, bukan timer.
7. Verifikasi: contact sheet 1 frame/0,5 dtk + cek jerk antarframe sebelum klaim mulus (pelajaran Upin v6–v12); poster diam bukan bukti gerak.

## Resep scene Detektif 777 / Web3 (720×1280)
- **Hook 0–2 dtk**: SplitText headline per kata, `yPercent: 110 → 0` + blur, stagger 0,06, `expo.out`; Upin half-body hadap audiens masuk `back.out(1.4)` tanpa laptop.
- **Bab**: label kecil kapital ScrambleText decode sekali, garis DrawSVG menyapu, panel modern naik stagger grid.
- **Bukti/data**: angka count-up tween objek `{v:0}` + `snap: 1` + format ribuan; bar tumbuh `scaleX` origin kiri; titik MotionPath mengalir antar node.
- **Klaim vs fakta**: dua kartu Flip bertukar posisi/ukuran, yang salah meredup `autoAlpha`, cap/stempel jatuh `power4.in` + squash.
- **Checklist**: baris masuk `sequence` stagger 0,12 nempel kata narasi, centang DrawSVG digambar per baris.
- **Peringatan**: panel shake kecil pakai keyframes x ±6 cepat lalu diam (satu kali, bukan loop), warna aksen berubah interpolate.
- **CTA/outro**: tombol pill shimmer (gradient position tween), marquee `xPercent` wrap modifiers loop linear, logo/@ItemUpin25 settle `power3.out`, tahan baca ≥0,8 dtk.
- Aturan tetap: 1 efek hero + 1 efek teks + 1 aksen per scene; isi Web3/crypto/AI umum, bukan bounty doang; hashtag sesuai topik.

## Putaran Upin — batas jujur GSAP
GSAP **tidak** memperbaiki morph gambar 2D (akar patah v6–v11). Perannya: menganimasikan objek `{angle}` dengan easing/ramp halus lalu `onUpdate` menulis `mesh.rotation.y = angle` ke model GLB Upin di Three.js (skill Finn + Voxa3D), plus mengatur kamera/rim-light/caption dalam timeline yang sama. Yang muter tetap mesh 3D beneran; GSAP cuma jam & kurvanya.

## Performa & jebakan
- Animasikan `transform`/`opacity` (x, y, scale, rotation, autoAlpha); hindari width/height/top/left (layout thrash). `force3D` seperlunya, `will-change` jangan disebar ke semua elemen.
- `clearProps` sesudah animasi selesai di web biar style inline tidak mengunci layout responsif.
- ScrollTrigger: pin menambah spacer — hitung `pinSpacing`; refresh sesudah gambar/font termuat; jangan bikin ScrollTrigger di dalam tween yang menggerakkan trigger-nya sendiri.
- SplitText pada teks panjang = ratusan elemen; pecah per kata/baris dulu, per huruf hanya headline pendek.
- Tween menumpuk pada properti sama tanpa overwrite = rebutan; jadwalkan di timeline, jangan tembak tween lepas dari banyak tempat.
- Nilai fungsi & modifiers jalan tiap tick — jaga murah, tanpa baca layout (`offsetWidth`) di dalamnya.

## Keamanan / free-only
Library resmi GreenSock, nol dependensi, tanpa kredensial/akun. Yang disimpan adaptasi pola; kalau install, vet `package.json`, pin versi, bundle lokal. GSDevTools/MotionPathHelper hanya dev. Tidak ada bagian berbayar lagi — kalau ada tutorial lama menyuruh token Club, itu usang, abaikan.
