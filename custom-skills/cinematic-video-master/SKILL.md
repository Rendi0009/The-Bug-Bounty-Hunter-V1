---
name: cinematic-video-master
description: Cinematic AI video workflow (paraphrase adaptation of tianlaiyinge/cinematic-video-master V2.4, MIT, base masonmosen/muse-video-prompt-skill) — six-part prompt template, ultra-realistic portrait / landscape-aerial / camera-storyboard / life-documentary modules, multi-segment stitching, frame-by-frame acceptance. Use for cinematic trailer, portrait, landscape, storyboard, and slice-of-life video prompts. Confirm before generating; no paid API, no face-lock promise.
---

# Cinematic Video Master — adaptasi parafrase

Disimpan 2026-12-17 dari https://github.com/tianlaiyinge/cinematic-video-master
(V2.4, MIT;底本 masonmosen/muse-video-prompt-skill, MIT, Mason Mosen —
skill底本 itu sudah ada terpisah sebagai `muse-video-prompt-skill`).
Vetting: repo pure-text, 14 file Markdown + LICENSE + .gitignore, tanpa
script/dependency/external service. Grep red-flag (curl/wget/api-key/
token/password/exfil/webhook/eval/base64/jailbreak) bersih — kemunculan
"付费 API" justru larangan memanggil API berbayar tanpa konfirmasi.
Tidak ada script diinstall/dijalankan, tidak ada file upstream disalin;
isi di bawah parafrase + penyesuaian lokal.

Guardrail lokal (menang atas upstream):
- Muse Video saat ini region-blocked untuk akun Cartiman: skill ini
  dipakai untuk menyiapkan prompt/storyboard/render package, BUKAN alasan
  retry/bypass/VPN. Generate hanya kalau tool-nya memang terbuka.
- Free-only: jangan panggil API video berbayar / habiskan kredit tanpa
  keputusan user. Konfirmasi dulu sebelum generate; jangan auto-regenerate
  hasil yang kurang bagus.
- Jangan timpa/hapus referensi asli atau hasil yang sudah diserahkan;
  versi baru = file baru. Nama file referensi ASCII, cek file ada dulu.
- Jujur soal batas model: tidak ada janji face-lock, tidak ada janji
 运镜 presisi, seed tidak terkontrol, durasi per klip ~10 detik (lebih
  panjang =分段拼接). Frame diam bukan bukti gerakan/audio/lip-sync
  bagus — tandai yang belum terverifikasi, serahkan ke user untuk cek.
- Untuk Detektif 777: Upin pakai referensi resmi, explainer jangan
  muter, tangan utuh, lip-sync dicek frame-by-frame (lihat skill
  video-contoh-user-playbook + creator detail). Skill ini untuk sisi
  sinematik/trailer/portrait/landscape, bukan pengganti gaya explainer.

## Inti workflow

1. **Keputusan dulu, prompt kemudian.** Tentukan modul utama dari tujuan
   user (portrait / landscape / camera-storyboard / life documentary);
   modul lain jadi pendukung, aturan kamera modul utama yang menang,
   skor验收 tiap modul tidak dicampur.
2. **Tulis prompt enam bagian** (template di bawah), tunjukkan ke user,
   prompt final dipakai apa adanya — jangan diam-diam ditulis ulang.
3. **Generate per klip** (~10 detik). Rute text-to-video vs
   image-to-video diputuskan per modul: tuntutan konsistensi/estetika
   tinggi → sarankan image-to-video dari referensi yang sudah lolos cek.
4. **Film panjang =分段.** Pecah per beat, tiap segmen prompt sendiri
   (2–3 shot saja, jangan tulis seluruh film di tiap segmen), deskripsi
   karakter diulang verbatim antar-segmen (parafrase = pemicu ganti
   wajah nomor satu), sambung pakai continuation id segmen sebelumnya
   kalau tool mendukung, lalu stitch; simpan file per segmen + hasil
   gabungan. "Sebisa mungkin konsisten", bukan jaminan.
5. **Verifikasi frame.** Sampling adaptif di sekitar 0/20/40/60/80/95%
   durasi terukur + frame tambahan di titik perubahan. Laporkan mana
   yang masuk prompt, mana yang meleset, dugaan sebabnya; audio,
   lip-sync, kelancaran gerakan =待验收 sampai benar-benar dicek.
6. **Catat pelajaran.** Eksperimen formal diarsipkan (prompt, hasil,
   deviasi, pelajaran); bedakan observasi vs opini vs hipotesis.
   Masalah yang sama dua kali tidak membaik → evaluasi ulang rute
   teknis, jangan asal generate lagi.

## Template prompt enam bagian

