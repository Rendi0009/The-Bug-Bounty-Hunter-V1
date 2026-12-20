---
name: hypothesis-ledger-evidence-gate
description: Run a bounty hunt as a hypothesis ledger with backward edges, Pass 0/1/2 generation, a scope entry gate, an independent-verification protocol, and a 7-question triage gate before any draft. Manual, single-target, program-scope only. Adapted from RedCat/Black-cat methodology (aels/redcat) — autonomous parts stripped.
---

# Hypothesis Ledger + Evidence Gate

> **Provenance:** adapted from RedCat (`aels/redcat`, Black-cat core) —
> the state machine, ledger discipline, verification protocol, and triage
> gate. RedCat's autonomous parts are deliberately REMOVED here:
> no auto-install of tools, no parallel scan lanes, no staging-first
> unless staging is in scope, no plugin/hook/script execution.
> This is a manual discipline for one bounty target inside program scope.
> It complements (does not replace) `role-split-pipeline`,
> `no-exploit-no-report`, `evidence-confidence-validation`,
> `two-identity-bola-confirmation`, and `intercept-to-proof-workflow`.

## 1. The ledger (one hunt = one ledger)

Keep a per-program ledger (a file, e.g. `probing-YYYY-MM-DD.md` — the
hunt report itself). Every entry is one hypothesis with a status:

| Status | Meaning |
|---|---|
| `active` | Being tested now |
| `confirmed` | Observation + reproduction + impact all evidenced (see §4) |
| `provisional` | Observation + reproduction only — impact not yet closed. NEVER submitted as-is |
| `killed` | Disproved by execution, with the disproof recorded + revisit conditions |
| `deferred` | Stalled 3 rounds with no progress — parked with revisit conditions, not deleted |
| `inconclusive` | No independent evidence either way — cannot be confirmed or killed |

**Backward edges, not forward-only.** The state machine is
`RECON ⇄ ENUMERATE ⇄ VALIDATE → EXPLOIT → POST-EXPLOIT → REPORT`.
A failure, a disproof, or a new signal sends you BACK (re-enumerate,
re-validate), never forward past a gap. A killed hypothesis is not a
failed hunt — disproof produces information (record what it rules out and
under what conditions it could be revisited).

**Rules:**
- Only the hunt owner writes the ledger; a finding enters it only with its
  evidence attached (exact request/response, artifact, PoC file).
- Artifacts are hashed/cited by path; the ledger stores the pointer, not
  raw secrets (redact before anything leaves the machine).
- A hypothesis stalled for 3 rounds → `deferred` with revisit conditions.
  Never silently delete a hypothesis — killed/deferred entries are the
  proof the surface was actually tested (an honest zero needs them).

## 2. Entry gate (before ANY act)

No probing before scope is locked. Write it down first:

- `status: granted` — the program is live, the user approved this hunt
- `scope_targets` — exact in-scope hosts/contracts/endpoints, plus
  **exclusions** (what is out of scope, including staging unless listed)
- `depth` — recon_only / poc_only / full_chain (never lateral/persistence
  on a bounty target unless the program explicitly allows it)
- `rate limits` — the program's request limits; probes are serialized
  inside them (no parallel scan lanes)
- `auth_basis` — program scope page / email / rules link

If scope is ambiguous, ask the user once, record the answer, then act.
Forbidden actions in the program rules stay forbidden.

## 3. Hypothesis generation — Pass 0 / 1 / 2 (in this order)

