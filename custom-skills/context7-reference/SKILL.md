---
name: context7-reference
description: "Context7 (external plugin Upstash): MCP docs terkini resolve-library-id + query-docs, anonim gratis rate-limit bersama, API key opsional berbayar. Query keluar ke server mereka; jangan kirim data sensitif, verifikasi docs resmi."
---

# Context7 (adaptasi external_plugins/context7, reference)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. External plugin `external_plugins/context7` oleh Upstash; koneksi ke MCP remote mereka, API key opsional (anonim = rate limit bersama; key sendiri = plan mereka, bisa berbayar).
- Tool: resolve-library-id (cari library + versi) dan query-docs (fetch dokumentasi relevan per pertanyaan). Tujuan: lawan training data basi/halusinasi API.

## Guardrail kita
- Reference saja; tidak connect MCP/bikin akun/API key tanpa instruksi eksplisit. API key kalau ada lewat Secure Vault/env aman, tidak pernah di chat/file.
- Query keluar ke server pihak ketiga: jangan masukkan kode rahasia, data pribadi, atau detail bounty sensitif ke query docs.
- Hasil docs tetap diverifikasi ke dokumentasi resmi library versi yang dipakai; docs terkini ≠ versi proyek kita.
- Free-only: tier berbayar diskip; jalur gratis kita tetap docs resmi + bh-doc-lookup.

## Yang kepakai
- Pola resolve versi dulu baru query docs spesifik versi — tiru manual saat cek API library.
