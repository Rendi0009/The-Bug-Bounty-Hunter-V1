---
name: pptx-deck
description: PPTX deck — buat/edit/baca presentasi .pptx/.potx (pptxgenjs, template, layout, chart native, speaker notes, validasi). Parafrase anthropics/skills pptx (Apache-2.0), vetted 2026-12-18, script upstream tidak dijalankan.
---

# PPTX — deck yang bisa diedit, bukan gambar slide

Sumber pola: anthropics/skills `skills/pptx`, Apache-2.0. Di Muse, artifact deck tetap jalur utama; skill ini buat file .pptx yang memang diminta/diberi.

## Pilih jalur
- **Buat baru**: script pptxgenjs, deck terstruktur (theme+layout+section) kecuali diminta throwaway cepat.
- **Edit/template**: unpack (pptx = ZIP XML) → edit `ppt/slides/slideN.xml` → zip dari dalam folder. Kerja struktural (tambah/hapus/urutan) dulu, baru isi; jangan salin file slide manual (registrasi paketnya banyak).
- **Baca**: ekstrak teks per slide + notes; grid thumbnail buat milih layout template.

## Jebakan pptxgenjs (yang merusak file diam-diam)
- Set layout sebelum slide: default 16:9 itu 10×5.625 inci, bukan 13.3. Koordinat lewat tepi tidak di-clamp.
- Warna hex tanpa `#`, jangan 8 digit; transparansi pakai opsi terpisah. Shadow offset negatif = korup; pakai angle.
- Objek opsi dimutasi in-place — jangan berbagi satu objek shadow/options ke banyak panggilan.
- Bullet pakai opsi, bukan karakter • literal. `charSpacing` bukan letterSpacing. Satu instance per file output.
- Chart tetap native (`addChart`), bukan gambar, kecuali tipe yang PowerPoint tak punya. Label stacked bar jangan `outEnd`.
- Teks bebas butuh textbox eksplisit + margin 0 kalau harus sejajar bentuk; notes lewat addNotes, bukan kotak teks.
- Theme: definisikan warna/font dulu, layout per kerangka slide, isi placeholder by name; footer/logo/nomor di layout, bukan per slide. Layout ≠ master.
- Judul/company dengan `&` harus di-escape XML.

## Validasi & QA
- Setelah tulis: validasi skema/relasi/chart; deck dari template dibaseline ke template aslinya biar error bawaan template tak terbaca sebagai error kita.
- Render slide jadi gambar, lihat sendiri: overlap, teks kepotong, slot template kosong (hapus grupnya sekalian, bukan teksnya saja), layout bervariasi jangan semua judul+bullet.
- python-pptx: ganti `run.text` bukan `text_frame.text` (format runtuh); tak bisa duplikat slide/SVG template.
