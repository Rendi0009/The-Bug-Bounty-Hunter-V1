---
name: muse-active-learning
description: Muse active learning — when a task is stuck, results don't match, or about to lower the bar / say impossible / ask user to pay or supply info: check memory first, search GitHub/official docs for a method, vet it, use it, and record methods the user is satisfied with; promote a method to its own skill after repeated proven use. Adapted from shuo4476-ship-it/muse-active-learning (MIT).
---

# Muse Active Learning (adapted)

Source: `shuo4476-ship-it/muse-active-learning`, commit `368da72` (11 Dec 2026), MIT, 386 stars.
Vetted text-only: repo is 3 Markdown files (SKILL.md + 2 templates) + 1 promo image. No scripts,
no install hooks, no API keys, no exfiltration. Upstream files were not copied; this is a summary
adaptation. The upstream AGENTS.md routing snippet was NOT installed — changing global standing
instructions needs explicit user instruction.

## Core loop

1. **Classify the blocker.** Non-technical: answer directly. Login/authorization/payment that only
   the user can do: say exactly what is needed and hand over once. If an active-learning flow for
   the same problem is already running, continue from the current step instead of restarting.
2. **Memory first, search second.** Reuse methods already confirmed and satisfactory in memory
   (`~/MEMORY.md`, `~/memory/`, existing custom skills via skill_search). Only search externally
   when no applicable method exists.
   - Sanitize every external search query: strip secrets, tokens, personal data, internal
     paths/addresses/project details. For errors, search the public error code or a redacted snippet.
   - Prefer official docs, then GitHub projects/Issues. Check source credibility, applicability,
     license, required permissions, and cost. One solid option is enough to recommend; gather
     alternatives only when comparison matters.
   - If search is blocked or nothing fits, report which sources were checked and the exact blocker
     — never silently lower the bar or declare impossible without this pass.
3. **Use and verify.** State why the method was chosen and its limits. Verify the result against
   the scope the user last confirmed; missing/mismatched parts re-enter the loop instead of being
   reported as done.
4. **Record what worked.** Only record methods the user confirmed and is satisfied with: problem,
   solution/repo, key steps, limits (license/cost/rate limits), use count, improvement count,
   last-updated date. Increment use count on each successful reuse; increment improvement count
   only for verified, user-approved improvements.

## Promotion to a standalone skill

- When one method has been used at least 5 times with at least 2 verified improvements, propose
  promoting it to its own skill — once. If the user defers/declines, wait until they raise it
  again or the agreed revisit point.
- After approval, write the skill with clear trigger conditions, steps, and limits; verify it is
  searchable; replace the method entry with a one-line index pointing at the skill.

## Adaptations to this workspace's rules (override upstream where they conflict)

- Upstream says confirm with the user before using any new solution. Here: free, low-risk,
  reversible methods within already-authorized work proceed directly without asking ("gak usah
  nanya, klo bagus langsung simpan" / work free shares end to end). Confirm first only for money/
  deposit/fees, new accounts, new permissions, credential use, outbound sends, or anything
  irreversible. A new use, added permission, or added cost on an approved method re-triggers
  confirmation.
- Free-only: paid tools/APIs found while searching are reference-only unless the user explicitly
  approves spending.
- Any repo/tool found via this loop is vetted text-only before use; offensive/autonomous tooling
  stays reference-only; manual-only on bounty targets per program rules; never export session
  cookies or paste credentials into found tools.
- Recording methods goes through the normal memory system / custom-skills, not a separate
  upstream `memory/方法.md` file, and never stores secrets or personal data beyond what memory
  already holds.
- User "Stop"/"Wait"/"Skip" halts the loop for that item immediately; do not keep searching.
