---
name: role-split-pipeline
description: Split a bounty hunt into roles (recon → probing → severity) so no role labels severity except the last one, which concludes only from execution evidence. Adapted from Decepticon's OPPLAN + independent finding_verifier and the user's 11 Dec 2026 lesson.
---

# Role-Split Pipeline

## The lesson (user, 11 Dec 2026 ~01:36 WIB)

An old bounty agent of the user's labelled everything "CRITICAL FINDING" without
testing — e.g. a frontend reading `?impersonate=` from the URL and sending it as
a header was labelled account takeover, even though anyone can send any header
with curl; what matters is whether the backend validates the token, and the
agent never tested it. Three months later the same agent ran 7 probes on a
lending contract, all clean, one known rounding-dust case, and reported "no
Critical/Medium yet" — then asked where to dig next. What changed was not the
model but the workflow: the pipeline was split per role, and a severity label
could only be given by the last role, concluding from data gathered by the
previous roles. An agent brave enough to say "found nothing" is worth more
than one that cries CRITICAL at everything.

## Roles (one role, one job, no overlap)

| Role | Job | May NOT do |
|---|---|---|
| **Recon** | Read source line by line, map every flow/entry point/state-changing function, pin deployed commits, list hypotheses with file/line refs. | Assign severity. Write "Critical/High/Medium" anywhere. |
| **Probing** | Execute PoCs against real code (local Foundry/Hardhat/LiteSVM fork, or read-only live calls / sandbox API with two accounts). Record raw output: return values, reverts, balances, status codes. | Conclude impact. A reverted call is data, not a verdict. |
| **Severity (final role only)** | Read ONLY the probing evidence. Assign severity from executed impact: what changed on-chain/backend, for whom, how much, under what preconditions. | Use frontend appearance, parameter/header presence, or recon speculation as impact. |
| **Reporter** | Write the draft from the severity role's verdict + PoC evidence. No shell, no new tests — words only. | Inflate, soften, or add claims the evidence does not support. |
| **Human (user)** | Approve the draft before any submission. | — (submission needs explicit approval, always) |

## Rules

1. **Severity comes only from execution evidence.** A parameter/header that
   reaches the frontend proves nothing. Test what the backend enforces:
   does the backend check the token/signature/ownership? What happens with
   a forged, replayed, or swapped value? If it was never executed, there is
   no severity — there is a hypothesis.
2. **One hypothesis, one clean state.** A failed probe must not colour the
   next one. Each PoC runs from a fresh state with a one-by-one control
   (e.g. Maxy H-1: batch header update vs one-by-one control).
3. **Honest zero is a result.** If all probes are clean, report "no findings"
   with the probe count and what was covered. Never re-label a known/accepted
   issue (rounding dust, documented risk) as a finding to fill the gap.
4. **No role may do another role's job.** The recon role does not run PoCs;
   the probing role does not assign severity; the reporter does not invent
   impact. If a role needs data it does not have, it asks for it — it does
   not guess.
5. **Scope is a written contract first.** Before probing: written scope,
   safe window / test accounts where the program offers them, blackout
   windows respected (cf. Decepticon `plan/roe.json`, Hookdeck blackout).
   Never probe cloud metadata; never touch other people's accounts/data.
6. **After N failed attempts, stop and re-plan** (PentAGI reflector pattern).
   Do not loop a retry that has already failed (broken relay, garbled vault
   login, blocked endpoint). Record it, try another path, report.

## Anti-patterns (from the user's story)

- Labelling ATO from a `?impersonate=` param or an `X-...` header without
  executing a request with a forged value against the backend.
- Calling a finding "Critical" because the vulnerable code *looks* bad,
  while the PoC shows the loss is zero, temporary, or requires a trusted
  actor (cf. Maxy H-1 rated Medium 5.9, not Critical; Yearn H-A1 Medium
  5.9 despite a real revert).
- Reporting a documented/accepted risk as a new finding (MaxyLock §16,
  Squads design invariants, audit-listed items).
- Inflating severity to "fill" a report when the hunt came back empty.

## When to use

Every bounty hunt, before recon starts. State the roles explicitly in the
probing brief so each worker knows which role it is and what it may not do.
