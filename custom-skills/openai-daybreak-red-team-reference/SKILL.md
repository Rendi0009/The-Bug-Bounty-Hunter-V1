---
name: openai-daybreak-red-team-reference
description: Daybreak Red Team reference only: authorized red team campaign scope preparation, never run autonomous offensive tooling
---

# Daybreak Red Team (REFERENCE-ONLY — jangan dijalankan)
Plugin OpenAI v0.1.12, approved access required + API key, 5 skill csr-*, MCP + 93 script termasuk backend/upload executable red team. Ini tooling ofensif otonom.
## Yang boleh diadaptasi manual
- csr-prepare-campaign: desain scope + campaign handoff YAML; preparation-only boundary — menulis YAML bukan memulai assessment. Scope review eksplisit sebelum eksekusi apa pun.
- Support bundle redaction: redaksi secret/PII sebelum bundle dibagikan.
- View saved run: review findings dari run tersimpan, bukan menjalankan ulang.
## Larangan
- Jangan install/jalankan executable Codex Security Red, jangan arahkan ke target bounty, jangan masukkan API key, jangan SSH ke host eksekusi. Konflik dengan guardrail manual-only. Hanya metodologi scope-prep + redaksi yang dipakai.

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
