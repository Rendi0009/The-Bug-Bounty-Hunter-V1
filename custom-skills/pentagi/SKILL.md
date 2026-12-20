---
name: pentagi
description: Use as a reference for PentAGI — a self-hosted, fully autonomous multi-agent penetration testing system (Go backend, React frontend, Docker) — its architecture, LLM providers, and safety boundaries.
---

# PentAGI — fully autonomous AI pentesting system

Repo: https://github.com/vxcontrol/pentagi (MIT, 35,735 stars, 5,836 forks, created Jan 2025, 996 commits, 10 releases). Local copy: `~/workspace/bug-bounty-reports/pentagi/` (155 MB, 1,785 files: Go backend, React frontend, Docker). Red-flag check 6 Dec 2026: CLEAN — no hardcoded keys, no webhooks, no exfiltration; the only credential-like strings are e2e test fixtures (e.g. `e2e-password`, `NewPass1!abc` in `frontend/e2e/`), and backend hosts are internal services (graphiti, langfuse-web, embedder) plus legitimate LLM provider endpoints (e.g. dashscope-us.aliyuncs.com).

## What it is

A self-hosted multi-agent system that runs penetration testing tasks autonomously. Unlike a Claude Code plugin, this is a full platform you deploy yourself: web UI, flows/templates, an Assistant view to steer an active flow, flow-scoped files, GraphQL + REST APIs, and observability.

## Architecture

- **Backend (Go)** + **frontend (React)**, deployed with Docker Compose.
- **Multi-agent orchestration** with task planning (beta), a global summarizer + assistant summarizer, execution monitoring, tool-call limits, and a reflector.
- **Knowledge graph**: Graphiti integration (Neo4j) for memory across flows; embeddings via configurable providers; PostgreSQL/pgvector storage.
- **Observability**: Langfuse integration; separate compose files for observability and Graphiti.
- **Security settings**: agents run in Docker containers — the README has a section "Giving Agents Docker Without Giving Away the Host" (do not give the agent uncontrolled host Docker access); multi-tenancy via `TENANT_ID`; Podman rootless/rootful supported.
- **Testing tooling**: `ftester` (function testing), `etester` (embedding tester), agent test groups and types, LiteLLM proxy support.

## LLM providers

OpenAI, Anthropic, Google Gemini, AWS Bedrock, DeepSeek, GLM, Kimi, Qwen, MiniMax, Mistral, xAI (Grok), Azure OpenAI, Ollama (local or cloud), plus custom providers. API keys are configured via environment variables — never commit them.

## How it relates to the bounty workflow

PentAGI is the autonomous end of the spectrum (compare `claude-bounty-workflow` — Claude Code pipeline with human validation at every step — and `best-harness-security-testing` for harness selection). It can run recon and testing flows on its own, but the same rules apply: scope is a hard boundary, and every candidate finding must be validated by a human before reporting.

## Rules — hard limits

- **Authorized targets only.** PentAGI's autonomy makes scope discipline more important, not less: define the target and scope in the flow before starting, and never point it at anything outside an authorized program.
- **Isolation**: run it in Docker as documented; per the `best-harness-security-testing` skill, the harness reads hostile input (target responses, repos, binaries) — disposable container, per-task keys, restricted egress, no credentials on the agent's box.
- **Human validation**: autonomous output is a candidate until a person reproduces it. Never auto-submit PentAGI findings to a program.
- **Keys**: LLM provider keys live in environment variables / `.env` (`.env.example` is the template) — never in the repo, never in chat.
- This VM has no Docker runtime verified for PentAGI; deploying it is a separate setup task, not something to attempt mid-hunt.