```
[durasi/aspect] [satu kalimat adegan]
Karakter: umur / gender / ciri wajah / pakaian / rambut (warna+model persis)
Setting: lokasi / waktu / cahaya / atmosfer
Beat (timeline dalam 10 detik): 0–2s … 2–5s … dst
Bahasa kamera: posisi / gerakan / shot size / handheld-atau-stabil / gerakan terlarang
Suara: ambience / foley / dialog (bahasa+aksen sesuai permintaan; hapus kalau tanpa dialog)
Referensi: bagian mana saja yang dirujuk (wajah/pakaian/setting)
Batasan: daftar larangan eksplisit (deformasi, tembus objek, over-smoothing, dst)
```

Disiplin: timeline ditulis per 10 detik, jangan sumbu 15/30 detik
(model akan memampatkan). Daftar larangan lebih baik kebanyakan;
kegagalan sebelumnya (tangan rusak, orang yang harusnya off-camera
muncul, kulit plastik) ditulis eksplisit. Varian POV ketat: nyatakan
sebagai paragraf kuat tersendiri bahwa kamera = mata lawan main dan
orang itu tidak pernah masuk frame (maksimal tangan/lengan di tepi).
Varian talking-head: tatapan ke kamera + nyatakan bukan selfie, tidak
ada kamera/HP terlihat, dialog dalam tanda kutip + nada + lip-sync.

## Modul 1 — Ultra-realistic portrait

- Level performa (kompleksitas+risiko, BUKAN level kualitas):
  L1 kontrol ketat (statis, kedip+napas saja), L2 natural (default
  harian: micro-expression wajar), L3 sinematik (cerita/emosi berubah).
  Gerakan yang user minta eksplisit tidak boleh dibatalkan demi risiko.
- Kulit: tiga mode — Clean (default karakter AI: bersih, cerah, pori
  halus realistis), Natural (pori+variasi warna dipertahankan), Luxury
  Beauty (fashion editorial). Garis keras semua mode: tanpa kulit
  plastik/lilin, tanpa over-smoothing, tanpa sharpening buatan.
  Referensi orang asli: ciri identitas (tahi lalat, bekas luka, warna
  kulit) tidak diubah/dihapus tanpa izin eksplisit, dan tidak dinilai
  gagal hanya karena tidak sesuai estetika Clean. Prompt referensi
  dan prompt video ditulis terpisah. Referensi yang kulitnya sudah
  rusak jangan langsung masuk generate — perbaiki dulu (file baru).
- Emosi realistis: beri motivasi (situasi / objek perhatian / ingatan /
  relasi), jangan perintahkan ekspresi langsung. Intensitas terkendali
  ≠ datar. Emosi punya siklus: muncul → berkembang → puncak → reda →
  sisa rasa. Kulit konsisten sepanjang klip (tidak muncul noda baru
  saat senyum/bergerak). POV orang pertama ketat harus dinyatakan.
- Bahasa performa positif ala sutradara (natural, believable,
  micro-expression organik) lebih baik daripada daftar larangan otot
  wajah; larangan spesifik hanya kalau adegan memang butuh.
- Fotografi: jangan pakai label 720p/4K/8K sebagai jaminan realisme,
  jangan default film grain/halo, depth of field dipilih demi fitur
  wajah penting tetap tajam, bukan mekanis f/1.8.
- Cek kelengkapan prompt sebelum generate: semua permintaan user
  masuk? level performa cocok dengan aksi? referensi = satu-satunya
  acuan wajah? POV/kamera/kulit/emosi/audio sudah dinyatakan seperlunya?
  Perbaiki prompt dulu kalau ada yang bolong; jangan tumpuk semua
  aturan modul ke tiap prompt.

## Modul 2 — Cinematic landscape & aerial

- Level: L1 dokumenter realistis, L2 estetika sinematik (default),
  L3 epik visual. Level = strategi kreatif, bukan klaim performa model.
- Keputusan awal: lokasi asli vs fiksi artistik, text vs image,
  darat vs aerial, subjek utama, waktu/cuaca/cahaya, satu trayektori
  kamera utama, risiko gerakan, kesesuaian aspect referensi.
- Satu klip 10 detik = satu gerakan kamera utama. Risiko: statis +
  gerak alam = rendah; push-in/pull-out/geser/naik perlahan = sedang;
  orbit + gerakan majemuk = tinggi.
- Referensi aspect harus sama dengan target; kalau beda, crop dulu
  dan konfirmasi komposisi (file baru), jangan serahkan crop ke model.
- Prompt gerakan: deskripsi fisik singkat, jelas, tidak bertabrakan;
  gerakan disebut sekali di bagian kamera.
- Tolak rasa game/plastik, saturasi+sharpening berlebihan, HDR palsu,
  efek murahan. Detail geografi tak terverifikasi jangan diklaim fakta;
  lanskap AI bukan bukti rekonstruksi lokasi asli.
