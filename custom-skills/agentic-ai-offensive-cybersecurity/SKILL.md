---
name: agentic-ai-offensive-cybersecurity
description: Use for the Packt book's agentic offensive-security workflows in bounty hunting — MCP vulnerability report generation, MCP browser injection testing, and n8n recon/CTI automation — within each program's rules.
---

# Agentic AI for Offensive Cybersecurity (Packt book code)

Code repository for the Packt book by Orhan Yildirim. Cloned 6 Dec 2026 to `~/workspace/bug-bounty-reports/agentic-ai-offensive-cybersecurity/` (MIT license). Red-flag check 6 Dec 2026: CLEAN — no real credentials (only template placeholders like `{{ $json.apiKey }}` and the author's own n8n webhook IDs in example configs), no exfiltration, no binaries, no obfuscation. The `attacker.com` / `/etc/passwd` strings in `mcp-browser-injection-extented/index.ts` are example injection payloads — that is the tool's purpose. The 1-byte files (`mcp-browser/1`, `recon-bot/recon-bot`, etc.) are empty packaging placeholders.

## Components

- **mcp-vulnerability-reporting/** (`index.ts`, 688 lines) — MCP server that generates structured vulnerability reports: overview, specific findings, steps to reproduce, recommendations, impact, references, CVSS v3.1 scoring, markdown export ready for bounty submissions. Content is AI-generated (Claude) from the finding, not a fixed template. Setup: `npm install`, config example in `claude-desktop-config-example.json`. Most directly useful for bounty work — pairs with the `bounty-report-review` skill.
- **mcp-browser-injection-extented/** (`index.ts`, 1,757 lines) — MCP server for browser-based injection testing (SQLi, XSS, XXE, command injection payload sets). Automated testing tool — same compliance limits as `sqli-header-scanner`.
- **recon-bot/** (`Recon_Bot.json`, `Recon_Bot-completed.json`) — n8n workflow: form trigger to check an IP/domain/URL against threat-intel report history.
- **CTI/** — n8n workflows: multi-feed CVE scraper (CISA, NVD, Exploit-DB, Unit 42, Talos, PortSwigger), IOC collection, Shodan search (API key user-supplied), exposure assessment, vulnerability research agent.
- **n8n-pci-dss-segmentation-workflow/** — n8n PCI segmentation testing (nmap-based). Not relevant to bounty hunting.
- **mcp-browser/** — effectively empty (placeholder only).

## Rules

1. The report generator drafts; the user verifies. Never submit AI-generated repro steps, impact claims, or CVSS scores without checking them against the actual evidence — an invented step in a report kills credibility.
2. The injection-testing MCP server and recon-bot only run where the program explicitly allows automated testing, in scope, with your own accounts. Abusix VDP is manual-only — never run them there.
3. n8n workflows need your own n8n instance and your own API keys (Shodan, OTX, etc.). Do not reuse the author's webhook IDs or notification endpoints from the example configs.
4. User authorization (6 Dec 2026, same standing permission as the SQLi scanner): use these tools for bounty hunting only as long as it does not violate the program's rules.
