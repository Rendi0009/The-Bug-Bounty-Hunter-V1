---
name: best-harness-security-testing
description: Use when choosing or hardening an AI harness for security testing — the multi-harness stack (Claude Code / Codex / Cline), the benchmark evidence, and the isolation rules for running agents on hostile input.
---

# Best Harness for Security Testing

Source: Abhishek Meena, 1 Oct 2026 (Freedium export). PDF: `~/workspace/bug-bounty-reports/learning/best-harness-security-testing.pdf`.

## The thesis

There is no "best harness." There is a best harness **for the job in front of you at 2 AM**. A harness is the scaffolding around a model: the agent loop, the tools it can call (shell, files, nmap, Burp), the sandbox, the permission model, and the context files (CLAUDE.md, skills, MCP servers). Claude Code, Codex CLI, Cline, Cursor, Aider, Gemini CLI, Copilot CLI are all harnesses — the model is the brain, the harness is everything else.

## The evidence harness choice matters

- **InterCode-CTF**: specialized security scaffolds scored **29%**; plain general-purpose coding agents with ordinary tool access scored **95%**. Same models, same tasks — a 66-point swing from the harness alone.
- **CyberGym** (1,507 real-world CVEs, write a PoC from description + source): the best model-and-harness combos manage only **~20%**. Harness choice is an independent variable from model choice, and nothing takes any model past ~20% on real CVE reproduction.

## Why the community standardized on Claude Code

- Joseph Thacker (rez0) and JD's autonomous "hackbot" on Claude Code with custom skills: **126 vulnerabilities in ~5 months (H1 2026), 70% High or Critical**, including a Google Partner Platform takeover and a **$15,000 one-click account takeover**.
- Ecosystem built for it first: Caido's AI skill ("coding agents like Claude Code"), PortSwigger's official Burp Suite MCP BApp, GhidraMCP (10k stars), `ctf-skills` pack (11 CTF disciplines into `.claude` with one command: `npx skills add ljagiello/ctf-skills`).
- Culture fit: hunters live in tmux; Claude Code is a terminal harness. Eric Chiang spent a month of spare time with Claude Opus on SAML libraries and found **four full authentication bypasses** (seven other researchers independently found the same Authentik bug at the same time).
- Autonomous agent XBOW hit **#1 on HackerOne's US leaderboard** with roughly **1,060 auto-submitted findings**.

## Where the consensus breaks

- **Refusals**: Claude rejects requests on authorized targets; community routes around it. Hunters keep Claude Code for the main hunt and switch to **Codex CLI for PoC work Claude refuses** ("Codex can be persuaded with CTF framing"). Anthropic's Cyber Verification Program still flags authorized bounty work mid-session.
- **Cost**: real agentic hunting on Claude Code effectively needs the **$100–200/month Max plan** (spring 2026 usage crisis: sessions "burning out in minutes", limits hit "way faster than expected", postmortem blamed a caching bug). Codex is included in the **$20 ChatGPT Plus** plan — one user measured the same task at ~30% of Claude's 5-hour limit vs 3% on Codex Pro.
- **Rubber stamp**: Claude Code users approve **93% of permission prompts** — the human in the loop is a rubber stamp, not a control.
- **Wrong shapes**: Aider has no MCP support and no tool-use agent loop (exploit-writing assistant, not a security harness). Windsurf was absorbed into Devin. Gemini CLI's consumer product was killed June 2026 (herded to Antigravity) — don't build on a dead product.

## The 2 AM framework — match the harness to the job

- **Recon and hunting**: Claude Code.
- **PoC Claude refuses to write**: Codex CLI.
- **Air-gapped or client-sensitive work**: Cline with a local model.
- **Free experimentation**: Gemini CLI until the workflow is validated.
- The real 2026 stack is multi-harness: "It's not Codex vs Claude vs Gemini — use them all."

## Every harness has been pwned — sandbox the thing you hack with

- "Comment and Control": an injected GitHub issue title/comment got Claude Code, Gemini CLI, and GitHub Copilot agents to **leak API keys into public outputs**.
- RyotaK found **eight ways to pwn Claude Code**, including permission-filtering flaws via indirect prompt injection (**CVE-2025-66032**).
- "Clinejection": issue-title injection against Cline's own AI issue-triage bot poisoned GitHub caches and shipped a **compromised npm release**.
- Pillar Security found **sandbox escapes** across Cursor, Codex CLI, Gemini CLI, Antigravity: files an agent writes inside the sandbox get executed by trusted tools outside it.
- Simon Willison's rule: **an AI classifier is not a security boundary. Only deterministic isolation is.** Run the harness the way you'd want targets to run untrusted code: **disposable container, per-task API keys, restricted network egress, no credentials on the box where the agent reads untrusted input. Never let tools that read hostile input and tools that hold your secrets share one context window.**

## Rules

- Pick the harness by the job, not by loyalty. The hunters winning with AI stopped being loyal to any one of them.
- Demand benchmarks, not vibes: the InterCode-CTF 29%→95% swing is the kind of receipt that matters.
- Isolation is non-negotiable when the agent ingests hostile input (malicious repos, attacker-controlled responses, CTF binaries, untrusted web content) — that is exactly the input class you'd never open without a VM.
- Human validation before any finding is reported, always (standing rule) — automation finds candidates, people confirm them.
