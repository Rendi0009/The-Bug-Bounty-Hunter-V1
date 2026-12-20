---
name: openai-security-threat-model
description: Repository-grounded threat modeling — trust boundaries, assets, attacker capabilities/non-capabilities, abuse paths, likelihood x impact prioritization, mitigations, focus paths. Use when threat modeling a codebase/path or planning bounty review focus. Adapted summary of openai/skills security-threat-model (commit 49f948f, Apache-2.0), vetted text-only 14 Dec 2026; docs-only upstream, no scripts.
---

# Security Threat Model (adapted)

## Core rules
- Anchor every architectural claim to repo evidence (path + symbol/config). Never invent components, endpoints, flows, or controls.
- Separate runtime/production from CI/build/dev tooling and tests/examples. Separate attacker-controlled vs operator/developer-controlled inputs; if a vuln class needs control the attacker plausibly lacks, downgrade it.
- Never output secrets; redact and only note presence/location.
- Severity/priority from realistic attacker goals + concrete impact, not generic checklists. Explicit non-capabilities prevent inflated severity (aligns with evidence-only severity rule: no CRITICAL from a param/header alone; backend enforcement decides).

## Workflow
1. Scope: repo root/in-scope paths, intended usage, deployment, internet exposure, auth expectations; mark unknowns as assumptions.
2. System model: components, data stores, external integrations, entrypoints (routes, parsers, uploads, job triggers, admin tooling, log/error sinks).
3. Trust boundaries as concrete edges: source → destination, data types, protocol, auth/encryption/validation/rate-limit guarantees. Compact Mermaid flowchart (TD/LR, only `-->`, quoted short labels, no paths/URLs in labels).
4. Assets: user data/PII, auth artifacts, authZ state, secrets/keys, config/flags, integrity-critical state, build artifacts, audit logs, availability resources, tenant isolation. State C/I/A objective per asset.
5. Attacker model: realistic capabilities from exposure/usage + explicit non-capabilities.
6. Threats as abuse paths (multi-step attacker stories tied to entry point + boundary + asset), small number, high quality. IDs TM-001...
7. Prioritize likelihood x impact (low/medium/high each, 1–2 sentence justification), adjusted for existing controls with evidence. State which assumptions most affect ranking.
8. Mitigations: existing (evidence) vs recommended, tied to concrete boundary/component, specific phrasing ("enforce schema at gateway for upload payloads", "require authZ check for action on resource"), plus detection/logging ideas.
9. Focus paths: 2–30 repo-relative paths for manual review, one-sentence reason + related TM IDs.
10. Quality check: all entrypoints covered, each boundary in threats, runtime vs CI separation, assumptions/open questions explicit.

## Output contract
Markdown `<repo>-threat-model.md`: Executive summary; Scope and assumptions (+ open questions); System model (components, flows/boundaries, diagram); Assets table; Attacker model (capabilities/non-capabilities); Entry points table (surface, how reached, boundary, notes, evidence); Top abuse paths (5–10 numbered); Threat table (ID, source, prerequisites, action, impact, assets, existing controls, gaps, mitigations, detection, likelihood, severity, priority); Criticality calibration for THIS repo (2–3 examples/level); Focus paths table.

Calibration guide: High = pre-auth RCE, auth bypass, cross-tenant access, sensitive exfiltration, key/token theft, integrity compromise, sandbox escape. Medium = targeted DoS, partial exposure, rate-limit bypass with measurable impact, log poisoning. Low = low-sensitivity leaks, noisy DoS, unlikely preconditions.

## Adaptations / guardrails
- Upstream mandates pausing to ask the user 1–3 context questions before the final report; here: ask only when missing context materially changes ranking and cannot be inferred — otherwise proceed with explicit assumptions (user prefers execution over stopping).
- Bounty use: threat model picks focus paths; findings still need backend-proven impact + PoC without mocks/impossible state before reporting. Manual-only on targets; no autonomous scanning implied by this skill.
- Control categories checklist: identity/access, input protection, network safeguards, data protection, isolation/sandboxing, observability, supply chain (pinning/SBOM/signing), change control.
