# ssrf-internal-discovery

SSRF methodology: from a hidden endpoint in a JS bundle to internal network
access and Spring Boot actuator exposure. Adapted from Basavaraj Banakar,
"From a JS File to $800: Internal Services, Spring Boot Actuators Access,
etc. (SSRF)" (Medium, 9 Dec 2026) — SSRF via a `?url=` download endpoint,
$800 reward.

## When to use

A target (web program) where a JS bundle, API doc, or traffic reveals an
endpoint that fetches a caller-supplied URL (params like `url`, `u`, `uri`,
`fetch`, `download`, `proxy`, `redirect`). Also any endpoint that returns
another server's response body.

## Method (in order)

1. **Mine JS bundles for fetch endpoints.** Search minified bundles for
   `?url=`, `?u=`, `/download`, `/proxy`, `/fetch`, `/render`, `/preview`.
   Confirm the server actually fetches and returns the body (test with a
   URL you control first — a collaborator/interactsh address — and watch for
   DNS/HTTP callbacks, not just the response).
2. **Map the whitelist.** Try an arbitrary external URL. If it hangs/times
   out or errors, probe the rule: which hosts are allowed? (suffix match?
   substring match? exact host?) A whitelist is not a dead end — read on.
3. **URL parser differentials (bypass attempts).** Validator and HTTP client
   often disagree. Categories to try, one at a time, watching the
   collaborator for DNS/HTTP hits: userinfo (`http://allowed@evil`),
   fragment (`http://evil#.allowed`), subdomain nesting
   (`http://allowed.evil`), URL-encoded `@`/`#`/`?`, backslash separators,
   null byte, IPv4/IPv6 loopback with fragment. Distinguish a parser
   bypass (collaborator got a DNS/HTTP hit) from a full fetch (response
   actually returned) — an egress firewall may allow the connection attempt
   but block the response.
4. **Open-redirect chain as pivot.** Archived URLs (gau/waybackurls) may
   reveal redirectors on allowed domains (e.g. email click-trackers with
   encoded destination payloads). Craft a redirect to your collaborator and
   feed it to the SSRF. Caveat: some SSRF validators check the FINAL
   destination after following redirects, not just the first URL.
5. **The whitelist is the key: subdomains resolving to private IPs.**
   Enumerate subdomains of the allowed domain and resolve them. Look for
   public DNS A records pointing to RFC 1918 private addresses (10.x,
   172.16.x, 192.168.x). Internal services sometimes have public DNS names
   under the main domain — the SSRF then fetches them legitimately, no
   bypass needed. This was the breakthrough in the writeup: 11 internal
   hosts found this way.
6. **CIDR expansion + timing scan.** From found internal IPs, generate the
   /24 ranges and scan common ports (80, 443, 8000, 8080, 8443, 8888, 9090,
   3000, 5000, …) through the SSRF. Use a short cutoff (e.g. 4s): dead host
   = timeout, live host = response in 1–2s. In the writeup this found 800+
   internal hosts (Kafka Manager, Solr, Confluence, Elasticsearch,
   VictoriaMetrics, Swagger UI, Prometheus, Grafana, LDAP logins, …).
7. **Fingerprint the stack from error pages.** Error responses reveal the
   stack (e.g. `javax.ws.rs`, `org.springframework.boot`, HikariCP). If it
   is Spring Boot, enumerate actuator endpoints on responsive hosts.
8. **Spring Boot actuator enumeration.** Test these 16 on each host:
   `/actuator`, `/actuator/health`, `/actuator/info`, `/actuator/env`,
   `/actuator/mappings`, `/actuator/metrics`, `/actuator/beans`,
   `/actuator/configprops`, `/actuator/loggers`, `/actuator/heapdump`,
   `/actuator/threaddump`, `/actuator/conditions`,
   `/actuator/gateway/routes`, `/actuator/sessions`, `/actuator/caches`,
   `/actuator/scheduledtasks`. `/actuator/env` can leak cloud keys, DB
   strings, service URLs; `/actuator/mappings` gives the full API map;
   `/actuator/heapdump` returns the whole JVM heap (tokens, keys, cached
   request/response data including PII).

## Impact framing (why this matters for triage)

"SSRF reaches internal hosts" alone is often downgraded to High/Medium —
a triager sees an nginx welcome page and asks "so what?". Prove CIA
impact: show the chain to something concrete (an actuator exposing live
tokens/credentials, an admin panel reachable, data readable). Chain the
finding; do not stop at "I can see an internal page".

## Hard guardrails (override everything else in this skill)

- NEVER probe cloud metadata endpoints (169.254.169.254, metadata.google.internal,
  etc.). This rule overrides any methodology here.
- Only test SSRF on targets whose program scope explicitly allows it, and
  follow that program's testing rules (rate limits, stop-at-first-proof).
- Stop at the first proof that an internal endpoint/actuator is exposed.
  Do NOT download heapdumps full of live tokens/PII, do NOT use any token
  or credential found, do NOT read or keep other people's data. In the
  source writeup the author downloaded a 333 MB heapdump containing live
  JWTs, session cookies, API keys, DB strings and 500+ customer PII records
  — that level of collection is NOT the model to copy under programs that
  forbid touching other people's data (e.g. BetterTeam: stop at first proof,
  redact, report).
- Never use the SSRF to attack third parties or to pivot into a vendor.
- Keep request volume low; SSRF scanning through a target's server is the
  target's egress — respect timeouts and do not flood.

## Source

- https://basu-banakar.medium.com/from-a-js-file-to-800-internal-services-spring-boot-actuators-access-etc-ssrf-53f801d4cba9
