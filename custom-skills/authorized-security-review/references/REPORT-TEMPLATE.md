# Report template

Write the submission in English unless the program requires another language. Fill every section. Submit only after the operator's explicit go, through the official program channel. Attach a minimal, replayable proof — not a dump of third-party data or real funds.

Replace the placeholders. Delete the comments in italics before you submit.

## Title

`[Asset] [Control] [Impact in one line]`

Example: `PATCH /api/orders/{id} missing object-level authorization allows cross-account order read`

## Summary

Two or three sentences: what is wrong, who can trigger it (unauthenticated, any logged-in user, a specific role), and the concrete security impact.

## Program, asset, and scope

- Program / page:
- Asset (URL, package, contract, repo, commit):
- In-scope rule that covers this asset:
- Exclusions checked (and why this is not excluded):

## Severity

- Program scale (and the exact impact box you are claiming, if the platform uses one):
- Honest rationale (who the actor is, what they gain, preconditions, whether a restart or existing monitoring downgrades it):

## Steps to reproduce

Numbered, complete, and limited to accounts or data the reviewer controls.

1.
2.
3.

## Proof (baseline vs test case)

- Baseline request and response (status, length, relevant headers or body excerpt):
- Test-case request and response:
- Why this demonstrates a real control failure, not a tool false positive:
- Replay method (curl, script, Foundry test, local fork — how a reviewer can re-run it):

## Impact

What an unauthorized actor can actually do. Stay factual. No access to real third-party data was taken; describe what the proof shows would be possible.

## Root cause

The missing or incorrect control (for example: authorization checked only on the first id in a batch, `file:` URLs allowed in a renderer, no `chainId` in a signed message).

## Remediation

Concrete fix and, if useful, a short note on how to regression-test it.

## Related material

Duplicates, prior audits, known issues, or public references you already checked, and why this is distinct.
