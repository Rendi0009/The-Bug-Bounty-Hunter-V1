---
name: superpowers-reference
description: Agentic development methodology: brainstorming, plans, TDD, systematic debugging, verification before completion
---

# Superpowers (reference)
Plugin obra/superpowers (Jesse Vincent): 14 skill metodologi dev — brainstorming sebelum kerja kreatif, writing-plans, executing-plans, subagent-driven-development, dispatching-parallel-agents, TDD, systematic-debugging, verification-before-completion, requesting/receiving code review, git worktrees, finishing branch, writing-skills.
## Yang dipakai
- verification-before-completion: bukti sebelum klaim selesai — sejalan prinsip bukti-eksekusi user.
- systematic-debugging: root cause dulu sebelum fix. receiving-code-review: verifikasi teknis, bukan performative agreement.
- writing-plans: spec -> plan multi-step sebelum sentuh kode.
## Adaptasi
- Aturan upstream 'MUST invoke skill sebelum ANY response' TIDAK diikuti mentah-mentah; pakai seperlunya sesuai tugas. Script render-graphs.js tidak disalin.

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
