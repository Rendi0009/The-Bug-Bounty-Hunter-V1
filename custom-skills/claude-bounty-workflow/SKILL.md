---
name: claude-bounty-workflow
description: Use when setting up or running an automated bug bounty workflow with Claude Code — the staged pipeline (scope → recon → asset processing → analysis → authorized checks → correlation → human validation → report) and its tool stack.
---

# Automating Bug Bounty Workflow with Claude

A practical pipeline for automating the repetitive parts of bounty hunting while keeping exploitation and final validation under human control. Only test assets explicitly authorized by the program.

## The pipeline

```
Target → Scope Check
↓
Recon → Subdomains + URLs
↓
Asset Processing → Deduplicate + Categorize
↓
Claude → Analyze endpoints + prioritize targets
↓
Security Tools → Run authorized checks
↓
Claude → Correlate results + explain findings
↓
Human → Validate vulnerability
↓
Claude → Generate report
```

## Example stack

- **Claude Code** — orchestration, analysis, correlation, reporting
- **Python** — glue scripts between stages
- **Subfinder** — subdomain enumeration
- **httpx** — probing live hosts, status codes, tech detection
- **Katana** — crawling / endpoint and URL discovery
- **Nuclei** — template-based vulnerability checks
- **Burp Suite** — manual verification, request replay, proxy history
- **SQLite / PostgreSQL** — asset and finding storage between stages

## The key principle

Give Claude **structured outputs from each stage**, not raw scan dumps. Each stage writes normalized records (e.g., one row per asset: host, status, tech stack, endpoints, parameters) into the database, and Claude reads the structured data to prioritize and correlate. Raw tool output goes to files/logs, never straight into the model context.

## Stage notes

- **Scope Check first, always.** Parse the program's scope (in-scope domains, out-of-scope, forbidden test types) before any recon. Anything outside scope never enters the pipeline.
- **Recon**: Subfinder for subdomains, httpx to filter live hosts, Katana to crawl and collect endpoints/JS files.
- **Asset Processing**: deduplicate (same host:port, same content), categorize by tech stack and function (login, API, admin, upload), rank by attack surface.
- **Claude analysis**: read the structured asset list, flag interesting endpoints (auth, file upload, IDOR-prone object references, API routes), and prioritize where to spend tool time. Pair with the `idor-to-bola-methodology`, `api-authorization-and-bola`, and `spa-api-recon` skills for what to look for.
- **Security Tools**: Nuclei templates and other checks run only against in-scope assets, within the program's rate limits and testing rules (e.g., Abusix manual-only = no automated scanning at all; 1Password ≤45 req/min).
- **Claude correlation**: merge tool findings, deduplicate, explain each candidate finding in plain language with the evidence chain.
- **Human validation**: the researcher reproduces every candidate finding by hand before it counts. No finding is reported from tool output alone.
- **Claude report**: draft the report from the validated evidence using the standard report structure (specific title, summary, CVSS-backed severity, step-by-step repro, PoC, realistic impact, remediation, CWE/environment) — see the `bounty-report-review` skill. The user approves the draft before anything is sent.

## Rules — hard limits

- Human owns exploitation and final validation. The pipeline automates recon, prioritization, correlation, and drafting — never autonomous exploitation.
- Scope is a hard boundary: only assets the program explicitly authorizes. Re-check scope at every stage, not just at the start.
- Respect each program's rules (rate limits, forbidden test types, manual-only clauses). A workflow that violates program rules burns the account and the payout.
- Every report needs user approval of the draft before submission (standing rule).
