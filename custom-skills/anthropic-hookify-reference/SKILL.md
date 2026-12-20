---
name: anthropic-hookify-reference
description: "Hookify Anthropic (reference): bikin hook dari pola percakapan/instruksi eksplisit, rule markdown + regex, enable/disable tanpa restart. Hook = otomasi yang jalan sendiri; pasang hanya atas instruksi eksplisit."
---

# Hookify (adaptasi anthropics/claude-plugins-official, reference)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/hookify`, Apache-2.0, agents/commands/hooks/core/matchers/utils.
- Bikin custom hook tanpa edit hooks.json rumit: file markdown `.claude/hookify.<nama>.local.md` berisi frontmatter (name/enabled/event/pattern) + pesan; regex matching; analisis percakapan untuk pola perilaku yang mau dicegah; list/configure/help commands; efek langsung tanpa restart.

## Guardrail kita
- Reference saja; tidak install plugin/hook tanpa instruksi eksplisit — hook menjalankan aksi otomatis di tiap tool use.
- Rule dari analisis percakapan jangan mengubah instruksi global diam-diam; usulkan dulu ke user.
- Pola regex yang memblokir perintah harus diuji biar tidak memblokir kerja sah; sediakan cara disable cepat.
- Jangan pakai hook untuk bypass approval/safeguard apa pun.

## Yang kepakai
- Ide guardrail lokal: peringatan sebelum perintah destruktif, pola secret di file, larangan sentuh path tertentu — sebagai usulan, bukan pemasangan diam-diam.
