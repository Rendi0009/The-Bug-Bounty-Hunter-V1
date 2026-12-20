---
name: cache-smuggling-pp-deep-cuts
description: Deep-cut complements to cbh/recon cache-poison, http-smuggling, prototype-pollution — 0.CL/TE.0/Expect desync (Kettle 2025), early-response gadgets, double-desync; cache-key injection, CPDoS, wildcard WCD, Next.js ISR/RSC cache confusion; DOMPurify/MongoDB PP gadgets, Gala-style client gadget hunting. Use after base hunt skills, own accounts only.
---

# Cache / Smuggling / Prototype Pollution — Deep Cuts

Paraphrase adaptation vetted 2026-12-17 from GitHub
(C1ph3rs3c/AI-Bug-Bounty frontier-techniques, guan4tou2/bug-bounty-vault
modern smuggling variants, elementalsouls/Claude-BugHunter catalog) and
public research (Kettle, HTTP/1.1 Must Die, Black Hat 2025; IEEE S&P 2025
Follow My Flow/Gala). No scripts installed or run, no
exfiltration/credential/remote-code patterns. X search gave no distinct
new technique. Base coverage already deep: cbh/recon/acs cache-poison +
deception (228–376 lines), smuggling (87–563), prototype pollution
(179–241) — this file only adds what those lack.

Guardrails (always): in-scope rules first, own test accounts only, manual
probing, free-only, unique cache-buster on every cache probe so real users
never get the poisoned entry, stop at first proof, severity only from
backend execution evidence (second clean client receiving the poison /
desynced response is the proof, a reflected header alone is noise).
Smuggling probes can poison shared connection pools — timing/differential
detection on own requests first, never harvest other users' traffic,
never mass-scan. No IMDS, no found credentials, no rate-limit bypass.

## Request smuggling deep cuts (2025 generation)

Classic CL.TE/TE.CL/TE.TE/H2.CL/H2.TE are in base skills. Newer class
needs no CL+TE conflict, so WAF regexes built for classic variants miss it:

- **0.CL desync:** front-end sees body length 0 (CL hidden/obfuscated),
  back-end honors CL:N and waits — the next legitimate request on the
  reused connection is consumed as body. Deadlock breaker: an
  **early-response gadget** (endpoint that replies before reading the
  body: static file, redirect, IIS reserved names con/aux/nul) frees the
  queue so the desync becomes observable on your own follow-up request.
- **TE.0:** front-end rewrites/strips Transfer-Encoding, back-end treats
  chunked body as no body (or vice versa) — probe on proxies that
  normalize TE, alongside classic patterns.
- **Expect desync:** vanilla `Expect: 100-continue` mishandled by the
  front-end (skips body) while back-end still waits = 0.CL; obfuscated
  `Expect: y 100-continue` ignored by a strict front-end regex but
  understood by a permissive back-end = CL.0 and WAF bypass.
- **V-H / H-V framing:** classify every length header as Visible/Hidden
  per layer (whitespace, casing, line-break, prefix obfuscation). A
  discrepancy is only a finding when converted to CL.0/0.CL and proven
  with own-request differential (status/timing change on the request
  after the probe, reproducible, buster-isolated).
- **Double-desync:** chain 0.CL into CL.0 to move from deadlock/400s to
  controlled prefix injection. Report the primitive + own-account proof;
  do not weaponize against other tenants.

## Cache poisoning / deception deep cuts

Unkeyed headers, fat GET, parameter cloaking, hop-by-hop, Cache Deception
Armor bypass are in base skills. Add:

- **Cache-key injection:** unescaped delimiter joining key parts lets two
  different requests collide on one entry (quote/colon delimiters in
  Origin or forwarded headers). Check debug headers (e.g. true-cache-key)
  when present; prove collision with two own URLs, buster-isolated.
- **Normalization discrepancy:** cache keys on decoded path but forwards
  undecoded (or reverse) — encoded `?`/`/` variants share a key with the
  clean URL while origin sees a different route. Pair with reflected
  marker to prove stored serving to a clean client.
- **CPDoS:** oversized/malformed header makes origin 400 but cache stores
  the error; host-port reflection (`Host: site:1337` in Location, port
  unkeyed) and 414-length redirects poison availability. Prove on a
  buster key only — never DoS the real entry; many programs exclude DoS,
  check rules before reporting.
- **Wildcard WCD:** cache-rule path/extension parsing decodes differently
  than origin, traversal escapes intended cache scope and stores an
  authenticated response under a public key. Own account A victim,
  clean client fetch is the proof; stop at own data.
- **Framework cache layers:** Next.js ISR/RSC cache-key confusion,
  missing `Vary` in framework/library caches, Unicode-normalization key
  collisions. Fingerprint framework first; test whether RSC/flight
  payload and HTML share a key, and whether auth-varying responses lack
  `Vary: Cookie/Authorization` at the framework layer even when CDN is
  correct.

## Prototype pollution deep cuts

Sources, constructor.prototype, status-reflection detection, template/
child_process gadgets, auth bypass are in base skills. Add gadget hunting:

- **Config-object fallback gadgets:** library reads `cfg.X || {}` then
  `X.check` — polluted `Object.prototype.check` flows in when app passes
  no config (DOMPurify CUSTOM_ELEMENT_HANDLING pattern: polluted
  tagNameCheck/attributeNameCheck regexes widen sanitizer). Grep bundles
  for `|| {}` config defaults whose fields gate security decisions.
- **Spawn-options gadgets:** options object fields (spawnPath/spawnArgs
  pattern in MongoDB client-side-encryption) read without own-property
  check reach child_process.spawn. Any `options.<field>` flowing into
  spawn/exec/fs paths without hasOwnProperty is a candidate gadget —
  prove locally/own account, never execute on target beyond first proof.
- **Gala-style client gadget search:** borrow valid values from the real
  page flow to satisfy format checks, then vary one polluted property at
  a time and watch DOM sinks. Manual version: pollute via query, then
  walk the app's own features (2FA, checkout, settings) checking which
  defaults flip — gadget = property the app reads but never sets.
- **Deserialization surfaces:** RSC/flight payloads, YAML/JSON merge in
  config loaders, query-string parsers with bracket notation. A PP source
  with no gadget is low/noise; severity comes from the gadget reached
  (sanitizer bypass, auth default flip, spawn options), proven end to end.
