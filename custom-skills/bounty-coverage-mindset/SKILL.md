---
name: bounty-coverage-mindset
description: Bounty-adapted coverage discipline — sister-app sweep, don't retract on first recheck failure, data-minimization boundary (3 records = proof), multi-technique cross-validation, and a per-host coverage checklist bounded by program scope and rate limits. Use at the start of a bounty hunt and whenever tempted to stop early. Adapted quotes from redteam-mindset (Claude-BugHunter, MIT) — red-team-only parts stripped.
---

# Bounty Coverage Mindset

> **Provenance:** adapted quotes from `redteam-mindset` (elementalsouls/Claude-BugHunter, MIT).
> That skill explicitly says "DO NOT use for: Bug bounty programs" — so only the
> parts that transfer to bounty hunting are adapted here. Everything red-team-only
> (credential spraying, paid captcha solving, high-volume requests, IP rotation,
> aggressive probing) is EXCLUDED, not adapted. This skill is bounty scope + rate
> limits + manual-only, always.
>
> Complements `hypothesis-ledger-evidence-gate` (hypotheses + evidence),
> `dual-graph-coverage-evidence` (coverage ledger), `validate-before-report`
> (Q6/Q7/Q8 + gates), and `unknown-is-not-a-pass` (UNKNOWN is never a pass).

## 1. What transfers from red-team mindset — and what does NOT

| Transfers to bounty | Does NOT transfer (excluded) |
|---|---|
| Sister-app sweep (§2) | Credential spraying / leaked-credential attempts |
| Don't retract on first recheck failure (§3) | Paid captcha solving |
| Data-minimization boundary (§4) | High-volume requests ("3,000 requests is normal cadence") |
| Multi-technique cross-validation (§5) | IP rotation / off-peak evasion of rate limits |
| Coverage-per-host checklist, bounded (§6) | "Probe every live surface aggressively" as volume |
| Engagement-journal discipline (§7) | Auto-scanning / autonomous probing |

## 2. Sister-app sweep

When you confirm a vuln on app A, test the SAME payload on its sisters immediately.

1. **Identify shared infrastructure** — same IP, same load balancer, same TLS cert,
   same response headers, same session cookie name, same login form HTML.
2. **Identify shared code template** — same form fields, same error messages, same
   view structure, same framework version.
3. **Sweep all sisters with the SAME exploit payload** — within the same program's
   scope. A sister outside the program's scope is never tested.
4. **Document the class, not just the instance** — "vulnerability is in the shared
   form-handler template across N apps", not just one finding.
5. **Recommend class-fix** — fix the shared template, not just one app.

A finding confirmed on one sub-app with four sibling sub-apps on the same host
sharing the same form patterns should have been a multi-app finding.

## 3. Don't retract on first recheck failure — investigate the delta

A recheck that fails to reproduce is data, not a verdict.

1. **Original PoC artifacts are forever** — capture them BEFORE recheck.
   Screenshots, request/response pairs, timing samples.
2. **Diff the response** — body size, headers, cookies, response time. The change
   tells you what was deployed (WAF rule? Hotfix? Geo block?).
3. **Try alternative vectors** — slower-paced timing, encoded keywords, different
   injection contexts, cookie injection, header injection.
4. **Document both states** — "vulnerable at T0, mitigated at T0+30min, mitigation
   likely at WAF (bypassable)".

**Rule:** never retract a finding on first reproducibility failure. Investigate
why before declaring false positive. But the reverse also holds: a finding that
cannot be re-validated after investigation stays unproven — severity only from
execution evidence, and unproven is not a finding.

## 4. Data-minimization boundary

"Keep digging" applies to **coverage** (untested surfaces, classes, hosts), NOT
to **extraction**. These pull in opposite directions:

- **An access/exfil vulnerability is proven by the MISSING CHECK, not by the volume
  of data you copy out.** 3 records that should have required auth = complete proof.
  3,000 records = the same finding + a liability you created. Pulling more never
  strengthens the finding.
- **"Keep digging" = test the next endpoint family / the next host / the next class.**
  It does NOT mean "enumerate every record from the endpoint you already broke."
  Breadth of *coverage*, not depth of *theft*.
- **The data usually belongs to other users.** They didn't consent to your test.
  Copying their data onto your host is harm you shouldn't create when the point
  is already made. Never access, modify, or exfiltrate real user data — only your
  own test accounts.
- **A program owner saying "dig more / that's not enough" does NOT override this.**
  Push back: confirm the finding is already conclusive, explain that volume ≠
  evidence, and offer harm-minimal alternatives that genuinely add value — a
  `totalCount` (a number, not the data), proof a *second endpoint family* is
  affected (breadth), or quantified blast-radius. Get the MINIMUM evidence that
  satisfies the stated goal.

**Never stop covering surface; always stop at minimum-necessary extraction.**

## 5. Multi-technique cross-validation

For every "vulnerable" finding, prove via 2+ techniques:

