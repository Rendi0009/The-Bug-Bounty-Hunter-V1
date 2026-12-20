---
name: auth-flow-testing
description: Use when testing authentication on a web target — trace the full login flow, map session/token behaviour, compare auth states, and build the identity model before testing authorization.
---

# The Login Worked. But What Actually Proved I Was Authenticated?

Source: Fateyaly, 3 Oct 2026 (Freedium export of a Medium post). PDF: `~/workspace/bug-bounty-reports/learning/login-authenticated.pdf` (31 pages).

## The core question

A login form looks simple — username, password, click Login, redirect to dashboard, you're in. The security question is: **what exactly convinced the server you were authenticated?** The username? The password? A session cookie? A bearer token? A JWT? A server-side session? Authentication is the **server-side process that establishes and maintains an identity for subsequent requests** — not the page that says "Welcome back, Alice."

## Authentication vs authorization

- **Authentication**: who are you? (identity established)
- **Authorization**: what are you allowed to do? (access decision)

A system can authenticate correctly while making an authorization mistake. That distinction is where broken access control lives — see the `idor-to-bola-methodology` and `api-authorization-and-bola` skills for the next layer.

## How a login actually works

1. Browser posts credentials (`POST /login`).
2. Server validates them, establishes authenticated state, creates/associates a session.
3. Server sends the browser a session identifier (`Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Lax`) and redirects.
4. The redirect is NOT the authentication — the session state is. Every later request carries the evidence (`Cookie: session=abc123`), and the server decides what that evidence means.

`Set-Cookie` (server → browser, "store this") vs `Cookie` (browser → server, "here it is"). A session ID is a **reference** to server-side state (user, authenticated flag, created/expiry times) — it is not your password, and the visible cookie does not contain all the security logic.

## What to test

- **Missing session**: remove the cookie — does the endpoint 302 to login or 401? That reveals the authentication boundary.
- **Invalid session**: `session=invalid-value` — does the server correctly reject it? (Behaviour matters, not the specific status code.)
- **Cookie attributes**: `Secure` (HTTPS only), `HttpOnly` (no `document.cookie` access — restricts one exfiltration path, not immunity), `SameSite` (Strict/Lax/None — cross-site sending). Scope: `Domain` and `Path` matter when apps span subdomains (app/admin/api.example.com).
- **Logout is more than a redirect**: after logout, replay a previously captured authenticated request — is the old session still valid? That tells you more than the logout page does.
- **Session expiration**: idle timeout, absolute lifetime, server-side invalidation, logout, password/security events, admin action. Observe the implemented policy; don't assume it.
- **After a password change**: which sessions/tokens survive — Session A? B? Mobile? Other browsers? Refresh tokens? Observe, don't assume.
- **Multiple sessions**: laptop/phone/tablet, multiple browsers — some systems keep them all, some invalidate, some offer "log out all devices."

## Token-based authentication

- Bearer tokens (`Authorization: Bearer <token>`): ask where it's issued, how transmitted, how long valid, how revoked, what identity it represents, what happens on expiry and after logout.
- **JWTs: read them, don't worship them.** Header.Payload.Signature; the payload may show `"role": "customer"` — that does NOT mean you can change it to admin. The signature and server-side validation decide whether the token is accepted. Client-visible data is not automatically trusted server state.
- **Refresh tokens**: access token + refresh token adds another layer — lifetimes, rotation, revocation, storage all need mapping.

## The 7-step practical workflow (authorized app or lab)

1. **Capture the login** — method, endpoint, parameters, content type, response, redirect.
2. **Record the authentication state** — Set-Cookie, Authorization header, access/refresh tokens, session identifier.
3. **Capture the first authenticated request** — e.g. `GET /dashboard` with the cookie — now you know how the state is actually used.
4. **Map authentication-dependent endpoints** — requests that fail when auth is removed (`/api/profile`, `/api/orders`, `/api/settings`, `/api/messages`…).
5. **Compare states** — same request with no session / valid session / expired session / invalid session; observe the differences.
6. **Trace logout** — capture the logout request, then determine what happens to the previously authenticated state.
7. **Document session behaviour** — cookie attributes, expiration, logout, token lifetime, authentication boundaries.

## Methodology notes

- **Don't turn every authentication test into exploitation.** Most of the work is understanding how identity is established, represented, maintained, expired, and terminated. Only then can you meaningfully investigate whether it behaves incorrectly.
- **Build a model, don't just collect cookies.** Ask: where does auth begin, what request establishes it, what proves identity afterward, where is the session stored, how is it transmitted, when does it expire, what invalidates it, what happens after logout, can multiple sessions coexist, how are sensitive account events handled, which endpoints depend on the auth state?
- **The chain so far**: Subfinder (subdomain discovery) → DNS resolution → HTTP probing → Nmap (port/service discovery) → Burp Suite (HTTP requests) → parameters/headers → application behaviour → **authentication (sessions/tokens)** → authorization. Each stage reduces uncertainty; don't jump from "open port" straight to "vulnerability."
- **The next question**: two authenticated users, same object (`GET /api/orders/1001`) — what should happen? That is the authorization model, and it is where IDOR/BOLA testing starts.
