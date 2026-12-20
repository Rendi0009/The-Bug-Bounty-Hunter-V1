---
name: openai-security-best-practices
description: "Language/framework-specific security best-practice review (Python Django/FastAPI/Flask, JS/TS Express/Next.js/React/Vue/jQuery/general frontend, Go backend). Use only when user explicitly asks for security best practices, a security review/report, or secure-by-default coding help in those stacks."
---

# Security Best Practices (adapted summary)

Source vetted 14 Dec 2026: openai/skills `skills/.curated/security-best-practices`, commit 49f948f, Apache-2.0. Upstream is documentation-only (SKILL.md + 10 framework reference specs, no scripts). This file is an adapted summary, not a copy; consult upstream references directly when deep framework detail is needed.

## When to use
- Explicit security best-practice guidance, security review/report, or secure-by-default new code.
- Supported stacks: Python (Django, FastAPI, Flask), JavaScript/TypeScript (Express, Next.js, React, Vue, jQuery, general frontend), Go backend.
- Not for general code review, debugging, or non-security tasks.

## Workflow
1. Identify ALL languages/frameworks in scope from repo evidence (manifests, imports, config) — frontend and backend separately.
2. Load only the matching framework guidance; if none matches, say concrete guidance is unavailable and fall back to well-known secure-coding principles, clearly labelled.
3. Three modes: (a) write secure-by-default code, (b) passively flag only high-impact issues while coding, (c) full report on request.
4. Report: executive summary first, findings grouped by severity with numeric IDs, file:line evidence, one-sentence impact for criticals. Save to a markdown file the user chooses/agrees.
5. Fixes: only after user reads report and agrees; one finding at a time, minimal production-safe change, explain why, check regressions, follow project's test/commit flow.

## Guardrails (non-negotiable)
- Evidence-based findings only: cite file paths, line numbers, config values. Severity from proven impact/reachability, never from pattern appearance alone.
- Never request, output, log, or commit secrets (keys, passwords, cookies, tokens, credentialed URLs).
- Never "fix" security by disabling protections: no turning off auth/CSRF/CSP/escaping/TLS verification, no wildcard CORS with credentials, no token-in-localStorage shortcuts.
- Honest uncertainty: controls possibly in infra (proxy/WAF/CDN/platform) are "not visible in app code; verify at runtime/config", not findings.
- Frontend checks are never an authorization boundary; backend must enforce ownership/permission on every object access.
- Public resource IDs: prefer long random IDs over small auto-incrementing ones where enumeration matters.
- TLS/cookies: don't flag missing TLS in local dev; set Secure cookies only where TLS actually terminates; recommend HSTS only with full understanding of lockout risk.
- Project-documented overrides: note them, document the reason, don't silently fight or silently comply.
- Bug-bounty use stays manual-only within program rules; this skill is defensive review guidance, not an autonomous scanner and not authorization to probe targets.
