---
name: openai-plugin-eval
description: Evaluate local skills/plugins: scoring, token budget, benchmarking, improve-skill rewrite brief
---

# Plugin Eval
Plugin OpenAI Codex v0.1.2 MIT: evaluate-plugin, evaluate-skill, improve-skill, metric-pack-designer, plugin-eval. Local-first reports, penjelasan skor, apa yang diperbaiki dulu, ukur token usage nyata, benchmark starter scenarios, custom metric packs schema-compatible.
## Relevansi
- Audit kualitas 400+ custom skill kita: mana yang boros token, deskripsi lemah, trigger tidak jelas; improve-skill mengubah temuan jadi rewrite brief konkret.
## Guardrail
- Script upstream tidak disalin/dijalankan di adaptasi ini; kalau mau benchmark beneran, install di workspace terpisah atas permintaan. Evaluasi = laporan, bukan auto-rewrite skill tanpa review.

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
