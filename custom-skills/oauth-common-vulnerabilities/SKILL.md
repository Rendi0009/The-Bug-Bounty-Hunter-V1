# OAuth Common Vulnerabilities (Doyensec)

Source: "Common OAuth Vulnerabilities", Doyensec, 30 Jan 2025,
https://blog.doyensec.com/2025/01/30/oauth-common-vulnerabilities.html
(+ OAuth Security Cheat Sheet PDF linked from the article).
Pairs with `oauth-account-linking-csrf` (the state-binding account-linking
writeup) — this skill is the full attack catalogue and checklist.

## Flows to know before testing

- **Implicit**: token returned directly to the user agent — discouraged, not
  in OAuth 2.1; token exposed to XSS / bad `redirect_uri`.
- **Authorization Code**: code exchanged server-to-server with client
  credentials; token never reaches the user agent.
- **Authorization Code + PKCE**: `code_verifier` / `code_challenge` (plain or
  S256); the recommendation for public clients (SPA, mobile).
- **Client Credentials**: machine-to-machine, no user involved.
- **Device Authorization**: user code + verification URL on a second device.
- **Resource Owner Password Credentials**: removed in OAuth 2.1, do not use.

## Attacks and checks

1. **CSRF (login CSRF / code injection into a victim session).** The browser
   consuming the authorization code differs from the one that started the
   flow; attacker coerces the victim into the attacker's authorization
   context. Mitigation: `state` parameter, bound to the session that started
   the flow (see `oauth-account-linking-csrf` — an unbound `state` is the
   same class on account linking).
2. **Redirect attacks.** `redirect_uri` must be validated by **exact**
   comparison — origin, host, port, and path. Common mistakes: validating
   only the domain, allowing subdomains/subpaths/wildcards, partial path
   matching, regex misuse. An open redirect or user-controlled page on an
   allowed origin leaks the code via `Referer` or the redirect itself.
3. **Mutable claims.** Users are identified by `sub`, but apps often fall
   back to `email` or handles. Some providers do not guarantee those are
   immutable — e.g. "Login with Microsoft" using the `email` claim: an
   attacker creates their own Azure AD org with any unverified email and
   takes over the victim's account on the client. Check: does the client
   identify users by `sub` (immutable) or by a mutable claim?
4. **Client confusion.** In the Implicit flow for authentication, the client
   must verify the token was issued for **its own Client ID**. Otherwise an
   attacker collects tokens issued for their own site and replays them
   against a victim site that accepts any Google token. Also: if the app
   accepts access tokens at all (even on an Explicit flow), it effectively
   downgrades to Implicit. Fix: **never accept access tokens from
   user-controlled parameters**; verify audience/client_id (steps 8–10 of
   the secure implicit flow in the article).
5. **Scope upgrade.** The `scope` parameter is not in the RFC for the Access
   Token Request in the Authorization Code flow. If the authorization server
   trusts a `scope` sent there, a malicious app can upgrade the scope of a
   code taken from a user callback. Mitigation: ignore `scope` in the token
   request, or verify it matches the scope from the authorization request.
6. **Redirect scheme hijacking (mobile).** Custom schemes
   (`com.example.app://oauth`) can be registered by any app on the device,
   so a malicious app can intercept the authorization code. Android intent
   filters are lenient — the less specific the filter, the wider the net;
   paradoxically a very specific legitimate filter is easier to bypass
   without user interaction. Mitigation: use PKCE, and prefer verified links
   (Android `autoVerify` + `assetlinks.json`) / iOS Associated Domains over
   custom schemes.

## Testing checklist (authorized scope only)

- Map every OAuth flow the app offers (login, link, SSO) and which grant
  each uses; note any Implicit flow still live.
- `state`: present? random? bound to the starting session? validated on
  callback? Reuse across sessions?
- `redirect_uri`: exact-match validation? Try subdomain, subpath, wildcard,
  open-redirect host, `Referer` leak, trailing-slash / encoding tricks.
- Identity claim: `sub` or `email`/handle? Can the claim value be chosen or
  changed at the provider?
- Token acceptance: does any endpoint accept an access token (or `id_token`)
  from a user-controlled parameter? Is `aud` / `client_id` verified?
- `scope` in the token request: accepted? Can it be raised above the
  authorized scope?
- Mobile: custom scheme or verified link? Is PKCE used? Can another app
  register the same scheme?
- Session binding after OAuth: does linking an account merge sessions, or
  create a fresh one? (Cross-check with `auth-flow-testing`.)

## Rules

Only test OAuth flows that are in scope, with your own accounts, under the
program's rules. An OAuth finding is usually account takeover — prove it with
two test accounts (attacker + victim) and a clean reproduction; never test
against real users' accounts.
