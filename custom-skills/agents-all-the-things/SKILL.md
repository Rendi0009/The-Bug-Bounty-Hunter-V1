---
name: agents-all-the-things
description: AgentsAllTheThings (nullthrix) — bug-bounty agent bootstrap kit methodology, reference-only; hard-stop gates, battery-triage, finding-handler, ledger/learning workflow. Do NOT bootstrap rig or install MCP stack.
---

# AgentsAllTheThings — reference methodology

Source: https://github.com/nullthrix/AgentsAllTheThings
Clone (text-only, never run bootstrap): `~/workspace/bug-bounty-reports/agents-all-the-things/`

## What it is
Self-contained OpenCode V2 bug-bounty rig bootstrap: prompts, global rules,
skill catalog, 5-MCP stack (browsermcp, filesystem, memory, playwright, intel),
payload/battery references, finding-handler reporting skill.

## Vetting verdict (2026-12-13)
- No exfiltration/telemetry/upload; privacy checker offline; no hardcoded
  credentials/secrets; no private corpus/accounts/browser profile bundled.
- Installs are prompt-first in its own rules; human submits all reports.
- BUT: it is an autonomous hunting rig (recon pipeline, ffuf/sqlmap free use,
  authorized-browser MCP session access, payload batteries). Conflicts with
  our manual-only guardrails → **reference-only**. Never run setup.md
  bootstrap, never install its MCP stack, never point its pipeline at targets.

## Methodology worth adopting (manual)
- Hard-stop gates: personal-info gate, email-send gate, no agent submissions,
  captcha pause (2 attempts), no egress rotation to evade bans, P1/P2 pause
  + notify operator same turn.
- Scope first: no scope file = no testing; no wildcard = no subdomain enum;
  ambiguous scope = ask, never infer authorization.
- Battery-triage before first probe of any vuln class (batteries.md).
- Evidence over verdicts: status codes are not findings; owner-side state is.
- Ledger discipline: record negatives/blocked, anomalies with benign
  explanations + falsifiers, GAPs for unresolved coverage; revisit duty.
- Finding-handler: twice revalidate, live policy check, bounded chaining,
  evidence pack, human-only submission.
- Cumulative learning: retrieve → observe → record → distill → apply;
  lessons never expand scope or rewrite standing rules.
- Rate discipline ≤5 req/s default; program UA/rate overrides mandatory.

## Reference files in clone
batteries.md, js-keywords.md, payloads.md, templates.md, vrt-matrix.md,
WORKFLOW.md, PRIVACY.md, skills/finding-handler/SKILL.md.
Payloads are reference only — use manually within program rules, stop at
first proof.
