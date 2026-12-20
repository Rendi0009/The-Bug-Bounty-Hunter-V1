---
name: idor-to-bola-methodology
description: Use for authorization testing methodology in bounty hunting — IDOR, BOLA, BFLA, nested objects, cross-account and cross-tenant access, with a systematic multi-account testing matrix.
---

# IDOR to BOLA — authorization testing methodology

Condensed from "IDOR to BOLA — Mastering Authorization Bugs in Bug Bounty" (mahfujwhh, 3 Sep 2026). Full text: `~/workspace/bug-bounty-reports/learning/idor-to-bola.pdf` (23 pages). Pairs with the `api-authorization-and-bola` skill — this one is the methodology and checklist; that one is the probing playbook.

## Core concepts

- **Authorization = what an authenticated user is allowed to do.** A hidden frontend button is not authorization; the server must enforce it.
- **IDOR** (Insecure Direct Object Reference): the server returns an object without checking it belongs to the requester (e.g. `GET /api/invoices/5002` with user A's token returns B's invoice).
- **BOLA** (Broken Object Level Authorization): the API-security term for the same failure at the object level. Don't fixate on the acronym — focus on the authorization decision.
- **BFLA** (Broken Function Level Authorization): can a user execute a function they shouldn't (e.g. `POST /api/admin/users/123/delete` as a regular user)?
- **Horizontal privesc:** same role, another user's object. **Vertical privesc:** lower role reaching admin functions.

## Where to look

- Object references everywhere: path, query param, JSON body, form data, headers, cookies, GraphQL variables, multipart fields — not just IDs in the URL.
- **Nested objects:** `GET /api/organizations/A/projects/123/invoices/456` — check authorization at every layer of the hierarchy, not just the top.
- **Cross-account workflows:** invite, share, transfer, collaborate, assign — and what happens after access is revoked.
- **Cross-tenant (SaaS):** Tenant A must never reach Tenant B's users/projects/invoices.
- **All HTTP methods:** an object may be read-protected but modifiable — test GET, POST, PUT, PATCH, DELETE.
- **Worked example (Tip #83 — IDOR in API profile updates):** `PUT /api/users/123/profile` — change the user ID in the path and check whether your authenticated account can modify another user's profile information. If the server does not verify ownership or authorization on the write, that is IDOR — and a write IDOR outranks a read IDOR on the impact ladder (modifying another user's account beats merely viewing it).
- **Beyond IDs:** UUIDs are not safe by themselves — UUIDs leak via web archives, VirusTotal, urlscan. Authorization failure is the requirement, not predictability.
- **Business logic + authorization:** e.g. a free-plan user calling a hidden invite endpoint the backend still accepts; subscription restrictions enforced only in the frontend.

## Systematic testing

Build an authorization matrix (objects × users/roles) and verify expected behavior instead of randomly changing IDs. Use two test accounts (A and B) where permitted: A creates object A, B creates object B, capture A's requests, replay against B's objects with A's token, and confirm denial. Keep tokens strictly separated (A token → A object).

## False positives — not a finding

Public objects, legitimately shared resources, admin access that is legitimate, predictable IDs alone, hidden endpoints alone, different response codes alone. A finding needs: unauthorized access + sensitive data/action + real security impact.

## Impact ladder

Viewing another user's public username < viewing private invoices < modifying another user's account < performing admin actions. The class alone doesn't set severity — explain the actual consequence.

## Checklist (authorized testing only)

Multiple accounts created; user-owned objects and roles identified; org/team boundaries mapped; object relationships mapped; GET, modification, and delete authorization tested; admin functions checked; nested resources, cross-account and cross-tenant boundaries checked; subscription restrictions and sharing/invitation workflows checked; object lifecycle checked; impact validated.

## Identifier predictability (from a 187-report case study)

Video: "IDOR - how to predict an identifier? Bug bounty case study"
(Bug Bounty Reports Explained, https://www.youtube.com/watch?v=wx5TwS0Dres).
The study classifies the IDs vulnerable apps actually used, and how hunters
predicted them:

- **Decimal IDs shorter than 8 digits** — directly enumerable.
- **Decimal IDs 8 digits or longer** — still enumerable, just slower; rate
  limits and monitoring decide whether it is practical.
- **Name / email as identifier** — guessable from public info (usernames,
  emails in profiles, URL slugs).
- **UUID** — not enumerable on its own; needs a leak (archive, urlscan,
  VirusTotal, API responses, shared links) to become reachable.
- **Other non-bruteforceable** — random tokens, hashes; same rule: useless
  without a leak.
- **Hexadecimal IDs of 8+ digits** — enumerable in principle; cost depends on
  the keyspace and the server's rate limiting.
- **Hash** — only useful if the hash is of something predictable (e.g. an
  MD5 of a sequential ID or an email).

Rule of thumb: predictability sets the *cost* of enumeration, authorization
failure sets the *finding*. A UUID that leaks in a public URL is as good as a
sequential ID. Always check where IDs surface (responses, JS bundles, shared
links, exports) before deciding an object is unreachable.

## Real disclosed reports — study material

- **Awesome Bugbounty Writeups, IDOR section** (5 writeups):
  https://github.com/devanshbatham/Awesome-Bugbounty-Writeups#insecure-direct-object-reference-idor
  - Disclose private dashboard chart name/data in Facebook Analytics
  - Disclosing privately shared gaming clips of any user
  - Adding anyone (incl. non-friend/blocked) as co-host in a personal event
  - Page analyst could view job application details
  - Deleting anyone's video poll
- **Top IDOR reports from HackerOne** (254 reports, ranked by upvotes):
  https://github.com/reddelexc/hackerone-reports/blob/master/docs/tops_by_bug_type/TOPIDOR.md
  (the old `tops_by_bug_type/TOPIDOR.md` path 404s — the file moved under
  `docs/`). Dominant patterns in the top 50: GraphQL mutations/queries with
  an unchecked object ID (delete/edit/ download), cross-tenant IDOR,
  payment/order IDOR (view or modify another user's order, card, or billing),
  email or `member_id` change leading to account takeover, delete-anything
  variants, unauthenticated IDOR on public endpoints, and authorization
  bypass by changing the HTTP method.
- **54 full disclosed IDOR report texts** (maverickNerd/HackerOneReports):
  `~/workspace/bug-bounty-reports/hackerone-idor-reports/InsecureDirectObjectReferenceIDOR/`
  — note: this clone failed an execution-risk check, so treat it as
  **text-only reference**: read the .txt files, never run, copy, or install
  anything from it. Sampled report 194594 (Uber partners, $500, Medium): a
  driver could upload/overwrite documents for other drivers on a
  multi-driver account, including the account administrator — privilege
  escalation via a write IDOR on an upload endpoint.

## Rules

Only test in scope, with your own accounts, under the program's rules. A confirmed finding goes through the standard report structure with a concrete impact statement.
