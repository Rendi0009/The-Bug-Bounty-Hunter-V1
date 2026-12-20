---
name: recon-security-v2
description: Manual recon pipeline checklist adapted from whoiskay404/Recon_Security_v2 (21-stage attack-surface recon). Methodology only — do NOT run recon.py or install.sh; autonomous scanning is prohibited on bounty targets unless program explicitly allows it.
---

# Recon Security v2 — manual pipeline checklist

Source clone (text-only, reference): ~/workspace/bug-bounty-reports/recon-security-v2/
Tool verdict: autonomous scanner (subdomain brute-force/permutations, 28-port scan,
param fuzzing, XSS reflection payloads, optional Nuclei, shell subprocess). No
exfiltration, credential theft, cookie export, or IMDS found in text review.
install.sh (sudo apt + go install ProjectDiscovery tools) must never be run.
Use the stage order manually, within program scope/rules and rate limits only.

## Stage order (manual equivalents)
1. Asset discovery: passive subdomain sources (crt.sh, program scope list) — no brute force unless program allows.
2. Live hosts: check scope hosts respond; note redirects to out-of-scope.
3. URLs/JS: Wayback CDX, crawl own test session pages; extract JS endpoints/params.
4. Interesting paths: /admin /swagger /graphql etc. only if in scope, low volume.
5. JS secret patterns: 30+ regex + entropy as leads; never use found credentials, report exposure only.
6. Checks as hypotheses, validate manually with own accounts: XSS reflection, open redirect, CORS, security headers, takeover fingerprints, tech/WAF.
7. Prioritise: high-value (auth/payment/admin/api) first; risk-score leads, severity only from backend execution proof.
8. Report: leads != proof; honest zero beats inflated findings.

## Hard guardrails
- Manual-only on bounty targets; no autonomous scanners/agents, no Nuclei, no port scans, no subdomain brute force (e.g. Bullpen rule) unless program explicitly permits.
- Never probe cloud metadata/IMDS. Stop at first proof. Respect rate limits.
