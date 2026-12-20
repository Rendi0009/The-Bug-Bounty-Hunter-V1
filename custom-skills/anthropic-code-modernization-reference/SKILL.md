---
name: anthropic-code-modernization-reference
description: "Code modernization Anthropic (reference): pahami legacy codebase, rencana yang di-approve, modernisasi, bukti perilaku lama=baru (differential proof). Metodologi bukti kesetaraan kepakai buat refactor/PoC; multi-agent besar = biaya, pilot kecil dulu."
---

# Code Modernization (adaptasi anthropics/claude-plugins-official, reference)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/code-modernization`, Apache-2.0, agents/commands/hooks/scripts/workflows/tests.
- Janji: pahami legacy codebase, rencana yang user approve, kode modern, dan bukti perilaku baru = lama. Bahasa/move apa pun. Peringatan upstream: beberapa langkah menjalankan banyak agent sekaligus (usage nyata di sistem besar), mulai pilot satu modul/unit.

## Guardrail kita
- Reference metodologi; tidak install/jalankan workflow multi-agent besar tanpa instruksi eksplisit + sadar biaya model (free-only).
- Modernisasi hanya kode milik user/berizin; jangan rewrite kode target bounty lalu klaim temuan dari versi rewrite — bukti harus di kode deployed asli.
- Rencana di-approve dulu sebelum ubah besar; backup/rollback siap.

## Yang kepakai
- Differential proof: jalankan input yang sama ke lama vs baru, bandingkan output — pola verifikasi refactor dan PoC kita.
- Assessment → map → business rules → plan sebelum rebuild; mode "understand first" tanpa ubah kode.
