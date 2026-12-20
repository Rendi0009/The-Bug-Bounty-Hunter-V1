---
name: bugbounty-lab101
description: Use as the HackerOne hunting workspace reference — scope-first workflow, automated recon/vuln pipeline, report templates, duplicate checks, and a local practice lab — from DevCop95's bugbounty-lab101.
---

# Bug Bounty Lab 101 (DevCop95)

https://github.com/DevCop95/bugbounty-lab101 — a complete bug bounty workspace for HackerOne researchers. MIT, created Jul 2026, 591 stars, 97 forks, 22 commits, 6 releases. Local clone: `~/workspace/bug-bounty-reports/bugbounty-lab101/` (1.7 MB, cloned 6 Dec 2026).

## Philosophy

Built around the real HackerOne workflow: choose a program, document scope, scan within boundaries, chain findings, and report in a format triagers accept fast. The 400+ generic pentesting arsenal and local VM lab are support — not the entry point.

## Workflow

```
programs/*.md  →  bugbounty-hunter.sh  →  report.md (H1 template)
   scope check        recon → vuln → brute → secrets → api → report
   (blocks if not            auto-scanner (arsenal)
   documented)               Hacktivity dedup check
```

### Quick start

```bash
cd bugbounty-lab101
chmod +x bugbounty/*.sh auto-scanner/*.sh
git submodule update --init --recursive   # if cloned without submodules

cd bugbounty
./bugbounty-hunter.sh new program-name
# Edit ../programs/program-name.md with the EXACT scope from the program policy,
# or import: ./bugbounty-hunter.sh scope-import h1-scope.csv program-name

./bugbounty-hunter.sh scope target.com          # must say "Scope OK" before proceeding
./bugbounty-hunter.sh scope-explain target.com  # inspect matching rule, status, header & rate limit
./bugbounty-hunter.sh scope-audit               # check all programs/*.md for conflicts & stale dates
./bugbounty-hunter.sh full target.com --resume  # recon -> vuln -> brute -> secrets -> api -> report
./bugbounty-hunter.sh report target.com         # render H1 template + recon/vuln telemetry table
```

Before submitting, read `docs/hackerone-workflow.md` (Hacktivity dedup, report quality, post-submission steps).

## Scope enforcement (the part worth stealing)

All active scanning commands verify scope against active `programs/*.md` files before touching the target — exact hosts, `*.` and label-glob wildcards, CIDRs, `host:port`, and path-scoped URLs. They enforce program `Status` (`Paused`/`Retired` block active scans while exclusions remain enforced), batch-filter discovered hosts with `scripts/scope_guard.py --filter-file`, automatically apply resolved program rate limits (`--rate-limit <N>`, or `Special Rules`, or a safe `10 req/s` default), and resolve the program's research/identification header (from `BB_EXTRA_HEADERS`, `BB_RESEARCH_HEADER`, or only the matching `programs/<program>.md` file). Browser traffic captures redact sensitive `Authorization`/`Cookie` headers and credential POST fields by default (`BB_CAPTURE_UNREDACTED=1` to keep raw data locally).

## Main commands

| Command | Description |
|---|---|
| `bugbounty-hunter.sh new <prog>` | Create scope tracker for a program |
| `bugbounty-hunter.sh scope <target>` | Verify target is in scope (+ policy summary) |
| `bugbounty-hunter.sh scope-explain <t>` | Explain matching rule, port/path, header, rate limit |
| `bugbounty-hunter.sh scope-audit` | Audit `programs/*.md` for errors, staleness, conflicts |
| `bugbounty-hunter.sh scope-import <f> <p>` | Import H1 CSV / JSON / TXT into `programs/<p>.md` |
| `bugbounty-hunter.sh scope-export <fmt>` | Export active scope (`burp`, `json`, `txt`, `domains`, `wildcards`, `cidrs`) |
| `bugbounty-hunter.sh scope-diff <o> <n>` | Diff Added/Removed rules between two scope files |
| `bugbounty-hunter.sh resolve <host>` | Detect local DNS hijacking / sinkholes |
| `bugbounty-hunter.sh full <target>` | Full pipeline (`--resume`, `--fresh`, `--rate-limit N`, `--passive-only`) |
| `bugbounty-hunter.sh recon <target>` | Recon (`parse-httpx`, `clean-urls`, baseline diff) |
| `bugbounty-hunter.sh report <target>` | Render H1 template + recon/vuln telemetry table |
| `browser_capture.sh <url>` | Headless Chromium traffic/XHR/WS + body redaction |
| `scripts/duplicate_check.py <q>` | Check past reports + build Hacktivity query |
| `pentest.sh <url>` / `pentest.sh matrix` / `pentest.sh search <fn>` | Generic arsenal (400+ tools) / full tool matrix / search for a tool |
| `./start-server.sh` | Start T3MP3ST War Room (AI-powered) |