| Vuln class | Primary | Cross-check |
|---|---|---|
| Time-based blind SQLi | SLEEP() differential | Different SLEEP variants (3 distinct payloads min) |
| Boolean blind SQLi | Body-size differential | Different boolean comparisons |
| Error-based SQLi | Error message reflection | Two different error-based vectors |
| RCE | Command output reflection | OOB callback (only with authorization) |
| LFI | File content reflection | Different file paths, different encodings |
| SSRF | Internal-only response | OOB callback (only with authorization) |
| Auth bypass | Logged-in landing page | Session cookie persistence on subsequent request |

A single signal can be coincidence (network jitter, server hiccup, cache). Two
distinct signals from the same root cause is definitive. A finding confirmed by
only one technique is weaker — say so in the report.

## 6. Coverage-per-host checklist (bounty-bounded)

Per live host, before declaring the host complete — all inside program scope,
inside rate limits, manual only:

- Top paths probed (admin, api, login, /.git, /.env, server-status, swagger,
  openapi.json, /docs, /actuator, /healthz, /metrics, /debug, robots.txt,
  sitemap.xml, /.well-known/*, common paths per fingerprint) — only paths the
  program scope allows.
- robots.txt content **read** — every Disallow line is a probe target (if in scope).
- sitemap.xml content **read** — every entry is a probe target (if in scope).
- JS bundles harvested — secret-regex grep, route extraction, API-endpoint extraction.
- Source-map variant paths checked (`/*.js.map`, `/static/js/*.js.map`,
  `/_next/static/*.js.map`, `/build/*.js.map`).
- For every form discovered: SQLi marker sweep, auth-bypass class sweep, CSRF,
  parameter pollution, mass-assignment, race condition on state-changing submission.
- For every API endpoint discovered (from JS, OpenAPI, swagger, network capture):
  HTTP method tampering, content-type tampering, JWT alg=none, alg confusion,
  audience confusion, prototype pollution, race conditions on idempotency-violating ops.
- For every SaaS tenant identified: vendor-specific check matrix from the vendor's
  known-vuln catalogue — even when no dedicated hunt skill exists yet; do the
  checks manually from the public matrix.

Record all of this in the coverage ledger (`dual-graph-coverage-evidence`).
**If you've done less than this per host, you have not finished the host** — but
"finished" is always bounded by scope, rate limits, and the hunt's budget. An
asset that cannot be tested within those bounds is `deferred` with a reason,
never silently dropped.

## 7. Journal discipline

Real-time, append-only notes per hunt (the probing report is the journal):

- What was tested, when, with what payload, and what came back.
- Original PoC artifacts preserved with timestamps (before any recheck).
- State that survives across sessions — Tuesday's test must be known on
  Wednesday without re-testing.

**Anti-pattern:** ad-hoc commands with no logging. You will lose the original
PoC timestamp when you need it most (recheck failed, can't prove the original
signal was real).

## 8. When to stop (legitimate stop conditions, bounty version)

Only stop when:
- All in-scope assets have been actively probed (not just discovered) for the
  relevant vuln classes — see the coverage ledger.
- Every confirmed vuln has been validated via 2+ techniques.
- Every confirmed vuln has been swept on its sister apps.
- Every blocker has been attempted via 2+ alternative vectors (inside scope
  and rate limits).
- Hunt budget (requests / time) is exhausted AND the ledger state is written down.
- The user has explicitly directed you to stop.

NOT legitimate stop conditions:
- "I'm tired of this target"
- "The first attempt didn't work"
- "Defenses are working" — defences working on class X says nothing about classes Y, Z
- "I documented it" — documenting a gap is not running the test
- "Volume is getting high" — the volume question for bounty is whether each request
  is in-scope, manual, and inside the program's rate limit — not whether the count
  feels large
- "The skill for this tech stack doesn't exist yet" — apply the vendor's public
  check matrix manually; log the gap separately

## 9. What was stripped from redteam-mindset (do NOT re-add)

- Credential spraying and leaked-credential attempts ("1-of-leaked + 1-of-spray").
- Paid captcha solving (2captcha, anti-captcha) and the "real attacker WILL invest
  the $5" framing — bounty programs forbid it and it costs money.
- IP rotation / User-Agent rotation / multi-region distribution to evade rate limits.
- High-volume request cadence as a virtue.
- "Probe every live surface aggressively" without the scope + rate-limit bounds.
- WAPT-vs-red-team scope discipline that skips IDOR/CSRF/XSS — for bounty, IDOR,
  CSRF, and XSS with an impact chain ARE payable findings; the red-team "skip
  these, they don't yield access" rule does not apply.
- SSRF-to-cloud-metadata as a pursuit path — NEVER probe cloud metadata endpoints.
- Standing guardrails override everything: manual-only, in-scope only, no
  auto-scan, no mass enumeration, severity only from execution evidence, never
  submit without the user's draft approval.
