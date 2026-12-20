---
name: validate-before-report
description: Pre-submission validation delta — Q6 prove-impact-beyond-possible (downgrade not kill), Q7 never-submit list, Q8 identity check (session A/B, anonymous repro, stale-cred repro, both directions), 4 pre-submission gates, kill signals, and conditionally-valid chain table. Use BEFORE writing any bounty report draft. Complements hypothesis-ledger-evidence-gate (whose 7-question gate is the RedCat version — Q6 economic viability, Q7 public). Adapted from Agentic-Bug-Hunter triage-validation (awarexone, MIT).
---

# Validate Before Report

> **Provenance:** adapted from Agentic-Bug-Hunter `skills/triage-validation/SKILL.md`
> (awarexone/Agentic-Bug-Hunter, MIT) — the delta over the RedCat 7-question gate
> already in `hypothesis-ledger-evidence-gate`. This skill adds what that gate
> does NOT have: Q6 prove-impact, Q7 never-submit, Q8 identity check, the 4
> pre-submission gates, kill signals, and the chain-required table.
> Manual, single-target, program-scope only. No submission without the user's
> draft approval — this tool's own rule, and ours.

## 1. The delta — what the RedCat gate misses

The RedCat gate (Q1 right-now-usable, Q2 impact list, Q3 in-scope root cause,
Q4 admin, Q5 known/accepted, Q6 economic viability, Q7 public) is necessary
but not sufficient. Run these three extra checks before any draft:

### Q6: Prove impact beyond "technically possible" — DOWNGRADE, not kill
- XSS → show actual cookie theft / session hijack, not `alert(1)`.
- SSRF → hit an internal endpoint that RETURNS data, not just a DNS ping.
- SQLi → show actual data exfil from a real table, not just an error message.
- IDOR → show the other user's actual data in the response, not just 200.
- If you can only show "technically possible" → **downgrade severity**, do not kill.
  (RedCat Q6 is economic viability — run both: viable AND proven.)

### Q7: Known-invalid bug class — check the NEVER SUBMIT list (§3)
If it is on the list without a chain → **KILL IT.**

### Q8: Identity check — which session found this, and does it survive?
For ANY finding made under an authenticated hunt, answer all five before writing:
```
1. Session ID:       [hash/identifier of the session that found it]
2. Identity:         [low-priv user A / high-priv user B / API key / etc.]
3. Anonymous repro:  Does the same request work with NO auth header?
4. Cross-identity:   Does it work under session B with the same data scope?
5. Stale-cred repro: Does a logged-out / expired session still get the data?
```
Why it matters:
- **IDOR / BOLA**: must work with session A reading session B's data. If it only
  works with no auth, that is "missing auth", not IDOR — different bug, different severity.
- **Priv-esc**: must work with low-priv session reading high-priv data. If both
  sessions can already see it, there is no bug.
- **Auth bypass**: must work WITHOUT a valid session. If it stops working when you
  log out, you found a permissions issue, not a bypass.
- **Always check both directions.** A finding that only reproduces under one
  identity is often a real, scoped permission boundary, not a vuln.
- **Blank answers auto-fail on auth-related findings.** If you cannot answer the
  identity questions, treat the finding as unproven.
- This complements `two-identity-bola-confirmation` (same request, two identities)
  with the anonymous + stale-cred dimensions.

## 2. The 4 pre-submission gates (in order, ALL must PASS)

### Gate 0 — Reality check (30 seconds)
- [ ] Bug is REAL — confirmed with actual requests/PoC, not code reading alone
- [ ] Bug is IN SCOPE — checked the program scope page explicitly
- [ ] Reproducible from scratch — from a fresh session / fresh fork / fresh state
- [ ] Evidence ready — screenshot, response body, or video

### Gate 1 — Impact validation (2 minutes)
- [ ] Can answer: "What can the attacker DO that they couldn't before?"
- [ ] Answer is more than "see non-sensitive data" (unless the program pays for info disclosure)
- [ ] Real victim: another user's data, company's data, financial loss
- [ ] Not relying on the victim doing something unlikely

### Gate 2 — Deduplication check (5 minutes)
- [ ] Searched the program's disclosed reports for this bug title / endpoint
- [ ] Searched GitHub issues / audit reports for the target repo
- [ ] Read the most recent 5 disclosed reports for this program
- [ ] Not a "known issue" in their changelog or public docs
- [ ] Web search: "TARGET ENDPOINT bug bounty"

