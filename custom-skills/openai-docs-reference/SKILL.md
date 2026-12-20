---
name: openai-docs-reference
description: OpenAI Docs — authoritative current guidance from official OpenAI documentation. Use when user asks how to build with OpenAI products/APIs, Codex itself, choosing latest model, or model/prompt upgrade guidance. Adapted summary of openai/skills .curated/openai-docs (Apache-2.0); scripts not copied.
---

# OpenAI Docs (reference)

Source: github.com/openai/skills `skills/.curated/openai-docs`, commit 49f948f (23 Jun 2026). Adapted summary, not upstream copy.

## Source priority
- Official OpenAI docs are source of truth; avoid speculation, never invent pricing/availability/parameters/breaking changes.
- Non-Codex docs: search then fetch the relevant official page before answering (developers.openai.com / platform.openai.com only for fallback web search); cite sources, paraphrase, short quotes.
- API reference/schema/required-field: verify API shape from official reference alongside guide.
- Model selection / latest / default: fetch https://developers.openai.com/api/docs/guides/latest-model.md first; bundled references are fallback only, disclose fallback use.
- Preserve explicit target: if user names a model (e.g. "migrate to GPT-5.4"), keep it even if newer exists; mention newer only as optional.
- Codex self-knowledge: Codex manual first (https://developers.openai.com/codex/codex-manual.md), then narrow official docs gap-fill, then bounded uncertainty. Do not widen to unofficial sources for public product answers. Undocumented/private-looking labels: answer from public docs + bounded uncertainty.

## Workflow
1. Classify: general docs lookup, model selection, model-string upgrade, prompt upgrade, or broader migration.
2. General lookup: compact title-like query (2-6 terms), fetch best page/section, answer with concise citations.
3. Model/prompt upgrade: prefer current remote guidance; keep changes narrow and behavior-preserving; prompt-only when possible.
4. Leave historical docs, examples, eval baselines, fixtures, comparisons, pricing tables, alias/low-cost fallback paths, ambiguous older usage unchanged unless user explicitly asks; list as confirmation-needed.
5. Keep SDK/tooling/IDE/plugin/shell/auth/provider migrations out of model+prompt upgrade unless explicitly asked. API-surface/schema rewiring beyond literal model-string + prompt edits = blocked/confirmation-needed.
6. If pages differ, call out difference and cite both. If docs vs verified current-session behavior conflict, state conflict first.

## Codex surface map (smallest surface matching scope)
- Prompt/thread: one-off constraints. AGENTS.md: durable repo conventions. Project .codex/config.toml: trusted-repo settings. Global config: personal defaults. Skill: reusable workflow. Plugin: installable bundle. MCP/connector: live external/private data. Automation: scheduled/follow-up. Hook: lifecycle enforcement.
- Split mixed-scope requests instead of forcing one answer.
- API key auth does not imply ChatGPT/cloud/connector access; diagnose layer by layer (installed/enabled, authorization, MCP setup, workspace policy, restart expectations).

## Guardrails (adapted)
- Upstream scripts (`fetch-codex-manual.mjs`, `resolve-latest-model-info.js`) not copied/run: they fetch developers.openai.com (curl fallback, proxy/tmp env). Fetch official URLs directly with normal tools instead.
- Do NOT auto-install MCP servers (`codex mcp add ...`) or escalate permissions to do so; only with explicit user approval. Free-only rule: API usage/model upgrades may incur cost — confirm before paid calls.
- Memory is context, not source for current external facts; explicit prompt instructions win.
