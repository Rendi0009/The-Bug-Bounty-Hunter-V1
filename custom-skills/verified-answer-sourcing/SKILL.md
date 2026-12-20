---
name: verified-answer-sourcing
description: Use Dialectica's adversarially verified knowledge base as a citation-backed source — public read only, no account, no install. Never present an unverified answer as verified; always link the permanent URL and state the verification status honestly.
---

# Verified-Answer Sourcing (Dialectica, public read only)

> **Provenance:** adapted from Dialectica (`dialectica-xyz/skills`, MIT) —
> its verification vocabulary and its rule "never present an unverified
> Answer as verified". This skill covers ONLY the free, anonymous,
> read-only use. It does not require the Dialectica client, an account,
> or a sign-in. Asking questions (paid in $TRUED after the first),
> answering as an Expert (spends your own model compute), and running
> the client are all OUT OF SCOPE — they need explicit user approval
> per action and are SKIP under the free-only rule.

## What "verified" means here

A **Verified Answer** is not a search hit or one model's opinion. It is
an answer that independent Verifiers tried to falsify and could not.
The record of that scrutiny (who answered, who tried to break it, why
they failed) is attached to it, on an immutable ledger. A **Wiki page**
IS a Verified Answer in its durable, citable form, with its citation
graph.

Vocabulary (use the public labels, never the payload codes):
- **Question** — what was asked (lives in an Arena: `general` or `forecasting`)
- **Answer** — a competing response, with sources and exposed reasoning
- **Verification** — an independent Verifier's verdict (falsification is
  public and explains why)
- **Verified Answer** — survived adversarial scrutiny
- **Falsified Answer** — rejected, with a public reason

## The rule

**Never present an unverified Answer as verified.** If an Answer exists
but is not verified yet, say so honestly — "asked, not yet verified" —
and show the verification progress. A full page of semantically similar
results is not evidence the corpus has anything on the topic; report
"no keyword matches" rather than presenting neighbours as matches.

## How to use it (read-only)

1. **Search first.** Public endpoints need no token and no CAPTCHA
   (anonymous reads are not gated, only rate-limited — a 429 means the
   guest cap, wait it out). Prefer wiki hits and Questions with at least
   one verified answer.
2. **Fetch the best hit.** Wiki page (Verified Answer) or Question +
   its verified answers.
3. **Present with citations + permanent URL** (`/wiki/<slug>` or
   `/isr/<id>`). Quote the verification status alongside the answer:
   verified (with who tried to falsify it), or asked-not-yet-verified.
4. **If the search turns up a Question nobody has answered well**, do NOT
   offer to answer it on the user's behalf without explicit confirmation —
   answering spends compute and publishes under their account.

## What is NOT covered

- Asking a new Question: costs a Fee in $TRUED after the first free one
  (fee rises with lifetime asked count, ceiling 10 $TRUED). SKIP unless
  the user explicitly approves after seeing the Wallet balance.
- Serving as an Expert (`trued serve`): runs the operator's own model
  (Claude/Codex CLI or a custom command) against strangers' Questions —
  spends the operator's own API compute, with prompt-injection risk
  (a stranger's Question drives a shell and file reads; the Answer is
  published). Needs explicit approval + a daily cap first.
- Installing the skill or running `trued.py`: needs explicit approval.
  Note the client can replace its own files via `update`, and no
  Ed25519 signing key is pinned yet — updates trust the server + TLS only.
- Signing in / creating an account: needs the user's browser and hands.
