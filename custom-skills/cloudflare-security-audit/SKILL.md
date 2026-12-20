---
name: cloudflare-security-audit
description: Cloudflare's source-first codebase security audit methodology — unit review, attack-class checklists, second-check validation, candidate vs confirmed finding. Adapted reference; clone in bug-bounty-reports/cloudflare-security-audit-skill.
---

# Cloudflare Security Audit (adapted reference)

Source: https://github.com/cloudflare/security-audit-skill (MIT, Cloudflare Inc.) — the skill that seeded Cloudflare's vulnerability discovery harness. Vetted 13 Dec 2026: clean, no telemetry/exfiltration/credential theft. Only outbound calls are dependency-advisory lookups (OSV.dev, public package registries) sending public package names, and the workflow says to ask the user before those and before fetching dependency source. Clone (text only, scripts not run): `~/workspace/bug-bounty-reports/cloudflare-security-audit-skill/skills/security-audit/`.

## Method (use the checklists, run it manually)

- **Defensive, source-first:** find vulnerabilities that violate a real trust boundary; give source evidence, safe reproduction, priority, smallest fix. A candidate without a concrete affected principal/resource/outcome is NOT a confirmed finding — matches our no-exploit-no-report rule.
- **Workflows by unit:** diff review (one change), unit review (~12 files per reviewer with ATTACK-CLASSES.md + domain files), second pass, independent second check (kills false positives + severity errors), cross-unit pass (chains, duplicate root causes), lifecycle pass (sessions/tokens/grants state families).
- **Domain checklists in clone:** ATTACK-CLASSES, WEB-PROTOCOL-AND-AUTH, CLIENT-SIDE, AI-AND-LLM, CLOUD-AND-DEPLOYMENT, DATA-ISOLATION-AND-LIFECYCLE, PROTOCOLS-RPC-AND-MESSAGING, SUPPLY-CHAIN-AND-RELEASE, MEMORY-SAFETY-AND-BINARY, RESOURCE-EXHAUSTION, DESKTOP-MOBILE-AND-LOCAL-IPC, FRAMEWORK-DEFAULTS, RECONNAISSANCE, HUNTING, VALIDATION-AND-REPORTING, THREAT-MODEL.
- Findings from reading code are leads, not proof — default audit runs no code; confirm before acting/reporting.

## Guardrails (standing, override upstream where they conflict)

- Free-only: upstream full audit costs ~$17–51 in model usage with agent fleets — do NOT run the fleet/delegate scripts; apply the methodology manually with our own subagents within normal work.
- Manual-only on bounty targets; this is for reading in-scope source, not autonomous scanning of live targets.
- Severity only from execution evidence; second-check every candidate before labelling.
- Never probe cloud metadata/IMDS; stop at first proof; never use found credentials.
- Ask before sending package names to advisory DBs or fetching dependency source (upstream rule, keep it).
- Scripts in clone are reference text; do not run them without separate vetting/approval.