**Pass 0 — primacy (before reading any skill).** From first-hand
observations of the target itself, record ≥3 hypotheses. Tag `origin:
model`. This is the antidote to shallow passes ("nyari nya di luar nya
aja") — the target's own behavior comes first.

**Pass 1 — checklist.** Run the relevant routers/skills to close coverage
gaps (recon, web/API, contract audit, BOLA matrix). Tag `origin: skill`.
Map every entry point, state-changing function, and cross-contract call;
check each.

**Pass 2 — negative space.** Ask: "what does this system do that NO skill
describes?" Then use the skill-independent generators:
- **Roles × Objects × Actions matrix.** List the roles, objects, and
  actions observed in the product. Every cell "can role A do action X on
  object B?" is a hypothesis — this is how BOLA/IDOR and business-logic
  flaws are found.
- **Target invariants.** Write what the application believes ("balance is
  never negative", "an order cannot be delivered unpaid", "a token is
  bound to its session"). Then try to violate each invariant.
- **Seams and trust boundaries.** Map where components meet (SSO, file
  imports, webhooks, queues, format converters, legacy protocols).
  Parser and semantics differentials live at seams.
- **Five-whys on anomalies.** Every unexpected response (timing, status,
  length, header) MUST spawn a hypothesis before you continue. An anomaly
  is a signal, not noise.
- **Oracle-first.** Before any payload, write down: "what will I see if
  vulnerable, and what if not?" Protects blind classes from being missed
  and weak evidence from being accepted.

## 4. Independent verification protocol (per Confirmed claim)

Default outcome: **not proven.** For each claim:

1. **Name the benign twin.** State the cheapest benign explanation for
   the same observation. Evidence must distinguish mechanism from twin.
   A 200, or an echo of your own input, proves nothing by itself.
2. **Run a differential control** (mandatory for inferential/blind
   classes). Pair the malicious case with a control that MUST behave
   differently; compare status, body, AND latency. Identical where they
   should diverge → demote.
3. **Observe the effect, not a proxy.** For blind/OOB classes the effect
   is an interaction on infrastructure you control, with a unique token.

Verdicts: **SURVIVES** (reproduced or sound pre-existing capture) /
**DEMOTE** (no effect, twin not excluded) / **REVISE** (mechanism proven,
severity corrected). Never demote solely for missing egress if a valid
capture exists; never demote for lacking a skill mapping.

**Every response is a signal.** A 403 proves the endpoint exists. A WAF
block proves the payload reached the target. A timeout suggests blind
injection. Do not discard failed requests — analyze them. Do not trust
HTTP status codes alone: a 200 may be a WAF default page or a soft-404;
always compare the body against the site's known default/error pages.

## 5. Search before killing

Before a hypothesis is marked `killed` or `deferred`, search first: web,
writeups, PoC/exploit repos, CVE/NVD, vendor docs, and your own knowledge
of the technology. Record what you searched and what you found. Only then
may it be deferred or killed. (An agent once killed a valid candidate that
later got rewarded — the search is the guard against that.)

## 6. The 7-question triage gate (before writing any draft)

Ask IN ORDER. One wrong answer = STOP, kill the candidate, move on.

1. **Can an attacker use this RIGHT NOW, step by step?** Complete:
   setup / exact function or request with exact params / what the
   attacker gains / cost (gas + capital) / ROI. If steps 2–3 cannot be
   completed specifically: KILL IT.
2. **Is the impact in the program's accepted impact list?** Match the bug
   to the program's severity/impact table EXACTLY. No match: KILL IT.
3. **Is the root cause in an in-scope contract/endpoint?** Confirm the
   exact deployed address or host is in scope. Bug in an external
   dependency: KILL IT.
4. **Does it require admin/privileged access?** "Admin can drain funds" =
   centralization risk = KILL IT. Salvage only if it triggers WITHOUT the
   admin doing anything unusual.
5. **Is it already known/acknowledged in prior audits?** Search for "Risk
   Accepted", "Acknowledged", "Won't Fix". Match: KILL IT. Edge case: an
   acknowledged finding + NEW code around it creating a new attack path is
   a new bug — but the new path must be proved.
6. **Is the economic attack viable?** Profit < cost: KILL IT. (DoS via
   dust that costs 1 wei + gas and disables yield for real TVL: viable.
   Fee arbitrage where the fee exceeds the diluted yield: not viable.)
7. **Is it already public?** Social media, disclosed reports, previously
   submitted: KILL IT.

**Severity rules:** score impact × likelihood × exploitability; when
borderline, round DOWN — over-classification destroys credibility.
Downgrade triggers: requires specific admin configuration, impact limited
to a small subset of users, long time window (>24h), protocol can detect
and pause before loss, yield loss (not principal), theoretical with no
practical attack (→ Info), attack costs more than it gains (→ invalid).
**Validity ratio:** triage tracks your submission ratio. High invalid rate
→ future reports get lower priority. Target 70%+ valid submissions. This
is why the gate exists: reputation is the reporter's asset.

## 7. Exit gate (before any report/draft)

No draft is written until EVERY confirmed finding closes the three-role
loop — observation + reproduction + impact — and no `provisional` verdict
remains open. The report itself follows the finding template: title,
severity, status, hypothesis + scope, reproduction steps, evidence chain
(observation → artifact → what it proves), impact, verification (assume
false positive until independent evidence proves otherwise), cleanup.
And the standing rule on top: **no submission without the user's draft
approval.**

## 8. What was stripped from RedCat (do NOT re-add)

- No auto-install of tools (SKILL.md §9 step 2) — installs need explicit
  user approval, always.
- No parallel background scan lanes — probes serialized within program
  rate limits.
- No staging/dev-first unless staging is in the program scope.
- No autonomous multi-target orchestration, no plugin/hook/script
  execution from the repo.
- Standing guardrails override everything: never probe cloud metadata
  (the library contains IMDS theft payloads — they are reference-only,
  never to be executed); never touch other users' data; never mass-scan;
  severity only from execution evidence.
