---
name: anthropic-pr-review-toolkit
description: "PR review toolkit Anthropic: 6 agent spesialis — comment accuracy, test coverage, silent failure hunter, type design, code quality, simplification. Metodologi review per aspek."
---

# PR Review Toolkit (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/pr-review-toolkit`, Apache-2.0, 6 agent review.
- Lensa: comment-analyzer (akurasi komentar vs kode, comment rot), pr-test-analyzer (behavioral vs line coverage, gap kritis, edge case), silent-failure-hunter (catch kosong, fallback tak pantas, logging hilang), type-design, code-quality, code-simplification.

## Guardrail kita
- Review lokal/manual; komentar keluar ke PR orang hanya atas instruksi eksplisit.
- Silent failure di kode bounty target = kandidat hipotesis saja, bukan finding tanpa bukti backend.

## Yang kepakai
- Silent-failure-hunter paling relevan buat audit: error yang ditelan sering menyembunyikan auth/validasi yang gagal diam-diam.
- Test analyzer: nilai kualitas tes dari perilaku yang dicakup, bukan persen baris.
- Pakai satu lensa per pass biar tajam, gabungkan di akhir.
