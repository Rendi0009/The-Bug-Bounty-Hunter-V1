---
name: oauth-account-linking-csrf
description: Use when testing OAuth account linking in bounty hunting — check whether the linking callback is bound to the session that started it, or an attacker's provider account can be attached to a victim's profile leading to account takeover.
---

# OAuth account linking CSRF → account takeover

Condensed from "When OAuth Works Correctly and Security Doesn't: A Bug in OAuth Account Linking" (Nexus0xFault, 6 Nov 2026). Full text: `~/workspace/bug-bounty-reports/learning/oauth-account-linking.pdf` (8 pages). Real finding, reported through the official channel, status fixed, platform unnamed at the security team's request.

## The bug

Login and account linking look identical from the outside, but the server's job differs: linking must also ensure the external account is attached to the profile of the person who **started** the operation. In the vulnerable app:

- The `state` value existed and was validated — but was never tied to the session that created it.
- On callback, the app took the target account from the **current session** instead of the context saved at the start.

Result: the outcome of one linking operation was applied to a different account. This is CSRF in account linking. It is not a provider bug (Microsoft OAuth worked correctly) — it is the application's logic.

## Attack flow (attacker account A, victim account B — researcher's own accounts)

1. Attacker starts "Link Microsoft account" on the site, authenticates with their own Microsoft account, clicks Agree.
2. Microsoft redirects to `website/callback?code=…&state=state_attack`. Attacker intercepts this in Burp and never follows it — keeping a valid, unused callback URL tied to their Microsoft account.
3. Attacker sends the saved callback link to the victim (email, web page).
4. Victim, logged in to the platform, opens the link. Server sees a valid code and a recognized state, never checks the state was issued to a different session, and links the attacker's Microsoft account to the victim's profile.
5. If the platform allows sign-in via a linked provider, the attacker signs in with "Sign in with Microsoft" and lands in the victim's account — **account takeover**.

Conditions: victim must be logged in and have no provider account linked yet (logged-out victim → 401; already-linked victim → error). The callback is an ordinary top-level GET, so SameSite=Lax cookies still send. The authorization code is short-lived, so the victim must open the link soon after the attacker obtains it.

## Why standard checks didn't help

State present + unexpired + validated is not enough if it isn't bound to a session. `redirect_uri` and single-use codes don't help either — the code is valid, unused, and goes to the legitimate `redirect_uri`. PKCE only stops this if the verifier is bound to the session that started the flow.

## Testing checklist (own accounts only, in scope)

- Is the original user context preserved through the whole transaction?
- Can the authorization result be applied to a different account?
- Is `state` bound to a specific session? Is the PKCE verifier?
- How does the server determine the target account in the callback?
- How does the callback behave logged out, or with the provider already linked?
- Can one external identity be linked to two profiles? What if it's already linked to someone else?
- Is re-authentication required before adding a new sign-in method?
- Can you sign in through the linked provider? (Confirm this step — don't assume it.)
- Compare Login vs Account Linking: differences between the two implementations often reveal the flaw.

## Impact and fix

If sign-in via the linked provider works, this is account takeover; the access may survive a password change as long as the link stays active. If not, an unwanted external identity in the profile is still an integrity violation. Fix: bind `state` (and PKCE verifier) server-side to the session and user that started the flow; take the target account from saved server-side context and reject mismatched sessions; make the transaction single-use; require re-authentication before adding a sign-in method; notify the account owner of every new link.

## Rules

Test only with your own accounts, in scope, under the program's rules. Never test against real users, never mass-exploit. Report with the standard structure, including the confirmed sign-in step if it works.
