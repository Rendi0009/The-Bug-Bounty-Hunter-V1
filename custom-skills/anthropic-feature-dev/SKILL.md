---
name: anthropic-feature-dev
description: "Feature dev Anthropic: workflow 7 fase bangun fitur — discovery, eksplorasi codebase, klarifikasi, arsitektur, implementasi, quality review. Adaptasi: klarifikasi seperlunya saja, kerjaan rutin yang sudah diizinkan langsung jalan."
---

# Feature Dev (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/feature-dev`, Apache-2.0, command `/feature-dev` + agents eksplorasi/arsitektur/review.
- Filosofi: pahami codebase sebelum ubah, klarifikasi requirement ambigu, desain dulu, review kualitas sesudah bangun. 7 fase dari discovery sampai quality review.

## Adaptasi kita (mengoverride upstream)
- Upstream banyak bertanya; aturan user kita: jangan nanya-nanya untuk kerjaan rutin/gratis yang sudah diizinkan — putuskan detail kecil sendiri, tanya hanya uang/akun baru/verifikasi/keputusan yang cuma user bisa ambil.
- Fase yang dipertahankan: eksplorasi codebase dulu, desain singkat, implementasi, verifikasi hasil (tes/frame/read-back), laporkan.
- Buat fitur di repo orang/bounty: hanya dalam scope & izin program.

## Yang kepakai
- Urutan explore → design → build → verify buat tool/video pipeline kita, tanpa lompat langsung ngoding.
