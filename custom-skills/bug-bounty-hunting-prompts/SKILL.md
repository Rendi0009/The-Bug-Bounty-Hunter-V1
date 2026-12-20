---
name: bug-bounty-hunting-prompts
description: Use as the structured, evidence-first hunting workflow — phased prompts from recon to triage, validation, independent verification, and a strict self-duplicate check — adapted from mdpsec's public prompt pack.
---

# Bug Bounty Hunting Prompts (mdpsec)

https://github.com/mdpsec/bug-bounty-hunting-prompts — reusable prompts for a structured, evidence-first bug bounty hunting workflow. MIT, created Sep 2026, 1,008 stars, 209 forks, 2 commits. Local clone: `~/workspace/bug-bounty-reports/bug-bounty-hunting-prompts/` (832 KB, 14 phase files, 6,036 lines, cloned 6 Dec 2026).

## What it is

Prompt source files, not an application or orchestration engine. Adapted from a private hunting workflow — the original helpers, browser fleet, proxy, email services, dashboard, PoC runtime, credentials, private operating rules, and reference corpus are NOT included. The prompts are intentionally not runnable without adapting those dependencies to your own environment. `ADAPTATION.md` is the replacement index for every private integration represented by a `YOUR_*` variable or angle-bracket placeholder. **Never paste credentials, cookies, tokens, API keys, or private infrastructure details into these prompt files.**

## The phase sequence

| Phase | File | Purpose |
|---|---|---|
| 0 | `phase-00-recon.md` | Lightweight surface map (unauthenticated, no vuln testing, no broad scanning) |
| 1 | `phase-01-access.md` | Account setup and authenticated access |
| 2 | `phase-02-sweep.md` | Broad endpoint and vulnerability-class sweep |
| 3 | `phase-03-closeout.md` | Validate the sweep handoff and release resources |
| 4a | `phase-04a-scope.md` | Scope-only context |
| 4b | `phase-04b-browser-walk.md` | Authenticated browser walk |
| 5a | `phase-05a-scope.md` | Scope-only context for the critical hunt |
| 5b | `phase-05b-critical.md` | Critical-impact hunting |
| 6 | `phase-06-triage.md` | Initial triage and deduplication |
| 7 | `phase-07-validate-escalate.md` | Validate and escalate findings |
| 8 | `phase-08-verify-escalate.md` | Independent verification and escalation |
| 8a | `phase-08a-independent-escalation.md` | One read-only pre-gate escalation pass |
| 9 | `phase-09-triage-gate.md` | Independent live triage gate |
| 10 | `phase-10-self-duplicate-check.md` | Same-program duplicate convergence |

(The duplicate second critical branch and duplicate second independent escalation branch are not included in the public sequence.)

## How to use the prompts

1. Choose the phases that match your workflow.
2. Replace the runtime variables and integration commands listed in `ADAPTATION.md`.
3. Supply current target scope, researcher-owned accounts, and local evidence paths at runtime.
4. Provide your agent with one phase at a time and preserve the phase handoff artifacts it requests.
5. Run only against authorized, in-scope assets. Use bounded, non-destructive proofs and restore reversible test changes.

Integrations you don't use can be removed — e.g. an unauthenticated workflow can omit account setup, browser leases, email, SMS, and authenticated walks while retaining the recon, sweep, triage, and reporting principles.

## Key discipline worth stealing (even without running the pack)

- **Phase 0 is recon only**: build the minimum unauthenticated map; do NOT hunt vulnerabilities, validate secrets, scan infrastructure broadly, or write reports. Prefer a small accurate map to an exhaustive wildcard inventory. A shared angle ledger distinguishes prior tests from untested hypotheses.
- **Deadline contract**: a soft deadline ends discovery — stop starting new work and write the summary from evidence already collected, using `UNKNOWN` for unresolved fields. Never start a command whose timeout can extend beyond the hard deadline.
- **Phase 7 anti-false-positive checks**: e.g. the "owned-test-account trap" — a victim ID read out of your own victim test account does not count as attacker-reachable; check every authenticated endpoint that returns lists/members/search/autocomplete/sharing dialogs/public profiles/JS/GraphQL/error messages for leaks, and test whether the ID is actually enumerable (sequential/timestamp/low-entropy = enumerable; UUIDv4/v5 with no leak = not enumerable, finding DISPROVEN).
- **Phase 10 duplicate standard**: compare vulnerability identity, not writing similarity — underlying defective behaviour, component/trust boundary, endpoint/operation, auth failure, exploit primitive/prerequisites, proven impact, and whether the same remediation would fix both. Same CWE/title/severity/product/impact language alone is insufficient. Different endpoint can still be a duplicate when the same control and fix cover both; similar endpoint is NOT a duplicate when backend control, tenant boundary, data flow, exploit path, or remediation differs. Verdicts: `LIKELY_DUPLICATE` / `POSSIBLE_DUPLICATE` / `NOT_DUPLICATE` — **uncertainty is `POSSIBLE_DUPLICATE`, never `NOT_DUPLICATE`**. Regression after prior remediation is not an ordinary clear result. Phase 10 is strictly read-only (no browsing, testing, or modifying anything) and outputs one validated JSON file.
- **Safety**: authorized research only. Do not target real users, submit or publish findings automatically, collect data in bulk, or leave state changes behind. Keep secrets outside the repository and report through the program's responsible disclosure channel.

## Red-flag check (6 Dec 2026)

CLEAN: markdown prompts only, no code, no exfiltration instructions, no credentials — grep hits were all legitimate (webhook as a vuln surface, `PASSWORD="<redacted>"` placeholder, anti-false-positive checks). The pack's own safety rules match our standing rules.
