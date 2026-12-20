---
name: anatomy-isometric-explainer
description: Anatomy isometric explainer — jelaskan konsep teknis dengan mengarang objek fisik isometrik interaktif (SVG/WebGL/3D) yang cara kerjanya adalah konsepnya. Parafrase wheresryan22/anatomy (MIT), vetted 2026-12-18, installer tidak dijalankan.
---

# Anatomy — konsep jadi mesin isometrik

Sumber pola: github.com/wheresryan22/anatomy, MIT, Node 20.10+, tanpa API key/dependensi npm. Beda dari dsrx-anime-anatomy (otot manusia): ini mesin/instrumen karangan buat konsep abstrak.

## Alur
1. **Angka nyata dulu**: kumpulkan parameter asli konsep (ukuran, rate, ambang, hitungan). Angka salah = diagram bohong.
2. **Karang objeknya**: petakan konsep ke benda fisik; operasi benda itu *adalah* prinsipnya (mis. cache = kunci pin-tumbler yang cuma muter kalau semua pin cocok), bukan kotak-panah flowchart.
3. **Bangun dari banyak part kecil**: puluhan part solid isometrik, shading empat nada, digambar belakang-ke-depan (painter's order), satu kamera isometrik konsisten.
4. **Bingkai kartu**: judul, hint interaksi, readout live yang berubah saat pointer/keyboard menggerakkan figure; gerakan tenang, easing.
5. **Verifikasi seperti kritikus**: zoom tiap sambungan/joint, cek part melayang/tembus, readout cocok model.

## Tiga bentuk output
- **SVG murni** (inti): HTML standalone, satu .svg, atau komponen React/Next.
- **SVG + WebGL**: buat yang garis tak bisa gambar — api, air, asap, glow — shader di canvas di antara SVG belakang/depan, kamera sama.
- **3D (beta)**: part yang benar-benar berputar; lambat dibuat, jangan janji cepat.

## Batas jujur
- Bukan library chart: tak ada sumbu/kurva data. Cuma mesin, instrumen, alat, furnitur — bukan orang, bukan peta presisi.
- Minta konsep + angka nyata, bukan cara menggambar. Buat Detektif 777: cocok buat panel explainer Web3/bug (mis. approval = keran tanpa batas, scope = pagar) sebagai aset visual; subtitle/hook tetap aturan episode kita.
- Installer upstream (`npx skills add`) tidak dijalankan; kalau mau pakai kit-nya, vet ulang + izin user, kerja di folder proyek.
