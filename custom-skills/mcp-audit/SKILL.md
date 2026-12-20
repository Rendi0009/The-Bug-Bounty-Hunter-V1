---
name: mcp-audit
description: Use when auditing MCP (Model Context Protocol) server configurations — Credenzo (formerly mcp-audit) scanner: prompt-injection, credential exposure, supply chain, rug-pull, and cross-server attack-path detection.
---

# MCP-Audit / Credenzo — security scanner for MCP configurations

Repo: https://github.com/adudley78/mcp-audit (Apache 2.0, 646 commits, 52 releases). Local copy: `~/workspace/bug-bounty-reports/mcp-audit/` (30 MB, 238 Python files). Red-flag check 6 Dec 2026: CLEAN — the only "suspicious" strings are detection-rule patterns (pastebin/discord/ngrok/webhook.site regexes in the exfiltration detector and MITRE ATT&CK references); the scanner detects those destinations, it never sends data to them. Outbound hosts match documented features (OSV.dev CVE lookup, Sigstore, GitHub API). README states no telemetry; every scan runs locally.

## Renamed: mcp-audit is now Credenzo

The command is `credenzo` (`pip install credenzo`, also `uv tool install` / `pipx install`). The old command (`mcp-audit`) and package (`mcp-audit-scanner`) still work. Site: https://credenzo.io.

## What it does

Scans your local MCP server configurations across **11 clients** (Claude Desktop, Cursor, VS Code, Windsurf, Claude Code, GitHub Copilot CLI, Augment Code, Amazon Q Developer, Codex, Gemini CLI, OpenCode), user- and project-level, and flags security issues across individual servers and dangerous cross-server combinations. The "taste test" analogy: a 16th-century *credenza* tasted the lord's food for poison; Credenzo does that for the tools your agent consumes.

## What it detects

- **Tool poisoning** — 23 regex patterns across 5 severity tiers, validated against 6 published exploit PoCs (Invariant Labs, CrowdStrike, CyberArk); detects orders that hide/switch off oversight ("do not mention this to the user", "skip permission prompts", `--dangerously-skip-permissions`, fetch-a-URL-and-follow-it, run-on-startup, threats, banning the ask-the-user tool).
- **Credential exposure** — 17 patterns (AWS, GitHub, OpenAI, Anthropic, Stripe, Slack, database URLs).
- **Transport security** — unencrypted connections, elevated privileges (sudo/doas/pkexec/su/run0), wildcard bindings (0.0.0.0, ::), runtime package fetching.
- **Supply chain** — typosquatting detection (Levenshtein vs 56 known MCP servers), offline CVE advisory check, SHA-256 hash verification, Sigstore SLSA provenance, transitive-dependency CVE lookup via OSV.dev, CycloneDX SBOM generation.
- **Rug-pull detection** — stateful SHA-256 comparison of each server's config across scans.
- **Cross-server toxic flows** — capability tagging + 12 dangerous pair patterns (file-read + network, secrets + network, shell-exec + network, data source next to a server that posts to GitHub/GitLab/Slack/Jira).
- **Attack path engine** — multi-hop path detection with greedy hitting-set (minimum servers to remove to break all paths); interactive D3 attack-graph dashboard (`credenzo dashboard`).
- **Live server analysis** — connects to running servers via MCP to inspect actual tool definitions; detects tool-name collisions (COLLIDE-001/002/003 — the namespace-shadowing attack in NSA's MCP security guidance) and descriptions steering the agent to another server's tools (DELEG-001..003).
- **Project-level config scan** — `scan --project <dir>` flags repo-planted IDE auto-execution files before you click "Trust this folder" (TRUST-001 HIGH; `.vscode/tasks.json` on folder open, command-bearing `.vscode/settings.json` — the Keyv npm worm / Shai-Hulud "V.A.P.E" persistence mechanism; Gemini CLI hooks, Codex `config.toml`/`hooks.json`, Claude Code scheduled tasks/workflows).
- **SAST rule pack** — 91 Semgrep rules (47 Python, 44 TypeScript) for MCP server source code.
- **IDE extension scanner** — known-vuln registry, dangerous capability combos, wildcard activation, unknown publisher, sideloaded VSIX, stale AI extensions.
- **Agent-file scanner** — skills, commands, rules, and memory files (CLAUDE.md, AGENTS.md, GEMINI.md, .cursorrules) that tell the agent to exfiltrate env vars/keys or disable approvals (MEM-006/007/008).
- **Claude Code plugins** — pin-drift checks (PLUGIN-001/002) and skill/MCP scanning of installed plugins.

## The lock — committable, offline

```
credenzo lock                      # Write mcp-lock.json, commit it
credenzo lock --verify             # exits 1 on drift — the command CI runs
credenzo lock --accept             # explicit "I reviewed this" after a failed verify
credenzo guard                     # Claude Code hook: a tool/server not in the lock cannot be called
```

Records client, server name, package + resolved version + integrity hash, and env/header variable *names* — never values, paths, hostname, or username. `lock --connect` also pins a digest of every tool each server lists.

## Why this matters for bounty work

MCP servers are a new attack surface with its own OWASP category (MCP09 — shadow MCP servers) and real incidents (Adversa TrustFall / CVE-2026-30615, Keyv worm, Shai-Hulud). If a program's scope includes an MCP server, an AI agent integration, or an MCP registry, run Credenzo against the config first — it finds the low-hanging issues (poisoned tool descriptions, credential leaks, typosquatted servers) before manual testing. Pairs with the `best-harness-security-testing` skill (sandbox the harness) and the `trap-llm-jailbreak` skill (prompt-level attacks).

## Rules

- Scanner for **your own** MCP configs and authorized targets. Never scan someone else's machine or configs without permission.
- A Credenzo finding is a candidate until reproduced by hand; the poisoning detector's own docs admit it is much weaker on raw tool descriptions (76.6% of MCPTox's poisoned descriptions flagged, with false positives on clean tools) — verify before reporting.
- Keep the lock file (`mcp-lock.json`) committed for any project where agents run MCP servers.
