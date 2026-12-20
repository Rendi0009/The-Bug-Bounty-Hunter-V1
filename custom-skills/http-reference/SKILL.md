---
name: http-reference
description: Use as a quick reference for HTTP itself — methods, headers, status codes, versions, caching, CORS, CSP, cookies, authentication — when a web target's behaviour needs explaining during bounty hunting.
---

# http.dev — HTTP explained

https://http.dev/ — a reference site explaining the HyperText Transfer Protocol, last updated 3 Nov 2026. General reference, not a tool or a bounty program.

## What it covers

- **How HTTP works** — request-response model: client sends method + URL + headers, server returns status code + headers + optional body. HTTP is stateless by design; cookies and tokens maintain state.
- **Versions** — HTTP/1.0 (headers, status codes, new TCP connection per request), HTTP/1.1 (persistent connections), HTTP/2 (binary framing, multiplexing, header compression), HTTP/3 (QUIC over UDP, built-in encryption, no head-of-line blocking). Semantics (methods, status codes, headers) stay the same across versions — only the wire format and connection handling change.
- **Core components** — headers (metadata controlling caching, auth, compression, content negotiation, session state, security policy), methods (GET/POST/PUT/DELETE with safety, idempotency, and cacheability properties), status codes (1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error).
- **Security** — HTTPS (TLS: confidentiality, integrity, server auth), HSTS, CORS (which origins may read cross-origin responses), CSP (restricts script/style/image sources; a strong CSP blocks XSS and data injection), session cookies (`Secure`, `HttpOnly`, `SameSite`), authentication (`WWW-Authenticate` / `Authorization`, Bearer tokens, API keys).
- **Sub-pages** (linked from the homepage): HTTP headers, methods, status codes, HTTPS, caching, CORS, cookies, compression, content negotiation, ALPN, Binary HTTP, Canonical URLs, Client Hints, Conditional Requests, CONNECT-TCP, Data URLs, Hreflang, HSTS, HTTP Connection, MASQUE, Media Types, Oblivious HTTP, Origins, Percent-Encoding, Privacy Pass, Problem Details, Protocol Upgrade, Punycode, QUIC, Range Requests, Redirections, HTTP Request/Response, Resource Hints, HTTP Sessions, Soft 404, HTTP Streaming, Structured Fields, URI/URL/URN, WebDAV, WebTransport, Well-Known URIs, WHEP, WHIP, WebSocket, WebSocket Secure.

## How to use this for bounty hunting

When a target behaves oddly, check the relevant page before guessing: a strange 3xx is a redirect rule, not a bug; a missing `SameSite` or `HttpOnly` is a cookie-flag finding; a permissive CORS config is a real finding; cache headers decide whether a cache-poisoning attempt is even possible; method support (e.g. PUT/DELETE enabled) changes the attack surface. Deep HTTP knowledge is what turns "weird response" into a precise finding — this site is the quick lookup for it.
