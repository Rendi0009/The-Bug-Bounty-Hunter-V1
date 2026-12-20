---
name: bug-bounty-usa-tips
description: Use as a quick per-vulnerability checklist when hunting — IDOR, XSS, SQLi, business logic, auth, enumeration, and more, each with the endpoint pattern to look for and the test to run.
---

# Bug Bounty USA tips — consolidated checklist

Source: Bug Bounty USA Telegram tips (#01–#108) shared by the user 6 Dec 2026. These are beginner-level patterns; the deep methodology lives in the matching skills (`idor-to-bola-methodology`, `business-logic-vulnerabilities`, `payloads-all-the-things`, `low-hanging-bugs`, `sqli-header-scanner`, `oauth-account-linking-csrf`, `auth-flow-testing`). Always test within authorized scope, with your own accounts. Duplicates in the source are merged here (#26 appears twice; #105 = #68 refunds; #106 = #80 account limits; #108 = #64 referral rewards; #80 and #83 are also folded into their own skills as worked examples).

## IDOR / BOLA

- **#01** `GET /api/user/profile?user_id=12345` — try `user_id=12344`, `12346`, `1`, `0`, `-1`. Another user's data without authorization = IDOR/BOLA.
- **#30** `GET /api/invoices/1001` — try `1000`, `1002`.
- **#47** `GET /api/user/123/profile` — change the user ID.
- **#54** `GET /api/files/download?file_id=123` — change `file_id`, check for another user's file.
- **#57** `GET /api/orders/1001` — change the order ID (order details, shipping, private data).
- **#61** `GET /api/invoices/1025` — change the invoice ID (billing info).
- **#71** `GET /api/tickets/456` — create a ticket with your own account, then change the ticket ID.
- **#74** `DELETE /api/users/123/address/456` — change the object ID; can you delete/modify another account's object?
- **#79** `GET /api/documents/789` — change the document ID.
- **#83** `PUT /api/users/123/profile` — write IDOR; can your account modify another user's profile? (Also in `idor-to-bola-methodology` as the worked example.)
- **#87** `GET /api/payments/501` — change the payment ID.
- **#91** `GET /api/notifications/123` — change the notification ID.
- **#97** `GET /api/messages/1001` — change the message ID.
- **#101** `GET /api/users/123/preferences` — change the user ID; another user's private preferences/settings?

## XSS

- **Reflected** — `#48` `GET /search?q=test`: harmless HTML test value, check if reflected without output encoding. `#52` `GET /page?name=test`. `#62` error messages: `GET /search?q=test`, check if input is reflected inside an error page. `#81` search results: `GET /search?q=test`, check if the term is reflected into the results page. `#92` redirect parameters: `GET /redirect?url=test`, check if `url` is reflected into an HTML page.
- **Stored** — `#58` profile fields (`POST /api/profile/update`: name, bio, company) rendered when another user views the profile. `#67` comments (`POST /api/comments`): submit, then view from another page/account. `#73` file names: upload/rename with a harmless HTML value, check where the filename is displayed. `#96` username fields (`POST /api/profile/update`): stored username rendered across the app. `#102` feedback forms (`POST /api/feedback`): submit, check how it is displayed later.
- **Headers** — `#77` `GET /api/profile`: test whether a controlled header value is displayed in the response or later rendered in a page. `#86` Referer: send a controlled value in the `Referer` header, check if it is displayed in an HTML page.

## SQL injection

- **#06** `GET /products?id=10` — try `id=10'`, `id=10"`, `id=10 OR 1=1`, `id=10 AND 1=2`. Look for database errors, response differences, unexpected results.
- **#46** `GET /search?q=test` — test with `'` / `"` and observe response changes, errors, unexpected behaviour.
- **#51** `GET /api/product?id=100` — numeric parameters; change the value, compare status/content/errors.
- **#55** `GET /api/products?category=electronics&sort=price` — filter/sort parameters.
- **#60** `POST /api/login` — username/email with unexpected SQL characters.
- **#65** `GET /api/users?search=test` — search/filter/query parameters.
- **#72** `POST /api/products/search` with JSON `{"search":"test"}` — JSON parameters reaching a query.
- **#78** `GET /api/products?sort=price` — sort/order/filter parameters.
- **#84** `POST /api/authenticate` — username/email fields.
- **#90** `GET /api/reports?status=active` — status/date/category/filter parameters.
- **#100** `GET /api/search?query=test` — search parameters.
- Parameter discovery: see the Top 25 SQLi parameters folded into `payloads-all-the-things` (`id`, `page`, `search`, `category`, `file`, `lang`, `date`, …).

## Business logic

- **#34** `POST /api/withdraw` — change the request flow/values in unexpected ways; does the app allow actions the business rules forbid?
- **#50** `POST /api/apply-coupon` — apply the same coupon multiple times, change the discount value, apply after order conditions changed.
- **#53** `POST /api/cart/update` — change quantity to unexpected values (0, negative, huge); does the server accept invalid quantities affecting price/order?
- **#59** `POST /api/verify-email` — can sensitive actions happen before email/account verification is completed?
- **#64 / #108** `POST /api/referral/claim` — can rewards be claimed multiple times, transferred to unintended accounts, or triggered without completing the required conditions?
- **#68 / #105** `POST /api/order/refund` — refunds for cancelled, already-refunded, or ineligible orders; duplicate refunds.
- **#70** `POST /api/change-password` — password change without requiring the current password or another verification step.
- **#76** `POST /api/checkout` — change the order flow (remove required items, modify client-side values); does the server still complete the transaction?
- **#80 / #106** `POST /api/transfer` (and `POST /api/create-project`) — enforce limits (max amount, daily count, account restrictions, plan limits); try values around the documented limits. (Also in `business-logic-vulnerabilities` as the worked example.)
- **#85** `POST /api/coupon/apply` — coupon meant for a specific product/user/minimum order/one-time use applied outside its conditions.
- **#89** `POST /api/subscription/upgrade` — premium access granted without completing payment/upgrade?
- **#93** `POST /api/account/delete` — deletion without the intended authentication/confirmation step.
- **#98** `POST /api/gift-card/redeem` — redeem more than once, transfer between accounts, use after consumed.
- **#104** `POST /api/cart/update` — quantity 0, negative, or unusually large.
- **#107** `POST /api/order` — modify price-related parameters; does the server recalculate the final amount or trust client-controlled pricing?

## Authentication, sessions, OAuth, JWT

- **#08 JWT weakness** — `Authorization: Bearer <token>`: check for a weak algorithm, algorithm confusion, signature validation issues.
- **#36 JWT token tampering** — decode the token, inspect claims (`role`, `user_id`, `is_admin`); check whether modified claims are properly rejected.
- **#26 OAuth misconfiguration** — `/oauth/authorize`: does the flow properly validate `redirect_uri`, `state`, `client_id`? Weak validation → account takeover / authorization-code theft.
- **#35 OAuth state missing** — is the `state` parameter properly validated? Missing/weak state → login CSRF / account linking attacks (see `oauth-account-linking-csrf` for the full writeup pattern).
- **#09 HTTP method tampering** — `POST /api/user/update`: try `GET`, `PUT`, `PATCH` on the same endpoint; does a restricted action become accessible through another method?

## Enumeration

Compare status code, response length, error message, and response time between known and unknown values. Different responses may reveal whether an account exists.

- **#27** `POST /login` — different usernames/emails.
- **#49** `POST /api/login` — existing vs non-existing accounts.
- **#56** `POST /api/password-reset` — valid vs invalid email addresses.
- **#63** `GET /api/check-username?username=test` — username availability.
- **#69** `POST /api/login` — known account vs random username with the same invalid password.
- **#75** `POST /api/register` — register with an email that may already belong to an account vs a new one.
- **#82** `POST /api/verify-otp` — valid vs invalid account identifiers.
- **#88** `GET /api/users?email=test@example.com` — known vs unknown emails; compare status, fields, structure.
- **#99** `POST /api/invite/validate` — valid, invalid, expired, already-used invite codes.

## Other

- **#04 Open redirect** — `GET /redirect?url=example.com`: try `url=attacker.com`, `url=//attacker.com`, `url=https://example.com@attacker.com`.
- **#05 CORS misconfiguration** — send `Origin: https://attacker.com`; look for `Access-Control-Allow-Origin: https://attacker.com` + `Access-Control-Allow-Credentials: true`. If sensitive data is exposed cross-origin, investigate. Tool reference: yogsec/cors (see below).
- **#07 Host header injection** — change `Host: example.com` to `Host: attacker.com`; check password-reset links, redirects, generated URLs.
- **#10 Sensitive data exposure** — check API responses for `email`, `phone`, `password`, `api_key`, `access_token`. Never assume hidden frontend fields are protected server-side.
- **#11 CSRF** — `POST /api/email/change`: does it require a valid CSRF token? If an attacker can trigger the action from another origin, investigate.
- **#12 File upload** — `POST /api/upload`: test validation of filename, extension, MIME type, file content.
- **#13 SSRF** — `GET /fetch?url=https://example.com`: can the server fetch attacker-controlled URLs? Check internal services / cloud metadata endpoints. (Abusix rule applies everywhere: never probe cloud metadata `169.254.169.254` or internal vendor hosts — own canary URL + `127.0.0.1:9` only.)
- **#14 Clickjacking** — can sensitive pages load inside an iframe? Look for missing `X-Frame-Options` / `Content-Security-Policy: frame-ancestors`.
- **#15 Rate limit bypass** — `POST /api/otp/verify`: try `X-Forwarded-For`, `X-Real-IP`; check whether limits are per IP, per account, or per endpoint.
- **#16 Mass assignment** — `POST /api/user/update`: add unexpected fields `role=admin`, `is_admin=true`, `verified=true`.
- **#17 Subdomain takeover** — subdomain pointing to a third-party service (e.g. `test.example.com` → `service.example.net`): check whether the target resource is unclaimed/deleted.
- **#18 Security headers** — missing `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`.
- **#21 CRLF injection** — `GET /redirect?url=example.com`: does user-controlled input reach HTTP headers? Response splitting / header injection.
- **#22 Broken access control** — `GET /admin/users` with a normal user account.
- **#23 Path traversal** — `GET /download?file=report.pdf`: try `file=../../etc/passwd`, `file=../config.json`, `file=..%2f..%2fconfig.json`.
- **#24 HTTP parameter pollution** — `GET /api/search?query=test`: try `query=test&query=admin`, `query[]=test`, `query=test&query=`; duplicate parameters causing auth bypass or unexpected behaviour.
- **#25 Prototype pollution** — JSON endpoint accepting user-controlled objects: check `__proto__`, `constructor`, `prototype`.
- **#28 Verbose error messages** — trigger an error (`GET /api/user?id='`); check for stack traces, database errors, file paths, internal hostnames.
- **#29 Cache poisoning** — does the response change based on user-controlled headers (`X-Forwarded-Host`, `X-Forwarded-Scheme`)? Poisoned content served to other users = web cache poisoning.
- **#32 XXE** — `POST /api/import` (XML endpoint): are external entities processed? Local file disclosure / SSRF via unsafe XML parsing.
- **#33 WebSocket security** — `wss://example.com/socket`: does the server validate authentication and authorization for WebSocket messages?
- **#38 Subdomain enumeration** — from `https://example.com`, look for forgotten subdomains (`dev`, `staging`, `test`, `api`); they may expose old, vulnerable, or misconfigured apps.
- **#39 Cache-Control issues** — sensitive pages should carry `Cache-Control: no-store`; if authenticated/sensitive responses are cached, private data could be served to another user.
- **#40 / #45 Race condition** — `POST /api/coupon/redeem` / `POST /api/payment`: send the same request multiple times concurrently; can a one-time action be performed more than once? (TOCTOU.)
- **HTTP request smuggling** — apps behind a proxy/load balancer: do frontend and backend interpret `Content-Length` and `Transfer-Encoding` differently? Disagreement on where one request ends and another begins = request smuggling.

## Part 2 — tips #109–#124 and unnumbered tips (shared 6 Dec 2026)

### Business logic (#109–#119)

- **#109 Email verification** — `POST /api/verify-email`: do sensitive actions become available before email verification is actually completed?
- **#110 Order cancellation** — `POST /api/order/cancel`: try cancelling after the order shipped, was delivered, or otherwise moved to a state where cancellation should no longer be allowed.
- **#111 Password reset** — `POST /api/reset-password`: does the flow properly require the reset token and verify its validity before changing the password?
- **#112 File upload limits** — `POST /api/upload`: enforce file size, file count, upload limits; can you bypass them?
- **#113 Trial accounts** — `POST /api/start-trial`: can the same account repeatedly start a free trial without meeting eligibility?
- **#114 Payment status** — `POST /api/payment/confirm`: does the server independently verify payment status before fulfilling an order or granting access? Triggering the success flow without a valid completed payment = finding.
- **#115 Inventory** — `POST /api/order`: order after stock hits zero, or reserve the same limited item multiple times.
- **#117 Subscription upgrades** — `POST /api/subscription/upgrade`: validate selected plan, price, account status; higher-tier feature without payment/eligibility checks?
- **#118 Account deletion** — `POST /api/account/delete`: deletion while pending orders, active subscriptions, or other blocking conditions exist?
- **#119 Shipping address** — `POST /api/order/update-address`: can the address still change after the order reaches a stage where changes should be blocked?

### SQLi (#120–#124) — mostly new phrasings of Part 1 patterns

- **#120** `GET /api/search?query=` — search parameters. **#121** `GET /api/user?id=123` — numeric/string ID parameters. **#122** `POST /api/login` — username/email. **#123** `GET /api/products?category=electronics&sort=price` — filter/sort. **#124** `GET /api/orders?status=pending` — API parameters. Same rule: harmless test inputs, compare response/errors/behaviour; a parameter name alone proves nothing.

### New unnumbered tips

- **HPP in auth flows** — `POST /login?role=user`, `GET /reset?token=abc&email=victim@x.com`: send duplicates (`?role=user&role=admin`, `email=victim@x.com&email=attacker@x.com`). If frontend, backend, or WAF parse parameters differently (backend takes last, frontend takes first), HPP can enable privesc, auth bypass, or account takeover depending on which value wins at each layer.
- **Race condition in coupon/gift card redemption** — `POST /apply-coupon` / `POST /redeem-giftcard`: send 10–20 parallel requests with the same code (Burp Turbo Intruder, single-packet attack). Multiple successes before the balance decrements = race → double spending, unlimited discounts, wallet drain. Timing and connection reuse are critical (millisecond windows).
- **Web cache deception** — `GET /account/profile`: try `/account/profile.css` or `/account/profile/logo.png`. If the origin ignores the suffix but the CDN caches the response as static, victim PII/tokens/session data can leak from cache without auth.
- **Exposed source maps** — `GET /static/js/main.js` → append `.map` (`/static/js/main.js.map`). A 200 with JSON containing `sourcesContent` leaks original source, internal API endpoints, hardcoded secrets, admin routes, hidden parameters — drastically expands attack surface. (Also pairs with `geminihunter`, which follows source maps for Gemini keys.)
- **CORS misconfiguration with credentials** — `GET /api/user/data` with `Origin: https://evil.com`: if the response reflects it in `Access-Control-Allow-Origin` AND sets `Access-Control-Allow-Credentials: true`, an attacker's site can read authenticated victim data (PII, tokens, account details).
- **JWT algorithm confusion** — `Authorization: Bearer eyJ...` (or JWT in session cookies): change the header to `{"alg":"none"}`, or switch RS256 → HS256 and sign with the public key as the HMAC secret. Server accepting the forged token = auth bypass / privesc / full account takeover.
- **Password reset token leak via Referer** — `GET /reset-password?token=abc123` (or any page with sensitive tokens in the URL): check for third-party resources (analytics, ads, CDNs, widgets) or external links. Token leaking in the `Referer` header to an external domain = full account takeover without user interaction beyond clicking the reset link.
- **Host header injection in password reset** — `POST /forgot-password` with `Host: target.com`: try `Host: evil.com` or `X-Forwarded-Host: evil.com`. If the reset link in the email uses the injected host = token theft + full account takeover when the victim clicks.
- **SSTI via template fields** — `GET /search?q=test` or profile fields reflected in emails/PDFs/pages: test `{{7*7}}`, `${7*7}`, `<%= 7*7 %>`, `#{7*7}`. Output `49` instead of the literal string = SSTI → RCE, file read, or full server compromise depending on engine (Jinja2, Twig, Freemarker, Velocity). Same signal test: `{{7*7}}` rendered as `49` confirms it.
- **SSRF via PDF generator** — `POST /generate-pdf`, `POST /export?url=...`, invoice/report features rendering HTML: inject internal URLs into rendered fields (`<img src="http://169.254.169.254/latest/meta-data/">`, `<iframe src="http://localhost:8080/admin">`). Server fetching internal resources during PDF rendering = SSRF → cloud metadata theft, internal port scanning, admin panels behind the firewall. (Same metadata rule as always: own canary URL + `127.0.0.1:9` only — never probe real cloud metadata or internal vendor hosts.)
- **Subdomain takeover via dangling DNS** — CNAMEs pointing to unclaimed services (`old.target.com` → `target.s3.amazonaws.com`, `herokuapp.com`, `github.io`, `azurewebsites.net`): check if the CNAME target returns NXDOMAIN or "NoSuchBucket" while the subdomain still resolves. Unclaimed = takeover → cookie theft, OAuth redirect abuse, phishing on a trusted domain, CSP bypass.
- **XXE via file upload / SVG** — `POST /upload` accepting XML, SVG, DOCX, XLSX, PDF: inject an external entity (`<!ENTITY xxe SYSTEM "file:///etc/passwd">` in a DOCTYPE). File content parsed and reflected = XXE → local file read, SSRF, or RCE depending on parser/server.
- **Open redirect chained to OAuth token theft** — `GET /redirect?url=https://target.com/dashboard`, `/login?next=/home`: swap to `?url=https://evil.com`; bypass filters with `//evil.com`, `https:evil.com`, `https://target.com.evil.com`, `/\/evil.com`. Unvalidated redirect chained with OAuth/SSO can leak authorization codes or tokens for full account takeover.
- **Account takeover via weak OTP / brute-force** — `POST /verify-otp` / `POST /confirm-code` with 4–6 digit codes: rapid parallel requests over code ranges (0000–9999) with Burp Intruder/Turbo Intruder; check for missing rate limits, no lockout, reusable codes. Short/static/unlimited OTP = ATO, 2FA bypass, password-reset abuse in seconds.
- **HTTP request smuggling via CL.TE** — endpoints behind CDN/reverse proxy (Cloudflare, Akamai, Nginx + backend): send conflicting headers (`Content-Length: 13` + `Transfer-Encoding: chunked`) with a crafted body that desyncs frontend/backend parsing. Backend processing a smuggled request prefix = smuggling → cache poisoning, auth bypass, request hijacking, XSS affecting other users.
- **Account takeover via email verification bypass** — `POST /register` → `POST /verify-email` / `GET /verify?token=...`: register with `victim@target.com`, then re-register or manipulate the email field (`victim@target.com ` trailing space, `victim@target.com%00`, `Victim@target.com`, `victim+attacker@target.com`, Unicode homoglyphs). Inconsistent email normalization between registration and verification = bypass → ATO, duplicate accounts, password reset to attacker-controlled inbox.
- **Blind XSS** — fields admins view later (support tickets, feedback, user-agent, order notes): test `<script src="xss.report/c/yourid"></script>`. If it fires in the admin panel = blind XSS → admin session theft or full app takeover.
- **2FA bypass via response manipulation** — `POST /verify-2fa` returning `{"success":false}` / `{"verified":false}`: intercept and change to `{"success":true}` or 200 OK; if the app trusts the client-side response, backend doesn't re-validate 2FA state server-side = 2FA bypass → full ATO even with valid credentials + 2FA enabled.
- **Account takeover via password reset link reuse** — `GET /reset?token=abc123` → `POST /reset-password`: reuse the same token twice, or request multiple reset links and check if old tokens stay valid after a new one is issued or after password change.
- **Account takeover via OTP leaked in response** — `POST /send-otp` / `POST /verify-phone`: intercept the API response and check for the OTP in hidden fields, headers, JSON body, or verbose errors (`{"otp":"1234"}`, `X-Debug-OTP`, `"message":"OTP 1234 sent"`). OTP returned client-side = ATO / 2FA bypass / phone verification abuse without the victim's device.
- **API key leakage in mobile app binaries** — Android APK (`base.apk`) or iOS IPA: decompile with jadx/apktool/`strings`, grep for `api_key`, `secret`, `Bearer`, `firebase`, `aws`, `stripe`, `google_api`. Production keys embedded in the binary = unauthorized access to backend services, cloud storage, payment APIs, user data at scale. (Pairs with `geminihunter` for APK key scanning.)
- **Path traversal via file download** — `GET /download?file=report.pdf`, `GET /export?name=invoice.docx`: try `../../../../etc/passwd`, `..%2f..%2f..%2fetc%2fpasswd`, `....//....//etc/passwd`, absolute paths (`/etc/passwd`, `C:\Windows\win.ini`). Server returning files outside the intended directory = traversal → sensitive file read, source disclosure, credential theft, full compromise.
- **Insecure deserialization** — cookies/params with base64 serialized objects (Java `rO0AB`, PHP `O:`, Python `gASV`, .NET `AAEAAAD`): decode, modify, re-encode — or swap in a gadget chain (ysoserial / phpggc). Server deserializing attacker input = RCE or full compromise.
- **Open redirect via payload fuzzing** — redirect params (`?next=`, `?url=`, `?redirect=`) and login/logout flows: test `//evil.com`; if it redirects off-domain = open redirect; escalate with `https://evil.com` or `/\evil.com` for filter bypass.
- **XSS via reflection signals** — user input reflected unencoded in HTML body, attributes, or JS strings (search boxes, profile fields, error pages): test `<script>alert(1)</script>`. Executed popup or unescaped reflection in source confirms XSS.
- **Rate limit bypass via header spoofing** — `POST /login` / `POST /send-otp` returning 429: rotate headers per request (`X-Forwarded-For: 1.1.1.1`, `X-Real-IP`, `X-Originating-IP`, `X-Client-IP`, `CF-Connecting-IP`, `True-Client-IP`) or path tricks (`/login`, `/login/`, `/login%00`, `/Login`, `/api/v1/login` vs `/api/v2/login`). Limit resetting per spoofed value = bypass → brute-force of passwords, OTPs, coupon codes at scale.

### Google dorks (recon / OSINT)

Replace `target.com` with the in-scope domain. These find exposed surfaces; only use against authorized targets.

- Hidden admin panels / open folders: `site:target.com ext:php inurl:admin` · `intitle:"index of" site:target.com`
- Hidden login pages: `inurl:login ext:php site:target.com`
- Exposed database files: `site:target.com ext:sql` · config files: `site:target.com ext:env` · backup files: `site:target.com ext:bak` · password files: `site:target.com ext:txt inurl:password` · PDF documents: `site:target.com ext:pdf`
- Exposed git repos: `site:target.com inurl:.git` · exposed API keys: `site:target.com inurl:api_key`
- Server status pages: `site:target.com intitle:"server status"`
- Exposed emails (small OSINT dork): `site:target.com "@target.com" ext:pdf OR ext:xls`
- Staff contacts / office locations: `site:target.com ("@target.com" OR "contact" OR "directory" OR "staff") filetype:pdf OR filetype:xls OR filetype:docx`
- Employee directories / org charts: `site:target.com ("employee directory" OR "org chart" OR "team members") filetype:pdf OR filetype:xls OR filetype:docx`
- Location / address details: `site:target.com ("address" OR "location" OR "headquarters" OR "office") filetype:pdf OR filetype:xls OR filetype:docx`
- Login pages / admin panels: `site:URL ("login" OR "admin" OR "dashboard" OR "signin") inurl:admin OR inurl:login`
- Exposed API keys (small dork): `site:target.com "api_key" OR "apikey" OR "api_secret"`

### Recon one-liners

- Find hidden directories/files: `gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt`
- Find live hosts from subdomains: `httpx -l subdomains.txt -o live.txt`
- Scan open ports/services fast: `masscan -p1-65535 target.com --rate=1000`
- Discover web technologies: `whatweb target.com`
- Scan WordPress: `wpscan --url http://target.com --enumerate vp`
- Reverse DNS lookup: `dnsrecon -d target.com`
- Enumerate SMB shares: `enum4linux -a target.com`
- DNS info: `dig target.com ANY` · DNS/mail records: `host -a target.com` · WHOIS: `whois target.com` · host alive: `ping target.com`
- Crack Wi-Fi passwords: `aircrack-ng capture.cap -w /usr/share/wordlists/rockyou.txt`

### New tool references (named, not cloned — install/verify only on request)

- **Photon** — https://github.com/s0md3v/Photon — fast open-source OSINT crawler written in Python.
- **Darkmoon** — https://github.com/ASC-IT/Darkmoon — autonomous penetration testing platform that keeps real target data out of AI models.
- **Vigil** — https://github.com/vigiloss/vigil — open-source AI harness built for long-running code audits, web pentests, and bug bounty hunting.
- **Havoc** — https://github.com/HavocFramework/Havoc — open-source post-exploitation command and control framework (C5pider).
- **Kaguya** — https://github.com/Ordixian/Kaguya — lightweight host intrusion detection monitor written in pure Python.
- **WebSentry** — https://websentry.dev/ — website security scanner (misconfigurations, security headers, SSL/TLS, CSP, CORS, DNS, vulnerable JS libraries).
- **rea** — https://github.com/morluto/rea — agent-driven reverse engineering tool that starts from observable app behavior and works down to native binaries.
- **Black Sand Beacon** — https://github.com/grisuno/blacksandbeacon — memory-resident C2 beacon for Linux, written in C with no Go or Rust runtime.
- **SecretSifter** — https://github.com/OWASP/SecretSifter — OWASP incubator project that detects credentials exposed in browser-delivered content, not source code.
- **One-Liner-OSINT** — https://github.com/yogsec/One-Liner-OSINT — single-command OSINT techniques for gathering intelligence fast.
- Already covered elsewhere, re-mentioned in this dump — do not re-clone: MCP-Audit (`mcp-audit` skill), PentAGI (`pentagi` skill), Hacking-Tools (`hacking-tools-list` skill), API-Pentesting-Tools (noted above), yogsec/cors (noted above).

### CVE watch — fresh items from the same dump (6 Dec 2026)

Not a skill, just a watch list for target selection. Verify each against NVD before acting; these are newly disclosed, so check whether any in-scope program runs the affected software.

- **CVE-2026-95837** — containerd CRI CreateContainer checkpoint restore vulnerability (CRIU restores process security state from checkpoint data instead of enforcing the destination ContainerConfig). NVD: https://nvd.nist.gov/vuln/detail/cve-2026-95837
- **CVE-2026-95838** — containerd layer unpack handler directory traversal. NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-95838
- **CVE-2026-95839** — containerd image manifest processing DoS (unrecovered panic pulling/importing an image through the transfer service when a child descriptor contains the `io.containerd.manifest.subject` annotation and a malformed digest). NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-95839
- **CVE-2026-110447** — Collabora Online Built-in CODE Server before 26.4.303 (Nextcloud app) allows remote code execution. NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-110447
- **CVE-2026-96951** — Windows Shell security feature bypass (improper neutralization of special elements allows bypassing Mark of the Web over the network). MSRC: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96951
- **CVE-2026-0322** — Palo Alto Networks PAN-OS management interface OS command injection (authenticated attacker with management web UI access can execute arbitrary commands as root). https://security.paloaltonetworks.com/CVE-2026-0322
- **CVE-2026-103849 ("BlockStrap")** — maximum-severity Magento / Adobe Commerce flaw; successful exploitation allows executing arbitrary PHP code.
- **CVE-2026-102764** — BeyondTrust Remote Support authentication bypass (origin validation flaw in internal messaging allows unauthenticated remote attacker arbitrary file operations, including uploads that fully compromise the appliance).
- **CVE-2026-112018** — cgltf heap out-of-bounds write via sparse accessor indices; crafted glTF/GLB file can corrupt heap, crash apps, potentially execute code when `cgltf_validate()` is skipped.
- Context: Microsoft patched a record 1,413 vulnerabilities including an actively exploited Windows zero-day; Drupal patched two critical RCE flaws (exploits may emerge soon).

## Repos mentioned in the source

- **yogsec/cors** (https://github.com/yogsec/cors) — a fast tool to detect CORS misconfigurations in web applications (bash + curl, MIT, 21 stars). Local clone: `~/workspace/bug-bounty-reports/yogsec-cors/`.
- **yogsec/API-Pentesting-Tools** (https://github.com/yogsec/API-Pentesting-Tools) — a curated README list of API pentesting tools organized by phase (recon, auth, authorization, input validation, rate limiting, headers/CORS, session, business logic, fuzzing, logging, labs). Local clone: `~/workspace/bug-bounty-reports/yogsec-api-pentesting-tools/`.

Note (6 Dec 2026): the local clones of these two repos were **not** red-flag verified — their contents failed an execution-risk check, so no install/usage commands from them are reproduced here and no safety verdict is given. Treat both as unverified references until checked another way.

## Part 3 — new tips, tools, dorks, and CVEs (shared 6 Dec 2026)

### New tips

- **WebSocket hijacking via missing Origin check** — `wss://target.com/socket` or `/ws` endpoints (chat, notifications, live data): initiate a cross-origin WebSocket handshake from another site and check if the server validates the `Origin` header or accepts connections with no auth token beyond cookies. Accepted hijacked connection = Cross-Site WebSocket Hijacking → message exfiltration, action forgery, account takeover via the victim's authenticated session. (Extends tip #33, which covers auth/authz on WebSocket messages.)
- **Session fixation via unrotated session IDs** — `GET /login` setting `Set-Cookie: session=abc` before authentication: grab that pre-auth session ID, log in with it, and check if the same session ID remains valid after login, or if logging in from another browser with a forced session cookie grants access. Session ID not rotated post-authentication = session fixation → account takeover when an attacker plants a known session ID on a victim.
- **Command injection via payload fuzzing** — ping/traceroute tools, file converters, params like `?host=`, `?ip=`, `?cmd=`: test `;id`. Command output in the response = command injection → full server compromise. Output-signal variant: `127.0.0.1;id` — a returned `uid=` or unexpected command output confirms it; also check response delays and echoed output.
- **NoSQL injection via payload fuzzing** — login forms / API endpoints accepting JSON `{"username":"x","password":"y"}`: test `{"username":{"$ne":null},"password":{"$ne":null}}`. Auth bypass = NoSQL injection → auth bypass or data extraction from MongoDB.
- **HTML injection via email templates** — features that send emails containing user input (invite messages, contact forms, ticket subjects, profile names): inject `<a href="https://evil.com">Click</a>`, `<img src=x onerror=...>`, `<h1>Phishing</h1>` and check the received email source. HTML rendering in the email client = HTML injection → phishing on a trusted domain, credential harvesting, escalation to XSS in webmail.
- **LDAP injection in login / search** — `POST /login` or `GET /directory?user=john` backed by Active Directory/LDAP: inject LDAP metacharacters (`,`, `)(&`, `admin`, `)(uid=))(|(uid=`, `john)(|(password=))`) in username/search fields. Changed behaviour (auth bypass, extra records, wildcard matches) = LDAP injection → auth bypass, directory enumeration, privesc.
- **IDOR in GraphQL mutations via node ID** — `POST /graphql` with mutations like `updateUser(input:{id:"..."})` or `deletePost(id:"...")` using base64 node IDs: decode your own ID (`User:123`), swap for another user's (`User:124`), re-encode, fire the mutation. Server executing without ownership checks = IDOR in GraphQL mutations → account takeover, data deletion, unauthorized state changes across tenants.
- **SSTI via payload fuzzing** (extends Part 2) — reflected input in templates, PDF generators, email renderers, params like `?name=`, `?message=`: test `{{7*7}}`; response `49` = SSTI. Escalate with `{{7*'7'}}` (returns `7777777` in Jinja2) to confirm the engine.
- **Path traversal via file signals** (extends #23) — file download/read params (`?file=`, `?path=`, `?doc=`) and image/report export endpoints: test `../../../../etc/passwd`.
- **CORS misconfig via Origin signals** (extends #05) — API endpoints returning `Access-Control-Allow-Origin`: check `Access-Control-Allow-Credentials: true` and reflected origin values; test `Origin: https://evil.com`.
- **CSRF via token signals** (extends #11) — state-changing requests (email change, password reset, role update) missing CSRF tokens or with predictable/static tokens: remove the `csrf_token` param or swap in an invalid value — if the action still succeeds, CSRF is confirmed.
- **Host header injection via payload fuzzing** (extends #07) — password reset flows, email verification links, redirects using the `Host` header: test `Host: evil.com`; if the response reflects `evil.com` in generated links = host header injection → password reset poisoning or cache poisoning.
- **IDOR via payload fuzzing / ID signals** (extends #01) — object references in URL params, API endpoints, hidden form fields (`?id=`, `?user_id=`, `?order=`): change `id=1` to `id=2`, or increment/decrement (`?id=1001` → `?id=1002`); another user's data in the response confirms IDOR.

### New CVE tips (hunt guidance, not just watch)

- **PHP2Shell pre-auth RCE — CVE-2026-109618 / CVE-2026-109619 (CVSS 9.2)** — any PHP endpoint processing multipart POST requests, especially Apache mod_php or PHP-FPM: send crafted `session.upload_progress` multipart requests to trigger OOM corruption or stale global state use-after-free, then check for command execution via `zif_system` pointer hijack. PHP worker executing arbitrary commands before application logic = unauthenticated RCE. Patched in PHP 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35. (Also listed in Part 2 CVE watch; this is the test detail.)
- **GitLab unauthenticated RCE — CVE-2026-110264 (CVSS 10.0)** — self-managed GitLab instances versions 7.0 through 18.11.12, specifically the regex compilation functionality: crafted requests triggering an integer overflow during regex compilation. Unauthenticated RCE without any authentication. Fixed in 19.5.1, 19.4.3, 19.3.6, 19.2.9, 19.1.9, 19.0.10, 18.11.13.
- **WordPress core pre-auth RCE "wp2shell" — CVE-2026-63030 + CVE-2026-60137** — standard WordPress installations (no plugins required), versions 6.9.0–6.9.4 and 7.0.0–7.0.1: chain REST API batch endpoint route confusion (CVE-2026-63030, CVSS 9.8) bypassing access controls, then SQL injection in `WP_Query` via `author_not_in` (CVE-2026-60137) for database manipulation and code execution. Unauthenticated RCE on a default install. Fixed in 7.0.2 / 6.9.5 / 6.8.6. Actively exploited; CISA KEV listed.

### CVE watch additions (6 Dec 2026)

- **CVE-2026-76519** — Cisco Secure Email Gateway arbitrary file write and code execution: unauthenticated remote attacker sends a crafted email attachment to write files to disk and execute commands as root.
- **CVE-2026-96652** — Plex Media Server SSRF flaw, part of the Plex2Shell chain; unauthenticated attackers chain it with CVE-2026-96654, CVE-2026-96655, CVE-2026-96656 to achieve RCE.
- **CVE-2026-96654** — Plex Media Server improper neutralization of encoded URI schemes; attacker can call other plugins' functions with their own parameters, chainable with CVE-2026-96652/96655/96656. NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-96654
- **CVE-2026-96660** — WordPress User Registration & Membership plugin stored XSS: unauthenticated attackers inject scripts via the checkbox field through the `user_registration_user_form_submit` AJAX action, which lacks nonce validation.
- **CVE-2026-111497** — Node.js Brotli decoder out-of-bounds write → RCE (High). Fixed in Node.js 22.23.4, 24.22.1, 26.12.1. Imperva demonstrated working exploit code against the official Node.js 24.22.0 Linux arm64 image (22 Oct 2026).
- **CVE-2026-106072** — Node.js TLS hostname verification flaw (CVSS 6.7 Medium): a certificate with only a DNS SAN can authenticate an IP endpoint when using non-canonical IPv4 spellings like `0177.0.0.1` or `127.1`. Affects Node.js 26.x, 24.x, 22.x.
- **CVE-2026-91403** — eMudhra Intermediate CA / Java (CVSS 9.1 Critical): compromised eMudhra intermediate CA certificates included in certain Java Runtime Environment distributions.

### More Google dorks

- Open camera / IoT devices: `site:URL inurl:viewerframe OR inurl:liveview OR inurl:axis-cgi`
- Exposed log files: `site:url ext:log`
- Exposed API keys and tokens: `site:URL ("api_key" OR "apikey" OR "token" OR "secret") filetype:pdf OR filetype:txt OR filetype:json`
- Subdomains and internal paths: `site:URL -www ("index of" OR "parent directory") filetype:html`
- Exposed error pages: `site:URL intext:"sql syntax near" OR intext:"Warning: mysql"`
- Exposed directory listings: `site:URL intitle:"index of" "parent directory"`
- Public contact forms / support emails: `site:URL ("contact us" OR "support" OR "helpdesk") intext:"@URL"`

### grep one-liners (pairs with `grep-reference`)

- Extract API keys from JavaScript: `grep -rE "api[_-]?key|secret|token|password" ./js/`
- Find hidden parameters in JavaScript: `grep -oE "var [a-zA-Z0-9_]+" target.js | sort -u`

### Kali tool tips

- **Metasploit** — save console settings with resource scripts: `msfconsole -r setup.rc` runs a resource script on launch. Put `set RHOSTS`, `set LHOST`, `use` commands in `setup.rc` once, then load it every session. Build one `.rc` for your go-to handler (`use multi/handler`, `set PAYLOAD windows/x64/meterpreter/reverse_tcp`, `set LHOST`, `run`) — one command instead of five next time.
- **arping** — `arping -c 3 -I eth0 192.168.1.1` discovers hosts at Layer 2 even when firewalls drop all ICMP; `-D` flags duplicate IPs (two MACs answering the same address — a classic MITM indicator).
- **hping3** — `hping3 -S -p 80 --traceroute target` does TCP SYN path tracing where ICMP traceroute is filtered; `hping3 -S -p 1-1024 --fast target` scans ports fast, status from returned flags (SA = open, RA = closed).
- **netdiscover** — `netdiscover -r 192.168.1.0/24 -i eth0` passively sniffs ARP traffic to map live hosts and MAC vendors without sending a probe; `-p` is passive-only mode, logging every ARP frame (spot rogue devices / spoofed gateways).
- **dnsrecon** — `dnsrecon -d example.com -t std` pulls A, AAAA, MX, NS, TXT, SOA in one pass (full public footprint before touching a port).
- **dig** — `dig example.com NS` retrieves nameservers / DNS delegation.

### Open redirect tool

- **OpenRedireX** — find open redirect vulnerabilities: `openredirex -u http://target.com`

### New tool references (named, not cloned — install/verify only on request)

- **Red-Team-Tools** — https://github.com/yogsec/Red-Team-Tools — curated C2 frameworks and adversary simulation resources for offensive security.
- **Blue-Team-Tools** — https://github.com/yogsec/Blue-Team-Tools — centralized index of defensive security resources, utilities, and open-source tools.
- **DorkTerm** — https://github.com/yogsec/DorkTerm — run Google dork queries efficiently (faster discovery, less manual typing).
- **People-Search** — https://github.com/yogsec/People-Search — generates Google dorks to find individuals using a name and a clue.
- **job-search** — https://github.com/yogsec/job-search — find opportunities and track applications in one place.
- **SkillSpector** — https://github.com/truxt-ai/truxt-SkillSpector — security scanner purpose-built for AI agent skills, catching what traditional tools miss.

### Learning notes (from the same dump)

- **MITRE ATT&CK** — a dictionary of what attackers actually do so defenders speak the same language. Every entry: Tactic (goal), Technique (method), Technique ID (e.g. T1059). Learn 3 techniques per week (e.g. T1059 PowerShell, T1566 Phishing, T1547 Registry Run Keys), read real-world examples, check if your logs would catch them. One question per tactic: Initial Access (how did they get in?) → Execution (what ran?) → Persistence (how did they stay?) → Privilege Escalation (how did they get admin?) → Defense Evasion (how did they hide?) → Credential Access (how did they steal creds?) → Discovery (what did they look for?) → Lateral Movement (where next?) → Collection (what was gathered?) → C2 (how did they call home?) → Exfiltration (how did data leave?) → Impact (what damage?). Use "Data Sources" to connect ATT&CK to logs (e.g. T1059 = Process Creation, Script Execution logs) — start from data you already collect; missing sources = blind spots. Use "Mitigations" to think like a defender (missing controls = next investment). Use "Campaigns" (e.g. C0026) to learn from real incidents — follow the technique chain end to end.
- **Computer networks** — start with Ports & Services (22/SSH, 53/DNS, 445/SMB, 3389/RDP — each open port tells a story about what's running and how it can be attacked) and Traffic Flows (north-south ingress/egress, east-west lateral movement, DNS → proxy → internet chains — trace one flow end to end and ask what your firewall/NetFlow/SIEM would flag; every gap = a detection rule).
- **Social engineering awareness** — lottery-office scam ("your number was selected, pay a small processing fee + bank details"), electricity-provider scam ("power disconnected today unless you pay via this link"), parcel smishing ("pay ₹25 redelivery fee"), IT-helpdesk pretexting ("migrating systems, need your login credentials"). Legitimate teams never ask for passwords or fees via random links — verify through official channels.