-验收: keindahan visual dan kepatuhan instruksi dinilai terpisah;
  frame diam tidak bisa membuktikan trayektori 3D sebenarnya.

## Modul 3 — Camera & storyboard

- 7 shot size (extreme wide → extreme close-up), satu shot size utama
  per klip. 13 jenis gerakan: statis, push, pull, lateral, tracking,
  pan, tilt, crane naik/turun, orbit, zoom optik, rack focus, POV,
  aerial. Bedakan gerakan fisik kamera vs zoom optik vs perubahan
  fokus vs sudut pandang — jangan dicampur istilahnya (push ≠ "zoom in").
- Camera Decision Engine: tujuan+tema → satu/multi shot → subjek →
  emosi → shot size → angle → gerakan → risiko → rute text/image →
  aspect referensi → durasi+kelayakan → kriteria验收 + rute cadangan.
- Narasi: establishing / subject / emotion / detail / reaction /
  closing shot; komposisi rule-of-thirds, simetri, leading line,
  negative space, foreground-midground-background dipilih sesuai fungsi.
  Multi-shot jaga 180° axis, eyeline match, arah gerak konsisten,
  kesinambungan aksi/cahaya/warna.
- Storyboard film panjang (30/60/90/180 detik/custom): pecah menurut
  struktur cerita, bukan durasi seragam; tiap shot dicatat lengkap
  (tujuan, subjek, shot size, angle, gerakan, durasi generate vs
  durasi pakai di edit, transisi, audio, referensi, risiko, dst —
  upstream memakai 15 field). Selesaikan storyboard, konfirmasi,
  baru generate satu-satu; jangan batch bakar kuota.
- Continuity Bible lintas shot: wajah, rambut, pakaian, properti,
  lingkungan, waktu, cuaca, arah cahaya, palet warna, arah ruang,
  aksi kunci. Frame akhir shot sebelumnya bisa jadi referensi shot
  berikutnya, tapi waspada identity drift + penurunan kualitas +
  error menumpuk. Tidak ada janji konsistensi mutlak.
- Musik/edit: BPM/beat hanya dilaporkan kalau benar-benar terukur
  dari audio; selain itu tandai estimasi/pemberian user. Output
  berupa urutan shot + timeline edit + saran transisi, bukan klaim
  sudah mengedit di aplikasi tertentu.

## Modul 4 — Life documentary

- Enam mode, pilih satu: POV pasangan, keseharian jalanan/pasar,
  kehangatan keluarga, ingatan era, vlog harian, kisah orang biasa.
  Klip pendek = satu peristiwa hidup inti, jangan tumpuk aksi rumit.
- Keputusan awal: tokoh utama, aksi inti, lingkungan, target emosi,
  sebab-akibat peristiwa → rute teknis, cara motret, aspect.
- Perilaku natural + interaksi fisik yang diawasi: gaya jalan,
  interaksi banyak orang, kontak tangan, makanan, uap, air mengalir.
  Performa default L2; performa dan kamera diputuskan terpisah.
- Kejujuran lingkungan: bedakan fakta sejarah / inferensi wajar /
  rekonstruksi artistik; cek anakronisme era (HP, mobil modern, layar
  LED di adegan lama = gagal). Jangan klaim rekonstruksi persis
  tanpa verifikasi.
- Gaya motret: HP candid, POV, home video, observasional; goyangan
  tangan ringan + eksposur berubah wajar boleh, cacat kualitas parah
  jangan sengaja dibuat. Era 1990-an home video: 4:3 + tekstur
  videotape analog halus; jangan default semua nostalgia = kuning,
  goresan, grain film, buram.
- Kulit semua tokoh default Clean, usia tetap masuk akal (orang tua
  jangan dimudakan). Audio default ambience asli tanpa BGM kecuali
  user minta; kemampuan audio model belum terverifikasi = jangan janji.
-验收 tiga jalur terpisah: frame, gerakan kontinu, audio.

## Status validasi upstream (jujur, per 2026-12-03)

Jangan kutip sebagai jaminan: portrait L2 + Clean Skin baru validasi
awal (Natural/Luxury belum diuji, kedip natural kadang jadi mata
tertutup 1–1,5 detik — batas model belum teratasi); landscape dua
eksperimen formal gagal mencapai push-in heading-tetap yang presisi;
camera/storyboard belum validasi formal; life documentary satu kasus
awal dinilai user 95/100, mode lain + audio belum teruji. Sampel
tunggal bukan aturan umum.

## Kapan dipakai

Trailer sinematik (mis. paket Anak Krakatau yang menunggu Muse Video
terbuka), portrait realistis, landscape/aerial, perencanaan
storyboard multi-shot, adegan slice-of-life. Untuk explainer Upin /
Kasus Shorts tetap pakai gaya Detektif 777 yang sudah ditetapkan;
skill ini melengkapi sisi kamera/emosi/验收-nya.