### Gate 3 — Report quality (10 minutes)
- [ ] Title: `[Bug Class] in [Endpoint] allows [actor] to [impact]`
- [ ] Steps to Reproduce: copy-pasteable HTTP request / exact function + params
- [ ] Evidence: screenshot/video of actual impact (not just 200 status)
- [ ] Severity: matches CVSS score AND the program's severity definitions
- [ ] Remediation: 1–2 sentences of concrete fix
- [ ] NEVER used "could potentially" / "may allow" / "might be possible"

## 3. NEVER SUBMIT list (standalone = N/A, destroys validity ratio)

```
Missing CSP / HSTS / security headers
Missing SPF / DKIM / DMARC
GraphQL introspection alone (no auth bypass, no IDOR demonstrated)
Banner / version disclosure without working CVE exploit
Clickjacking on non-sensitive pages (no sensitive action PoC)
Tabnabbing
CSV injection (no actual code execution shown)
CORS wildcard (*) without credential exfil PoC
Logout CSRF
Self-XSS (only exploits own account)
Open redirect alone (no ATO or OAuth theft chain)
OAuth client_secret in mobile app (known, expected)
SSRF DNS callback only (no internal service access or data)
Host header injection alone (no password reset poisoning PoC)
Rate limit on non-critical forms (search, contact, login with Cloudflare)
Session not invalidated on logout
Concurrent sessions
Internal IP in error message
Mixed content
SSL weak ciphers
Missing HttpOnly / Secure cookie flags alone
Broken external links
Autocomplete on password fields
Pre-account takeover (usually — very specific conditions required)
```

## 4. Kill signals — stop BEFORE writing the report

| Finding | Kill signal — if you see this, stop |
|---|---|
| Reflected XSS | `alert(1)` found but no cookie in response; CSP header present |
| SSRF — DNS callback only | OOB got DNS ping but no HTTP reply with internal content |
| IDOR — own data only | User ID in response matches your own test account |
| SQLi — error message only | DB error string but no actual table rows returned |
| CORS wildcard `*` | `Access-Control-Allow-Credentials: true` absent; credentialed request 403 |
| Rate limit missing — non-sensitive endpoint | Search/contact form, or behind Cloudflare |
| Nuclei `info` template match | Severity `info`; no CVE PoC executed against live service |
| MFA rate limit (no lockout) | 15 requests returned 200 but no OTP code was accepted |
| Open redirect alone | No OAuth `redirect_uri`; no auth code/token in redirected URL |
| Auth bypass — admin precondition | "Admin can do X on behalf of user" — attacker must already be admin |
| XSS via `alert(document.domain)` | Popup only; no `document.cookie` exfil, no event listener |
| SAML metadata exposed | No private key/signing cert extracted; metadata publicly documented by IdP |

**Decision rule:** finding matches a kill signal → classify `[INFORMATIONAL]`,
do NOT run validation, move on.

## 5. Conditionally valid — chain required (build the chain FIRST, then report)

| Standalone finding | Chain required | Valid result |
|---|---|---|
| Open redirect | + OAuth redirect_uri → auth code theft | ATO (Critical) |
| Clickjacking | + sensitive action + working PoC | Medium |
| CORS wildcard | + credentialed request exfils user PII | High |
| CSRF | + sensitive action (transfer funds, change email, delete account) | High |
| Rate limit bypass | + OTP/reset token brute force succeeds | Medium/High |
| SSRF DNS-only | + internal service access + data returned | Medium |
| Host header injection | + password reset email uses injected host | High |
| Prompt injection | + reads other user's data (IDOR) | High |
| S3 bucket listing | + JS bundles contain API keys or OAuth secrets | Medium/High |
| Self-XSS | + CSRF to trigger it on victim without their knowledge | Medium |
| Subdomain takeover | + OAuth redirect_uri registered at that subdomain | Critical |
| GraphQL introspection | + auth bypass mutation or IDOR on node() | High |

## 6. Kill-fast rules

1. **5-minute rule:** can't fill in the Q1 template in 5 minutes → move on.
2. **Precondition count:** more than 2 preconditions simultaneously required → kill.
3. **Impact test:** "What does the attacker walk away with?" — nothing tangible → kill.
4. **Admin bypass:** "Admin can do X" is NEVER a bug → kill immediately.
5. **Design doc test:** documented behavior → kill immediately.
6. **Rabbit hole signal:** 30+ min on Q6 with no reproducible PoC → kill.

## 7. Anti-patterns that lose money

- Writing a report before confirming the bug exists (most common).
- Submitting theoretical impact without proof.
- "The API returns more fields than necessary" (sensitivity matters — is it actually sensitive?).
- Chaining A+B into one report when they are separate bugs (two separate payouts).
- Reporting B saying "similar to A in my other report" — fresh Gate 0 for every bug.
- Overclaiming severity — triagers trust you less next time.
- Under-describing impact — triager doesn't understand why it matters.
