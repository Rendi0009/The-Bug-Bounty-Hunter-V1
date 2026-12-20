---
name: openai-chatgpt-apps-reference
description: Build, scaffold, refactor, and troubleshoot ChatGPT Apps SDK applications combining an MCP server and widget UI. Adapted reference from openai/skills chatgpt-apps (commit 49f948f), vetted text-only 14 Dec 2026. Docs-first workflow, archetype classification, tool planning, MCP Apps bridge, CSP metadata, validation contract.
---

# ChatGPT Apps (adapted reference)

Source: github.com/openai/skills `skills/.curated/chatgpt-apps`, commit 49f948f.
Upstream files were read as text only; the scaffold script was NOT copied or run.
This is an adapted methodology summary, not a copy of upstream files.

## Vet notes
- Contents: SKILL.md, 7 reference docs, agents/openai.yaml, LICENSE, and one Node scaffold script (`scaffold_node_ext_apps.mjs`, ~92K total).
- Script (read only): writes a local Node + `@modelcontextprotocol/ext-apps` starter (package.json, tsconfig, widget.html, src/server.ts) into a chosen output dir; refuses non-empty dirs without --force. No credential/env reading, no network calls in the scaffold script itself.
- Cautions adapted out / guardrails:
  - Generated server template uses permissive CORS (`Access-Control-Allow-Origin: *`) — tighten before any real deployment.
  - Local testing via public HTTPS tunnel (e.g. ngrok) exposes the dev server — only with explicit user approval, never with secrets/data.
  - Installing generated dependencies / publishing a ChatGPT app can involve accounts, org verification, and possibly paid hosting — free-only rule applies; confirm before any signup, submission, or paid step.
  - Secrets stay in env/secret manager, never in repo or chat.

## Core methodology
1. **Docs-first**: fetch current Apps SDK docs (build/mcp-server, build/chatgpt-ui, build/examples, plan/tools, reference; quickstart for new apps; deploy/submission only for launch) before generating code; prefer current docs over older repo patterns; cite doc URLs used.
2. **Classify archetype first** (one primary): `tool-only`, `vanilla-widget`, `react-widget`, `interactive-decoupled`, `submission-ready`. Infer smallest fitting shape; escalate to submission-ready only on explicit public-launch ask.
3. **Plan tools before code**: one job per tool; descriptions start with "Use this when..."; explicit machine-friendly inputs; decide data-only vs render-only vs both; accurate annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`, `idempotentHint`). Connector-like/data-only apps default to standard `search` + `fetch` tools.
4. **Starting point order**: official OpenAI examples > version-matched `@modelcontextprotocol/ext-apps` examples > local fallback scaffold. Copy smallest matching example, strip demo code, reconcile with current docs. Don't build large custom scaffolds when a close example exists.
5. **Architecture**: minimal demo for prototypes; decoupled data/render for production — data tools return reusable `structuredContent`, render tools attach `_meta.ui.resourceUri` (+ optional `openai/outputTemplate`). Keep `structuredContent` concise; large/widget-only payloads go in `_meta`.
6. **MCP server**: register widget resource with MCP Apps UI MIME type; clear tool names/schemas/titles/descriptions; intentional `structuredContent` (model+widget), `content` (narration), `_meta` (widget-only); idempotent handlers or document non-idempotency.
7. **Widget UI**: MCP Apps bridge first (listen `ui/notifications/tool-result`, render from `structuredContent`, `tools/call` for widget-initiated calls, `ui/update-model-context` only when UI state should change model context). `window.openai` only for ChatGPT compatibility/extensions (callTool, sendFollowUpMessage, openExternal, requestDisplayMode, theme/locale/displayMode globals). Wrapper helpers in examples are implementation details — map back to canonical bridge/window.openai surface.
8. **Metadata & security**: deliberate `_meta.ui.csp` with exact `connectDomains`/`resourceDomains`; `_meta.ui.domain` for submission-ready; `prefersBorder`; avoid `frameDomains` unless iframe embeds are core.
9. **Interactive state**: snapshots + monotonic event tokens (`stateVersion`, `resetCount`), idempotent retry-safe handlers, structuredContent/_meta partitioning, bridge-first updates.
10. **Minimum working repo contract**: shape matches archetype; reachable `/mcp` endpoint; accurate tool descriptors/annotations/UI metadata; search/fetch shapes where relevant; correct bridge usage; local run/check commands included; state explicitly what validation was and was not run.
11. **Validation ladder**: static contract review → syntax/compile checks → local `/mcp` health check → MCP Inspector descriptors/rendering → ChatGPT developer-mode test via HTTPS tunnel (approval-gated) → retry/idempotency checks.
12. **Production/submission** (only when asked): stable public HTTPS (no tunnel), streaming preserved, secrets outside repo, logging/latency/error observability, re-test in developer mode; submission needs org verification, privacy policy, support contact, test prompts, review-safe demo credentials if auth.

## Output order for scaffold work
Archetype + why → tool plan/architecture → starting point + why → doc URLs used → file tree → implementation → validation performed → local run/test steps → deployment guidance if relevant → submission checklist if public → risks/gaps.
