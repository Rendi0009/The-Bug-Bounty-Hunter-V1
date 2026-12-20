---
name: anthropic-code-review
description: "Code review Anthropic: multi-agent paralel audit PR (guideline compliance, bug scan, git history context) + confidence scoring 0-100, filter <80. Dipakai sebagai metodologi review; posting komentar PR hanya atas instruksi."
---

# Code Review (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/code-review`, Apache-2.0, command `/code-review [--comment]`.
- Alur: skip PR closed/draft/trivial/sudah direview → kumpulkan guideline repo (CLAUDE.md) → ringkas perubahan → 4 agent paralel (2 guideline compliance, 1 bug scan, 1 git blame/history context) → skor confidence 0-100 tiap issue → filter <80 → output terminal (default) atau komentar PR dengan flag.

## Guardrail kita
- Default output lokal saja; posting komentar PR/review keluar hanya atas instruksi eksplisit user.
- Confidence score bukan bukti; issue keamanan tetap diverifikasi eksekusi/konteks sebelum diklaim.
- Review hanya repo/PR yang user tunjuk; jangan fetch/eksekusi kode PR tak tepercaya.

## Yang kepakai
- Filter confidence ≥80 buat motong false positive — sejalan anti-slop bounty kita.
- Pisahkan lensa review: guideline, bug, history — jangan satu pass campur aduk.
- Pasangan `anthropic-pr-review-toolkit` (lensa per aspek) dan skill code-review existing.
