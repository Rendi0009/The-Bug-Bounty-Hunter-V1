---
name: openai-codex-security-reference
description: Codex Security plugin reference: security scan phases, attack-path, triage, validation, vulnerability writeup, check-skills before install
---

# Codex Security (reference)
Plugin OpenAI v0.1.33, lisensi Proprietary, 20 skill, MCP + 61 script (tidak disalin/dijalankan; ada referensi API key/env di script publish/workbench — jangan jalankan, jangan paste kredensial).
## Metodologi yang dipakai manual
- Fase scan: threat-model -> finding-discovery -> attack-path-analysis (source->sink, kalibrasi severity) -> validation -> triage-finding -> vulnerability-writeup. Pisahkan fase, jangan lompat ke severity.
- security-diff-scan untuk PR/commit/branch; deep-security-scan = multi-pass hanya atas permintaan eksplisit; security-scan single-pass repo/path terpilih.
- check-skills: review skill sebelum install — instruksi tidak aman, script, permission, dependensi eksternal. Sejalan vetting kita.
- assess-patch-risk: dampak program, risiko regresi, kelayakan auto-merge dari artefak patch immutable.
- resolve-dependency-alert: telusuri siapa menarik dependensi rentan, bisa upgrade atau tidak.
- define-security-policy: SECURITY.md — apa yang direview, out of scope, properti yang wajib hold.
- vulnerability-writeup: satu vuln, klaim yang didukung bukti, self-contained.
## Guardrail kita
- Manual-only di target bounty; jangan jalankan autonomous/deep scan ke target program. Severity hanya dari bukti dampak backend + PoC tanpa mock. Cloud findings/publish/track ke Linear/Jira hanya dengan izin eksplisit. Fix/verify-fix hanya atas permintaan eksplisit.

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
