---
name: lufox-security-audit
description: PHP/TYPO3/CMS-focused security audit reference (OWASP Top 10/API/LLM, CWE Top 25 2025, CVSS v3.1/v4.0) with 80+ checkpoints and 41 reference guides — complement to cloudflare-security-audit, manual use only.
---

# Lufox Security Audit (reference)

Source: https://github.com/lufox-digital/security-audit-skill (Lufox Digital GmbH / netresearch, MIT + CC-BY-SA-4.0, v2.12.2). Vetted 13 Dec 2026: NOT a fork of Cloudflare's skill — independent work. Clone text-only at `~/workspace/bug-bounty-reports/lufox-security-audit-skill/`; scripts/hooks NOT installed or run.

## What it adds over cloudflare-security-audit

- Deep PHP/TYPO3 scanning knowledge: 80+ checkpoints (`checkpoints.yaml`), TYPO3 v14.3 LTS, Symfony/Laravel patterns, type juggling, XXE/deserialization prevention.
- CMS scanner references: WordPress, Joomla, Drupal (+ Android/iOS/AWS/Go/Java/Node/Python/C# scanner scripts — read as text only).
- 41 reference guides: OWASP Top 10/API/LLM 2025, CWE Top 25 2025, CVSS v3.1/v4.0 scoring, ASVS, IaC (Terraform/K8s/Docker), AWS, AI-agent config audit, GitHub Actions security, supply-chain incident response.
- PreToolUse hook concept: warn on risky shell commands before execution (local, offline in upstream; not installed here).

## Guardrails

- Manual-only on bounty targets; upstream scanner scripts are automated tooling — do not run them against targets, read patterns/checkpoints as text and apply by hand where program rules allow.
- Free-only; no marketplace/plugin installs, no postinstall hooks.
- Severity only from execution evidence; a checkpoint hit is a lead, not a finding (no-exploit-no-report).
- Never probe cloud metadata/IMDS. Stop at first proof; never use found credentials.