## T3MP3ST — AI-Powered War Room

The lab integrates T3MP3ST (separate repo, `git clone https://github.com/DevCop95/T3MP3ST t3mp3st`, `npm install`, configure LLM keys in `t3mp3st/.env`, `./start-server.sh` → War Room at `http://127.0.0.1:3333/ui/`) as its offensive security engine — a multi-agent framework: War Room UI for mission planning, Recon Engine (nmap, DNS, HTTP fingerprinting — claims 90.1% pass@1 on XBEN), Exploit Loop (8-operator kill chain: Recon → Scanner → Exploiter → …), Payload DB (200+ payloads: SQLi, XSS, SSTI, LFI, SSRF, CMDi, XXE), MCP server (`node t3mp3st/dist/mcp-server.js`), Evidence Vault (persistent findings, evidence, retest tracking). Keyless mode works by connecting a local AI agent (Claude Code, Codex, Hermes) in the War Room UI Settings.

## Tool matrix by phase

Phase 1 Recon (nmap, amass, dig, whois, theHarvester, recon-ng) → Phase 2 Scanning (nikto, gobuster, whatweb, wfuzz, dirb, ffuf) → Phase 3 Enumeration (enum4linux, smbclient, ldapsearch, rpcclient, snmpwalk, nbtscan) → Phase 4 Exploitation (sqlmap, Metasploit, xsser, wpscan, msfvenom, searchsploit) → Phase 5 Business Logic (auth flow, race conditions, mass assignment) → Phase 6 API Testing (swagger, GraphQL, nuclei) → Phase 7 Chain Attacks (CORS+CSRF, SSRF+RCE, IDOR+privilege escalation) → Phase 8 Report (HackerOne format).

## Docs and supporting files

- `docs/hackerone-workflow.md` — the HackerOne workflow (dedup, report quality, post-submission).
- `docs/known-cve-watchlist.md` / `docs/known-cwe-watchlist.md` — CVE/CWE watchlists.
- `docs/agent-workflow.md`, `docs/ai-assisted-code-review.md`, `docs/ai-llm-security.md` — agent/AI security docs.
- `scripts/scope_guard.py`, `scripts/duplicate_check.py`, `scripts/recon_utils.py`, `scripts/check-sensitive-files.sh` — the enforcement and dedup helpers.
- `tests/` — tests for the pipeline, shell scope, Burp API, duplicate check, recon utils, scope guard.
- `legacy-vm-practice/` — local VM practice lab (practice without touching real programs).
- `vendor/shodan_reconsx` — pinned Shodan submodule (passive Shodan CTL integration, optional).

## Red-flag check (6 Dec 2026)

CLEAN: 35 shell/Python files, no webhooks, no Discord/Telegram callbacks, no reverse shells, no `/dev/tcp`. Grep hits were all legitimate: `Origin: https://evil.com` is the standard CORS test payload sent to the target, and the `api_key|secret|token|password` hits are a secrets-detection grep pattern plus GitHub dorking suggestions in the hunter script. The scope-guard design (block before scan, redact credentials in captures, enforce rate limits) matches our standing rules.

## Limits

- This is a workspace/pipeline, not a finding generator: it automates recon and scanning, but impact still has to be proven manually and reports still need the user's approval before submission.
- The 400+ tool arsenal assumes a Kali-style environment with those tools installed; this VM does not have them — use the structure and the scope-guard discipline, not the tool list verbatim.
- T3MP3ST is a separate repo and was NOT cloned here; treat its "90.1% pass@1 on XBEN" claim as the author's own benchmark, not verified.
