---
name: impeccable-design-vocabulary
description: "Impeccable (pbakaus/impeccable) — kosakata desain anti-AI-slop buat agen: 24 perintah steer/review/finish (bolder, quieter, critique, audit, polish, harden…), mode Persuade/Operate/Read/Experience, PRODUCT.md + DESIGN.md, craft floor, detektor slop 63 aturan. Buat landing/Space/dashboard/frame video Detektif 777 biar tidak generik. Adaptasi pola; installer/hook/binary upstream TIDAK dijalankan."
---

# Impeccable — kosakata desain anti-slop (adaptasi)

## Sumber & vet (15 Des 2026)
- Repo https://github.com/pbakaus/impeccable, Apache-2.0, commit a328db6, skill v4.13.8, turunan skill frontend-design Anthropic. Clone sumber teks di `~/workspace/skill-sources/impeccable/` buat update. Repo bahkan menyediakan build khusus Muse di `workspace/custom-skills/impeccable` (skill + reference + scripts).
- **Execution-risk: yang disimpan adaptasi pola parafrase orisinal ini saja.** `npx impeccable install`, engine binary (diunduh ke `~/.impeccable/bin/`), design hook, live mode, dan script upstream TIDAK dijalankan/disalin mentah. Alasan konkret dari README-nya sendiri: hook jalan di luar approval model dan edit pertama bisa mengunduh engine; live mode menyuntik overlay ke dev server dan bisa menjalankan script validasi dari `package.json` repo asing; skill mengambil katalog arah visual dari impeccable.style + telemetri anonim (bisa dimatikan: `IMPECCABLE_OFFLINE=1`, `DO_NOT_TRACK=1`). Semua itu butuh izin user eksplisit dulu — pola desainnya tidak butuh itu.
- Free-only: inti gratis tanpa akun/API key; tidak ada jalur berbayar yang disentuh.
- Recheck 17 Des 2026 (user kirim ulang repo): HEAD 4006cae, Apache-2.0, ~127rb star; README masih 24 perintah + detektor 63 aturan yang sama, commit terbaru seputar hardening detektor/ekstensi/redaksi secret — tidak ada pola desain baru yang perlu ditambah, skill ini tetap versi tersimpannya, tidak diduplikat. Installer/hook/binary/live mode tetap tidak dijalankan.

## Ide inti
Masalahnya bukan model tidak bisa desain, tapi tidak punya kata yang presisi: "bikin lebih pop" = agen menebak. Impeccable memberi **satu perintah = satu playbook = satu target sempit**. Target sempit (satu section/komponen) hasilnya lebih bagus daripada satu halaman sekilas. Paling kuat di antarmuka yang sudah ada: tunjuk, kritik, iterasi.

Tanda AI-slop yang diburu: Inter buat semua, gradasi ungu-ke-biru, kartu di dalam kartu, teks abu di atas latar berwarna, tile ikon kotak membulat di atas tiap heading, cream + serif tipis + aksen italic + tombol pill sebagai default "selera aman".

## Konteks dulu: PRODUCT.md + DESIGN.md
- `init` sekali per proyek: baca kode, tanya hanya yang tidak bisa disimpulkan (buat siapa, harus bisa apa, batasannya), tulis `PRODUCT.md`. Semua perintah sesudahnya membacanya.
- `document`: tangkap sistem visual yang sudah ada ke `DESIGN.md` biar perubahan tetap on-brand.
- **Brief menang.** Estetika/era/material/font/palet yang dikunci user mengalahkan peringatan pola jenuh. Mengalihkan brief jelas ke selera sendiri = gagal.
- **Refinement menjaga; redesign mengganti.** Refinement mempertahankan identitas, perilaku, copy, dan semua di luar scope; tanya sebelum mengganti copy faktual/menambah klaim. Redesign menjaga kebenaran produk, konten, fungsi, affordance native, batasan — tampilan lama jadi bukti + anti-referensi, dunia visual baru dipilih utuh, jangan setengah-setengah memoles tampilan yang dibuang.

## Empat mode (pilih dari permukaannya, bukan produknya)
- **Persuade** — pengunjung memutuskan & bertindak (landing, marketing, pricing): komitmen penuh, imagery beneran kalau brief butuh.
- **Operate** — pengunjung menyelesaikan tugas (app, dashboard, tool): keterpindaian, konsistensi, adegan pakai nyata; ambisi = presisi + restraint, pola yang sudah dikenal pengunjung berhak tinggal.
- **Read** — pengunjung memahami (docs, artikel): struktur buat pemahaman dulu.
- **Experience** — pengunjung di dalam karyanya (portofolio, galeri, showcase): artefak memimpin, chrome mundur.

## Peta 24 perintah
- **Steer:** `bolder` perkuat desain aman · `quieter` redam yang berisik · `distill` buang yang tidak perlu · `colorize` beri warna ke UI abu · `typeset` perbaiki font/hierarki/ukuran · `layout` perbaiki spasi & ritme · `animate` transisi + feedback interaksi · `delight` beri kepribadian · `overdrive` shader/spring/scroll-driven.
- **Review:** `critique` review UX berskor heuristik + urutan perbaiki-dulu · `audit` laporan teknis a11y/performa/tema/responsive, temuan P0 (blocking) → P3 (polish).
- **Finish:** `polish` pass terakhir sebelum rilis · `harden` error/i18n/overflow/edge case · `clarify` tulis ulang copy membingungkan · `adapt` ukuran layar & perangkat · `optimize` loading/rendering · `onboard` first-run & empty state.
- **Iterate live:** `live` pilih elemen di browser, putar varian di tempat · `generate` varian elemen bernama tanpa pilih manual. (Di kita: varian still dulu, user pilih — pola yang sama tanpa overlay.)
- **Plan & set up:** `shape` rencanakan UX sebelum kode · `init` PRODUCT.md · `document` DESIGN.md · `extract` tarik pola berulang jadi design system. (`craft` alias usang buat build biasa.)
- `pin` menjadikan perintah sering-pakai shortcut sendiri. Tanpa argumen = tampilkan menu, jangan auto-jalan.

