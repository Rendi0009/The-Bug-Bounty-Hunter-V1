---
name: two-identity-bola-confirmation
description: Confirm a BOLA/IDOR with the same request sent under two independent identities and compare the real responses. Adapted from VulnForgeTH's permission comparator and the Maxy H-3.1 two-key sandbox test.
---

# Two-Identity BOLA Confirmation

## The rule

A single-identity test can only show what **you** can access. It can never
prove that **someone else's** data is exposed. To confirm a BOLA/IDOR you
must send the **same request twice, under two independent identities**, and
compare the real responses.

## Procedure

1. **Two genuinely separate identities.** Two accounts, two API keys, two
   sessions — created independently (e.g. Maxy H-3.1: two `POST /sandbox/keys`
   calls, each minting a separate partner account). A second key under the
   same account is not a second identity.
2. **Same request, both identities.** Identical method, URL, body, headers
   except the credential. Change nothing else — any other difference is a
   confounding variable.
3. **Compare status + body:**
   - Identity A (owner): 200 with the resource → baseline.
   - Identity B (non-owner): 200 with the same resource → **BOLA confirmed**
     (read). 404/401/403 → **ownership enforced, refuted**.
   - For writes: only compare idempotent methods (GET/HEAD) by default.
     Comparing POST/PUT/DELETE needs an explicit opt-in and a non-destructive
     target — a write that succeeds under B is a state change on someone
     else's data; never do it on a live target without authorization.
4. **Check what is actually exposed.** A 200 that returns only public or
   redacted fields is not the same as a 200 that leaks private data. Record
   exactly which fields differ between owner and non-owner responses
   (Maxy H-3.1: non-owner responses redacted `externalId` /
   `externalCustomerId`, but still exposed state, substatus, and amounts).
5. **Check the surrounding routes.** If every sibling route returns 404 for
   non-owners and one route returns 200, that inconsistency is the finding —
   and also the first thing triage will ask about. If the route is the
   documented public way to check a resource (e.g. a status lookup keyed by
   an unguessable ID), write that caveat into the draft yourself.

## What counts as confirmation

- Same request, two identities, owner gets 200, non-owner gets 200 with
  private fields → **confirmed** (subject to the severity rules in
  `evidence-confidence-validation`: measure the impact, rate honestly).
- Non-owner gets 404/401/403 on every route tested → **refuted**. Report it
  as a refuted candidate, not silence — a refuted BOLA matrix is evidence
  the surface was actually tested.
- One identity only, or a 200 whose body you never compared field-by-field
  → **not confirmed**. Mark it potential, not confirmed.

## Anti-patterns

- Testing with two keys that belong to the same account and calling it
  "two-account".
- Comparing different requests (different IDs, different bodies) and
  blaming the difference on authorization.
- Calling a read BOLA "Critical" when the IDs are unguessable 32-byte random
  values with no enumeration path and the exposed fields are low-sensitivity
  (Maxy H-3.1: Low, CVSS 3.1 — the unguessable ID and the redaction are part
  of the severity, not footnotes).
- Mutating another account's data to "prove" a write BOLA on a live target.
  If the write matters, prove the mechanism on a sandbox/local target first
  and describe the live impact from the read evidence.

## When to use

Every BOLA/IDOR hypothesis in the matrix (Bullpen H-2/H-5, Hookdeck H-2,
Fastmail H-1/H-7, BetterTeam H-1/H-3). No BOLA draft is written without a
two-identity comparison behind it.
