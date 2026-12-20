---
name: low-hanging-bugs
description: Use when starting on a new target or warming up — the twelve beginner-friendly bug classes that are commonly found, easy to spot, and good for building a foundation, with how to find each one.
---

# Bug Bounty Hunting: Low-Hanging Bugs Beginners Can Easily Find

Source: Monika, 23 Sep 2026 (Freedium export). PDF: `~/workspace/bug-bounty-reports/learning/low-hanging-bugs.pdf` (7 pages). Only test on authorized programs with explicit scope — testing without permission is illegal.

## The 12 bug classes

1. **IDOR (Insecure Direct Object Reference)** — direct IDs in URL/parameters (`user_id=123`) without access-control checks. Find it: create your own account, note a resource ID (profile, order, invoice), modify it (increment/decrement); also test across two test accounts you control (request Account A's resource while logged in as Account B). Don't just check read — test write/delete too (higher impact). Check IDs hidden in API responses, hidden form fields, and GraphQL queries, not just the visible URL. Common spots: invoice/order downloads, profile pictures, chat/message threads, "view as" features, `/api/user/{id}/details`.
2. **Open Redirect** — redirect params (`redirect=`, `next=`, `return_url=`) without validation. Find it: replace the value with an external domain; test bypasses like `https://target.com.evil.com`, `//evil.com`, `/\evil.com`. Low severity alone, but chainable with phishing or OAuth token theft — mention the chaining potential in the report.
3. **Missing Rate Limiting** — login, OTP, password reset, coupon/referral fields without attempt limits. Find it: repeat the same request with Burp Intruder/Repeater and watch for blocking, delay, or CAPTCHA. Test IP-based and account-based limits separately — an app may block an IP after 5 tries but never lock the account (still exploitable via botnet/proxy rotation).
4. **Sensitive Information Disclosure** — internal error messages, API keys, debug info, old backup files left public. Find it: `.git`, `.env`, `.DS_Store`, `web.config`, JS files (hardcoded keys, internal URLs), error stack traces from malformed input. Tools: GitHub dorking, LinkFinder/JSFinder/SecretFinder on JS, public S3 buckets, exposed Swagger/API docs (`/swagger-ui.html`, `/api-docs`).
5. **CSRF (Cross-Site Request Forgery)** — critical actions (change email/password) without a CSRF token. Find it: check whether sensitive forms carry a token, and whether removing it (or reusing a token from a different session) still lets the request through. Verify the token is actually enforced, not just present. Also check the `SameSite` cookie attribute — its absence alone can enable CSRF even where a token exists.
6. **Clickjacking** — no `X-Frame-Options` or CSP `frame-ancestors` header, so the site can be embedded in an iframe. Find it: load the target page in an iframe on your own test HTML page. Only impactful on pages with sensitive actions (account settings, fund transfers, "delete account") — on a static marketing page it is usually informational/won't-fix.
7. **Subdomain Takeover** — a subdomain's CNAME points to a third-party service (S3, GitHub Pages, Heroku, Shopify) that is no longer active. Find it: enumerate subdomains (subfinder, amass, assetfinder), then check each for "not found" / "no such bucket" / "domain not configured" errors. The `can-i-take-over-xyz` repo lists fingerprints for dozens of services. Verify carefully before reporting — false positives are extremely common.
8. **Broken Access Control on Admin/Hidden Endpoints** — admin panels/internal features hidden by not linking them (security through obscurity), but still working when accessed directly. Find it: directory brute-forcing (ffuf, dirsearch, gobuster) for `/admin`, `/internal`, `/debug`, `/api/v1/admin`; inspect JS files for hardcoded route names. If you find a panel, view only enough to confirm the vulnerability — don't browse around or modify data.
9. **Weak Password Reset Logic** — reset flows are often rushed. Find it: is the token predictable (sequential, timestamp-based), does it expire, is it tied to the correct user/session, is it invalidated after use, does the link still work after one use? Try changing the email parameter in the reset request while keeping your own token; check response timing for user enumeration.
10. **HTML/Content Injection** — user input reflected without proper output encoding, even where script tags are filtered. Find it: submit simple HTML tags (e.g. `<b>test</b>`) in comment fields, profile bios, or search boxes and check if they render. Often a stepping stone toward reflected or stored XSS on the same field — treat it as a signal to dig deeper, not just report it in isolation.
11. **Reflected XSS in Simple Parameters** — search boxes, error pages, URL parameters. Find it: a basic payload like `"><script>alert(1)</script>` in every input field and URL parameter, then check the page source for unencoded reflection. Try different contexts (inside an HTML attribute, inside a script block).
12. **Improper CORS Configuration** — server reflects the `Origin` header in `Access-Control-Allow-Origin` and sets `Access-Control-Allow-Credentials: true`, so any website can make authenticated requests on the victim's behalf. Find it: send a request with a custom `Origin` header (e.g. `Origin: evil.com`) via Burp and check the response headers. Only high-impact if it exposes sensitive data (profile info, tokens) — CORS misconfig on public, non-sensitive endpoints usually isn't worth reporting.

## Methodology

1. **Recon first**: map the entire application — every feature, every role (admin/user/guest), every input field.
2. **Test the boring stuff first**: password reset, account settings, file uploads, and redirects are where beginners find the most bugs, precisely because experienced hunters skip past them chasing bigger targets.
3. **Change one thing at a time**: IDs, roles, headers, tokens — isolate variables so you understand exactly what triggers the bug.
4. **Document as you go**: screenshot every step; you'll need it for the report.

## Tools worth learning early

Burp Suite (Community Edition) for intercepting/modifying requests; subfinder/amass for subdomain enumeration; ffuf/dirsearch for directory/endpoint brute-forcing; Nuclei for automated scanning with community templates; LinkFinder/SecretFinder for extracting endpoints and secrets from JS files.

## Reporting tips

Write a clear, reproducible PoC with numbered steps. Explain the impact, not just the technical mechanism — programs prioritize triage by business impact. Even a "low severity" bug gets taken seriously when the report is clean, well-structured, and includes a working PoC video or screenshots.

## How this fits our work

Pairs with `deep-hunting-methodology` (depth over breadth) and `idor-to-bola-methodology` (the IDOR layer in full): use this list as the first-pass checklist on a new target — the boring stuff first — before going deep on logic flaws. Several classes here are already ruled out or covered in our current hunts (1Password: client-only bypass is not a finding; Abusix: rate limiting was a weak observation only).