## Craft floor — cek sebelum bilang jadi
Verifikasi dengan **melihat render** di ukuran rilisnya, batch: perbaiki semua yang satu tatapan tunjukkan sebelum menatap lagi.
- Kontras: body/placeholder ≥4,5:1, teks besar ≥3:1; di permukaan berwarna, teks sekunder ditint dari hue itu — jangan abu.
- Kedalaman: bayangan punya offset + blur lembut; halo berwarna zero-offset itu dekorasi.
- Spasi: grup rapat, pemisah lega, ruang di atas heading > di bawahnya; cek nilai terhitung.
- Tipe: measure body 65–75ch, display maks 6rem, tracking lantai −0,04em, heading seimbang, langkah skala/bobot jelas; copy asli di tiap breakpoint, overflow diperbaiki.
- Gerak: satu momen terarang, bukan efek berserak/fade section identik; ease-out eksponensial dari default terlihat; boleh lewat transform/opacity (blur, backdrop-filter, clip-path, mask, shadow) kalau mulus.
- State: hover, disabled, loading, error, empty, konten asli, kontrol bekerja, responsive, fokus keyboard.
- Permukaan browser: seleksi teks, caret, scrollbar, focus ring, offset underline, angka tabular dari palet — bukan default browser.
- Copy: bahasa produk sendiri; kontrol menamai aksinya; error menamai masalah + pemulihan.
- Cakupan: tiap syarat brief ada dan ketemu dalam hitungan detik.

## Tolak (default kategori, brief bisa menebusnya kecuali ban)
- Grid kartu ikon+heading+teks seukuran sebagai struktur halaman; kartu bersarang selalu salah.
- Template hero-metric: angka besar, label kecil, statistik pendukung, aksen.
- Kicker/eyebrow di atas heading (**ban**, hapus labelnya) dan nomor section 01/02/03 kecuali urutan membawa info.
- Modal buat tugas yang tidak butuh interupsi/fokus terlindungi.
- Teks gradasi (pakai bobot/ukuran), glass+blur sebagai dekorasi, bar di satu sisi kotak membulat (pakai border penuh/tint/ikon), hard offset shadow di luar dunia neobrutalist beneran, sparkline/ring/rounded-rect bayangan-lembut menggantikan konten, monospace sebagai kostum "teknis", font display sistem (Impact/Arial Black) sebagai suara dunia sendiri, glyph unicode/emoji menggantikan ikon (gambar SVG satu stroke konsisten), mask geometris meniru kontur foto organik (turunkan alpha matte / aset cut-out), terang/gelap dipilih dari kategori bukan adegan pakai fisik (siapa, di mana, cahaya sekitar).
- Simbol bermuatan sebagai ornamen (**ban**): lambang militerisme/supremasi/kebencian; dokumentasi faktual tetap apa adanya.
- Lantai ini memegang mekanik, bukan arah: semua cek hijau → habiskan halaman buat dunia yang dikomit; ragu antara refined vs committed → commit.

## Detektor slop (konsepnya; CLI-nya tidak dijalankan)
63 aturan deterministik tanpa LLM/API key menandai tell di atas + masalah kualitas (padding sempit, heading loncat). Tiga jalur upstream: hook di agen (paling banyak menangkap), CLI/CI (`detect src/`, URL ter-render buat aturan kontras/teks kecil, `--json/--sarif/--github`, exit 2 = temuan, 1 = target gagal dipindai dan tidak boleh terbaca bersih), ekstensi Chrome overlay. Ignore per nilai/file wajib beralasan, dan ignore basi yang tidak lagi menaungi temuan harus gagal CI — waiver tidak boleh diam-diam menelan temuan berikutnya. Buat kita: jalankan daftar tell-nya manual sebagai checklist critique sebelum rilis; kalau user suatu hari mengizinkan CLI-nya, itu keputusan terpisah.

## Terjemahan ke proyek kita
- **Space/landing/dashboard:** tentukan mode dulu (Persuade vs Operate), tulis brief produk + dunia visual singkat sebelum bangun, satu perintah satu target saat iterasi ("bolder kartu pricing", bukan "bikin bagus"), critique berskor + audit P0–P3 sebelum bilang jadi. Pasangan: `anthropic-frontend-design` (arah berani), `ui-ux-pro-max` (data palet/font/UX), `awwwards-design-patterns` (referensi), skill ini yang memberi kosakata perintah + lantai kualitasnya.
- **Frame video Detektif 777/Web3:** perlakukan frame hero sebagai permukaan Persuade — satu gambar/dunia memimpin (Upin marun), bukan cream-serif-pill generik; tolak kicker di atas heading, kartu bersarang, teks gradasi; critique frame di ukuran rilis 720×1280 dengan contact sheet, batch perbaikan per tatapan. Putaran Upin tetap mesh GLB (Finn+Voxa3D), bukan urusan skill ini.
- **Native:** platform ios/android/adaptive di PRODUCT.md mengganti konvensi web dengan HIG/Material 3; detektor/live/hook tetap web-only.
- Selera user tetap di atas: modern, natural, tidak kelihatan AI banget; brief yang dikunci user menang atas semua peringatan pola di sini.
