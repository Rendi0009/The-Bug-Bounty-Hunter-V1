---
name: graphql-oauth-ssrf-deep-cuts
description: Deep-cut complements to cbh-hunt-graphql/oauth/ssrf — GraphQL APQ desync, @skip/@include auth-directive bypass, directive/alias overloading; OAuth PAR/JAR, dynamic client registration, device/CIBA; SSRF multi-answer DNS rebinding and redirect method preservation. Use after the base hunt skills, own accounts only.
---

# GraphQL / OAuth / SSRF — Deep Cuts

Paraphrase adaptation from GitHub checklists (gbk99700-oss/bug-bounty-checklist
GraphQL + DNS-rebinding/SSRF chains; Falcon-Forge/PiRanha OAuthAgent;
S1N6H/Bug-Bounty-Skills OAuth/SSRF), vetted 2026-12-17: no scripts installed
or run, no exfiltration/credential/remote-code patterns. X search gave no
distinct new technique. Base coverage already in `cbh-hunt-graphql`,
`cbh-hunt-oauth`, `cbh-hunt-ssrf` (371–515 lines each) — this file only adds
what those lack. Do not duplicate their checklists.

Guardrails (always): in-scope program rules first, own test accounts only,
manual probing, free-only, stop at first proof, severity only from backend
execution evidence — a parameter/header quirk with no code/token/data impact
is noise, not a finding. Never probe cloud metadata/IMDS. Never use found
credentials. No rate-limit bypass, no mass automation.

## GraphQL deep cuts

- **APQ / persisted-query desync:** Apollo Automatic Persisted Queries —
  send `extensions.persistedQuery.sha256Hash` with no query, then register
  your own operation. If a gateway enforces an allowlist by hash, test
  whether `PersistedQueryNotFound` falls back to accepting the full ad-hoc
  query anyway (allowlist desync), and whether a hash registered for one
  operation can be replayed with different variables.
- **@skip/@include auth-directive bypass:** wrap an authz-gated field with
  `@skip(if:false)` / `@include(if:true)`, or alias it, when the field-level
  guard keys on the raw query text/field name instead of the resolved AST.
  Prove with own account A vs B: field denied plain, returned wrapped.
- **Directive overloading:** repeat a directive many times to exhaust the
  parser, or send invalid directives to fingerprint the engine
  (Apollo/Hasura/graphene) before choosing engine-specific tests. Keep
  counts small and manual — this is fingerprinting, not DoS.
- **Alias overloading as cost proof:** aliases run the same resolver N times
  in one operation, dodging per-request rate limits. Small-N timing delta
  (e.g. 1 vs 20 aliases of an own-account expensive field) is the proof;
  do not scale to DoS or brute force.

## OAuth deep cuts

- **Dynamic client registration:** check `.well-known/openid-configuration`
  for `registration_endpoint` (`/oauth/register`, `/connect/register`).
  If open, can a self-registered client get scopes/redirect URIs the real
  client cannot? Own client + own account only; a registered client alone
  is not a finding — impact is scope/redirect the program did not intend.
- **PAR/JAR pinning gaps:** Pushed Authorization Requests / JWT-secured
  requests are meant to pin exact `redirect_uri`/scope. Test whether the
  authorize endpoint still accepts plain unsigned parameters alongside PAR
  (downgrade), letting the pinned values be swapped.
- **Device / CIBA flows:** device authorization and Client-Initiated
  Backchannel Authentication endpoints — check `login_hint` enumeration,
  user-code guessing resistance (own codes only), and whether approval can
  be completed without the account holder's session. Stop at enumeration
  proof on own identifiers.
- **PKCE downgrade recheck:** start a PKCE flow, exchange the code without
  `code_verifier`, and with a wrong verifier. Accepted either way = backend
  does not enforce PKCE, even if the UI sends a challenge.

## SSRF deep cuts

- **Multi-answer DNS:** serve two A records (public + internal-looking) for
  an own domain; a validator may check the public answer while the fetch
  connects to the other — no TTL race needed. Prove with an own-controlled
  listener, never a real internal service or metadata endpoint.
- **TTL=0 + cache-pin:** low-TTL flipping public→own-listener, forcing
  re-resolution via connection close. Show check passing, then connection
  landing on the second answer.
- **Redirect method preservation:** allowlist checks the first URL; your
  server 301/302/307-redirects onward. 307 preserves method+body — test
  whether the fetcher re-validates each hop or only the first.
- **TOCTOU widening:** latency between check and fetch (slow first byte,
  redirect chain on own server) widens the rebinding window; a few manual
  attempts, not parallel flooding.

## Reporting bar

Each deep cut needs the same proof as the base skills: own-account request
and backend response showing the boundary crossed (field returned, code
exchanged, connection landed on own listener). Frontend behaviour,
parameter presence, or a checklist hit alone is never severity.
