# path-encoding-auth-bypass

Auth-bypass technique: percent-encode path characters one by one to slip
past a path-based auth check. Source: user-shared tip, 10 Dec 2026 — their
own case: `/api/wl/users` returned 401, `/api/%77l/users` (w → %77)
returned 200 OK with the protected data. Vulnerability since fixed; reward
pending at time of writing.

## Why it works

Auth middleware and the router often see different strings. The auth check
may match the raw path (`/api/wl/users` → protected → 401), while the
router (or a later layer) URL-decodes the path before dispatching
(`/api/%77l/users` → decoded to `/api/wl/users` → served → 200). Any
mismatch between the layer that enforces auth and the layer that routes is
a bypass candidate.

## Method

1. Find an endpoint that returns **401 Unauthorized** (or 403) for a
   protected resource. Record the exact response (status, body shape).
2. Encode path characters one at a time with percent-encoding: replace a
   single character with its `%XX` hex form (e.g. `w` → `%77`, `u` →
   `%75`, `s` → `%73`). Try each character position in turn, then the
   first character of each path segment.
3. Variants to try per position: lowercase hex (`%77`) and uppercase hex
   (`%77` is the same — hex letters: `%4a` vs `%4A`); double encoding
   (`%2577`); encode the whole segment; encode `.` as `%2e`; encode `/`
   as `%2f` only if the server accepts it (many reject encoded slashes).
4. A bypass is confirmed only when the response returns **200 with the
   actual protected data** — not an error page, empty body, or generic
   content. Compare against the 401 baseline.
5. Apply the same trick to other auth-gated paths on the same app, and to
   IDOR/BOLA endpoints (an object URL that 401s for account B may 200 with
   an encoded character).

## Guardrails

- Only on in-scope targets, inside the program's rules. This is an
  auth-bypass test — do it only where auth testing is allowed.
- Verify the 200 really returns protected data. A 200 with no data is a
  false positive.
- Stop at first proof. Do not use a bypass to read other customers' data
  beyond the minimum needed to prove the issue, and never keep or use it.
- Many servers/WAFs normalize percent-encoding before auth — results vary
  by stack; a negative result on one app proves nothing about another.

## Related skills

- api-authorization-and-bola, idor-to-bola-methodology — use this trick
  inside the BOLA matrix whenever an endpoint answers 401/403.
