---
name: evidence-confidence-validation
description: Separate severity, confidence, and evidence for every finding, and measure detection quality with precision/recall against a labeled ground truth. Adapted from VulnForgeTH's finding model and validation harness, and the user's 11 Dec 2026 lesson (severity only from execution evidence).
---

# Evidence — Confidence — Validation

## The rule

Every candidate finding carries three separate fields, and they are never
allowed to collapse into each other:

| Field | Question it answers | Never derived from |
|---|---|---|
| **Severity** | If real, how bad is the impact? | A guess, a frontend appearance, or the scariness of the code |
| **Confidence** | How sure are we that it is real? | The severity (a Critical-looking bug is not automatically certain) |
| **Evidence** | What exactly did we execute and observe? | A static warning, a theoretical path, or a single ambiguous sample |

A finding is only as strong as its weakest field. A High-severity claim with
Low confidence and no executed evidence is not a finding — it is a hypothesis
waiting for a PoC.

## Confidence levels (honest)

- **Confirmed** — reproduced by execution with a control run that behaves
  correctly without the trigger (e.g. Maxy H-1: batch header update skipped
  the slash window and the filler kept 0.01 BTC + full 0.315 ETH refund;
  one-by-one control slashed correctly). One sample is never "confirmed"
  without reservations — a single observation can be a fluke, a cache, or
  a misread.
- **High** — executed and reproduced, but with a caveat triage could raise
  (e.g. Maxy H-3.1: key B read key A's order with 200, but `/status` is the
  documented way to check an order — the caveat goes INTO the draft).
- **Medium** — mechanism executed, but the impact depends on a precondition
  you have not yet demonstrated (a trigger someone else must perform, a
  trusted actor, a narrow time window).
- **Low / Info** — observed but not exploitable, or a mechanism that executes
  with zero victim loss (Across H-2: replay confirmed, victim loss 0 —
  Notice, not payable).

## Validation harness (measure yourself, don't trust yourself)

Before believing a detection method (a checklist, a grep pattern, a probe
shape), measure it against a **labeled ground truth** — cases where you
already know which findings should and should not fire:

- **TP** — an expected finding the method detected.
- **FN** — an expected finding the method missed (a detection gap).
- **FP** — a finding the method reported that the case explicitly forbids
  (a false positive). In **strict mode**, any detection not in the expected
  set also counts as FP (unlabeled noise).
- `precision = TP / (TP + FP)` — of everything flagged, how much was real.
- `recall = TP / (TP + FN)` — of everything real, how much was found.

With a zero denominator, report 1.0 (nothing was asserted/expected: vacuous),
and say so — do not hide it.

Apply this to your own hunting: after each program, count what your recon
hypotheses predicted vs what probing confirmed. A method with high recall but
low precision is a noise generator — it produces "CRITICAL FINDING" labels
that burden triage and damage the reporter's reputation (user's lesson,
11 Dec 2026). A method with high precision but low recall is a shallow pass —
it misses the small gaps (user: "cari dari celah sekecil apapun").

## Rules

1. **No severity without evidence.** Severity is assigned after the PoC,
   from measured impact only (who loses what, how much, under what
   preconditions, permanent or recoverable).
2. **Write the counter-argument yourself.** If triage could close it as
   by-design, documented risk, or accepted behavior, put that caveat in the
   draft. Let the evidence argue; do not hide the counter-argument.
3. **One sample is not confirmation.** Reproduce, or mark confidence down.
4. **An honest zero is a completed hunt.** Probes run, nothing reproduced —
   report the probe count and coverage, not a padded severity.
5. **Never probe cloud metadata.** No finding is worth it; the scope check
   blocks it always, even in lab mode.
