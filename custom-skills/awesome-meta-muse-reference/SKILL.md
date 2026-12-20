---
name: awesome-meta-muse-reference
description: Sourced catalog of 156 real Meta Muse use cases (ezcat207/awesome-meta-muse) across admin, shopping, travel, work, save-money and more, plus copy-paste recurring-automation prompts. Use for automation ideas adapted to this user, not as verified capability claims.
---

# Awesome Meta Muse — Use-Case Catalog

Source: github.com/ezcat207/awesome-meta-muse (commit e89ba13, 23 Sep 2026),
independent community list, CC0 curation, not affiliated with Meta. Adapted
summary; upstream files were read as text only, nothing installed or run.
Complement to `awesome-muse-reference` (cszach list: prompting tips +
connector vetting) — this one is sourced real-world cases + prompt blocks.

## How to read it (important)

- 156 cases, 16 categories, each linked to an original X post, collected
  2026-09-19 from musecases.netlify.app. Maintainer explicitly did **not**
  re-verify claims: dollar savings, time saved, and "end-to-end" wording are
  as-claimed by posters inside Muse's first hype window. Treat as idea
  pointers, never as proof a workflow works today, in Indonesia, or free.
- A TODO section lists widely-cited stories with no traceable primary source
  (Adobe subscription hunt, Costco call, musician ad-ops, fake celebrity
  photo) — do not repeat those as fact.
- Several cases involve payments, bookings, phone calls, health, insurance,
  bank/trading connections, or mass account creation. Those do not transfer:
  free-only rule, money/deposit/new-account/phone-verification stops, and
  draft approval for outbound sends all still apply. US-specific services
  (DMV, Plaid, Zocdoc, Ticketmaster, Instacart) usually don't apply here.

## Idea patterns worth adapting

- **Save-money audits:** scan receipts/subscriptions for forgotten recurring
  charges; renegotiate bills via support chat; track price drops and claim
  credits/refunds; clear stalled returns. Adapt: periodic subscription and
  refund/claim checks on the user's own accounts, report first, cancel or
  claim only on his word.
- **Admin offload:** unsubscribe sweeps, form filling, appointment hunting,
  data-broker opt-out emails, domain/service migrations end-to-end with a
  checklist. Adapt: batch the boring steps, stop at identity/payment gates.
- **Watch-and-notify:** monitor stock, slots, prices, or pages and ping only
  on change. This matches the existing daily-check pattern; keep reports
  change-only, inside proactive hours.
- **Build small tools:** CRM, dashboards, trackers, mock tests, content
  calendars, channel audits (YouTube/IG/X growth dashboards). Adapt: prefer
  a Space/artifact over a new external account or paid service.
- **Chief-of-staff digest:** inbox triage + job alerts + ticket watch in one
  morning summary; newsletter roundups replacing a self-hosted agent setup.
  Adapt within the email rules: bounty replies and verification codes only,
  no general Gmail profiling.
- **Goal-to-plan:** convert a goal into shopping/recipe/invite/form steps, or
  map a licence/certification path (requirements, study plan, providers).
  Pairs with `openai-define-goal`.

## Prompt blocks kept (from /prompts, CC0)

Recurring automations sized for the free tier — run on yourself first and
watch the usage gauge before promising them to anyone else; quota is tied to
the account and cannot be resold, only output/time can.

- **Recurring digest:** "Every day at [time], check [source/topic] and send
  a 5-bullet summary: headline plus one line of context. Skip anything that
  hasn't changed since yesterday."
- **Light inbox triage:** "Check my inbox once a day at [time]. Flag urgent
  items, draft short replies to routine requests (draft only, don't send),
  and give a one-line count of unsubscribed/archived." (Here: narrow to the
  authorised email scope.)
- **Batch classification:** "Sort each item into [categories]; return the
  same list with a category column plus counts per category."
- **Shopping test / merchant self-test / competitive scan:** search Shopify
  stores under a price cap, show top options with price and shipping, and
  explicitly **don't buy yet**. Useful to see how a store/listing appears to
  an agent shopper. Checkout itself needs the normal purchase approval;
  note the upstream claim that Amazon blocks Muse checkout — verify live
  before relying on it.

## Skip

Make-money cases built on trading accounts, bitcoin wallets, or resale
arbitrage; health advice beyond admin/scheduling; mass social-account
creation; anything requiring paid tiers, US-only services, or connecting
bank/brokerage credentials. News/hype framing in the linked guides
(aiextracash.com income plays) is marketing, not evidence.
