---
name: unknown-is-not-a-pass
description: Verification discipline from defensive IR (malware-hunt-and-removal): score every check PASS / FAIL / UNKNOWN in an evidence table; UNKNOWN is never a pass; re-check after a reboot; absence of one artifact is not proof of clean. Adapted for bounty hunting — a hunt is only closed when every hypothesis is resolved with evidence.
---

# UNKNOWN Is Not a Pass

> **Provenance note:** adapted from the defensive incident-response skill
> `malware-hunt-and-removal` (oxbfnohom, MIT) — its verification table
> (Phase 5) and the rule "absence of one artifact is not proof of clean".
> This is a manual verification discipline. It does not require that repo,
> and it must never be used as a reason to run its removal scripts.

## The rule

A hunt — bounty or incident response — is only closed when **every**
hypothesis on the list has a resolved verdict with evidence behind it.
The verdict table has three values, and they are not interchangeable:

| Verdict | Meaning | Counts as done? |
|---------|---------|-----------------|
| **PASS** | Checked, evidence shows the thing is absent / enforced / fixed | Yes |
| **FAIL** | Checked, evidence shows the thing is present / broken / exploitable | Yes — it is a finding (or a refuted candidate, recorded with the evidence) |
| **UNKNOWN** | Could not check (no access, timed out, needs elevation, target unreachable, session expired) | **No — never a pass** |

An UNKNOWN left in the table means the hunt is unfinished, not clean.
A program closed with UNKNOWNs still open is a hunt that stopped early —
the exact failure mode behind "nyari nya di luar nya aja" (user, 8 Dec
2026).

## How to use it (bounty version)

1. **Write the table before probing.** One row per hypothesis from recon
   (e.g. Bullpen H-2, H-5, H-3; Maxy H-1…H-6; Squads H-1/H-2), plus one
   row per coverage area (every entry point / state-changing function /
   cross-contract call you mapped).
2. **Score each row only from execution evidence** (see
   `evidence-confidence-validation`): what command/request/PoC ran, what
   exact response came back (quote it verbatim — see
   `intercept-to-proof-workflow`), and what the control run did.
3. **UNKNOWN rows get a reason, not silence.** "needs ticket reply",
   "needs live browser bundle mapping", "private repo (404)",
   "session expired". Each UNKNOWN is a concrete next step or a stated
   blocker — never a blank cell.
4. **Re-check after a state change.** In IR the rule is "reboot, then
   re-run the hunt" — persistence re-arms at logon. In bounty the
   equivalent: re-run the PoC on a fresh state (fresh fork, fresh
   accounts, fresh nonce) before calling a finding confirmed; a PoC that
   only passes once, on one crafted state, is not confirmed.
5. **Present the verdict as the table, not a one-liner.** "Zero findings"
   is only honest when the table shows every row PASS or FAIL-with-evidence
   and zero UNKNOWNs. If UNKNOWNs remain, say so: "closed with N UNKNOWNs
   (list them)" — that is the honest zero the user asked for (11 Dec 2026).

## The three IR rules, translated

- **"Absence of one artifact is not proof of clean."** One refuted
  candidate does not close a program. Across H-1 refuted + H-2 zero-loss
  + H-3 untestable = closed as zero *payable*, with H-3 honestly marked
  untestable — not "Across is clean".
- **"Block the control channel before you delete persistence."**
  Removal order matters because the thing re-installs itself. In bounty:
  think in full chains (foothold → persistence → C2 → payload), not
  single artifacts — a Low that re-arms is worth chaining; a Critical
  that cannot re-arm is worth less than it looks.
- **"A clean AV verdict is not an acquittal."** A clean scan / a passing
  audit / "no findings in the last audit" is not evidence. Only your own
  executed checks count.

## Anti-patterns

- Marking a row PASS because the check *would* have failed loudly if the
  bug existed (absence of noise is not evidence).
- Deleting UNKNOWN rows from the table to make the report look complete.
- Calling a program "clean" when the highest-value hypothesis was never
  testable (private repo, missing test account, blackout window) — say
  "untestable" and name the blocker.
- One PoC run, one state, no control — then "confirmed". Reproduce on a
  fresh state or mark confidence down.
