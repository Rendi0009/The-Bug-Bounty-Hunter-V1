---
name: agent-connector-launch-kit-reference
description: Build and submit a small API-backed agent connector (Meta Muse or similar) from a Cloudflare Worker starter — HTTPS OpenAPI surface, health/support/privacy/terms pages, connector metadata, security defaults (size limits, JSON errors, SSRF URL guard), static readiness checks, and submission preparation. Adapted summary of camirian/agent-connector-launch-kit (MIT); upstream scripts not copied or run.
---

# Agent Connector Launch Kit (reference adaptation)

Source: github.com/camirian/agent-connector-launch-kit, commit 61c0d6a (12 Nov 2026), MIT, ~224K, 18 files. Not an official Meta project/SDK, no certification or approval guarantee. Vetted text-only 14 Dec 2026; nothing installed, deployed, or run.

## When to use

User wants to expose a small, low-consequence API capability to an AI-agent platform (e.g. Meta Muse connector submission) or wants a clean HTTPS/OpenAPI starter to replace with real logic. For connecting Muse to an existing third-party service instead, use the system `custom_connector_setup` skill — that is the opposite direction.

## Shape of the starter

- Cloudflare Worker, standard Web APIs, zero runtime dependencies; Node 20+ for local work, Cloudflare account only for deploy.
- Routes: `GET /` landing, `GET /health`, `GET /openapi.json`, one structured JSON action (`POST /api/example` echo + Unicode count in the template), `GET /support`, `GET /privacy`, `GET /terms`.
- `connector.json` metadata (name, developer, product/API/OpenAPI/docs/support/privacy/terms URLs, example prompts, payments, authentication, version, routes) — an organizational format, NOT an official platform schema. Replace every `YOUR_*` placeholder before deploy; keep metadata, deployed routes, and OpenAPI in sync.
- 512×512 SVG icon template; privacy/terms/support page templates that must be rewritten for the real service, data flows, and jurisdiction.

## Security defaults to keep

- HTTPS enforced (localhost allowed for dev); 16 KiB request limit, 64 KiB response limit, 8s outbound timeout constant.
- JSON content-type validation on the action; consistent error shape `{ "error": { "code", "message" } }`; `cache-control: no-store` on JSON.
- `isUnsafeExternalUrl()` guard before any outbound fetch: blocks non-http(s), localhost, cloud metadata hosts/IPs, loopback, RFC1918, link-local, CGNAT, IPv6 loopback/ULA/link-local/IPv4-mapped. It is NOT a complete network policy: validate every redirect target, resolve DNS safely (rebinding), bound timeout and response bytes. Never probe cloud metadata/IMDS.
- No database, credentials, auth, billing, or arbitrary outbound fetch in the starter. Add auth only when the capability requires it and document the scheme in OpenAPI + metadata. Secrets go in Wrangler secrets / deployment secret store, never in repo, client code, tests, or logs.

## Build → validate workflow

1. Define input/output schemas first; keep validation errors in the structured shape.
2. Replace the example logic with a harmless capability; align route contract, validation, limits, OpenAPI, metadata, landing page.
3. Tests for valid input, malformed input, size limits, main failure modes.
4. Static readiness check (metadata fields present + HTTPS, icon 512×512, OpenAPI parses, metadata routes == OpenAPI routes); live mode read-only by default (GET health/openapi/pages), mutation probe only with explicit opt-in on an authorized local/synthetic target.
5. Deploy a disposable instance, re-run readiness check against it, then review the platform's live submission form yourself.

Flow: BUILD → STATIC VALIDATION → SAFE LIVE TESTING → EVIDENCE. Readiness/test tools are not platform certification or approval predictors.

## Muse submission prep (anecdotal, verify live)

Notes based on one observed September 2026 submission: overview asked connector name, company/developer, product website, example prompts, icon, payment category, contact, support, privacy, terms; technical section asked connection type, Raw API path, API URL, OpenAPI URL, documentation, access requirements, authentication. Keep support/privacy/terms reachable without auth, prompts mapped to documented behavior, payment/auth declared accurately. Meta may change the form anytime — always verify the live form and current Muse connector docs before submitting; do not treat these notes as requirements.

## Guardrails (ours, override upstream)

- Do NOT run the optional `connector-test` wrapper without separately vetting Connector Testbench: it pip-installs code from a pinned Git tag (`camirian/connector-testbench@v0.1.0`) into a venv and spawns it. Pinned tag is good practice, but it is still remote code execution — vet first, explicit user go-ahead, SAFE_READ_ONLY targets only (GET/HEAD/OPTIONS; mutations discovered, not executed).
- Deploy (`wrangler login`/`deploy`) touches the user's Cloudflare account: only on explicit user instruction, never as part of local verification. Free-only: skip the author's paid assistance offers ($250 Fast Lane / $750 Launch Sprint in README).
- Upstream AGENTS.md guidance (use Cloudflare skills/docs, keep credentials server-side, no deploy during local verification) is sound and adopted here.
- If the capability grows beyond low-consequence (auth, payments, personal data, arbitrary URL fetch), stop and re-threat-model before building; severity/impact claims need execution evidence, not template defaults.
