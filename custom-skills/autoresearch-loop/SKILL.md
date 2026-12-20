# autoresearch-loop

Autoresearch loop for bounty hunting and optimization tasks, adapted from
joeyta.ng "How I made $13,000 in one prompt" (Huawei ICPC Challenge, Nov 2026).
The author won $13k + a trip to the ICPC World Finals by running an
agent loop on Claude Code/Codex for ~7 days (~$1,200 of tokens) without
understanding the task himself. Every computationally verifiable task is a
scaling problem: hillclimb on a good, generalizable metric.

## When to use

Any verifiable, multi-attempt task: bug bounty probing across many flows,
PoC development, optimization. Use it when one shallow pass is not enough
and the work can be split into parallel attempts scored against a metric.

## The loop

1. **Seed external inspiration (ideator agent).** Agents rabbit-hole into one
   idea or give up too easily. Run a dedicated ideation agent that reads
   papers, specs, audits, and profiling info of the current attempt to
   generate diverse ideas for the next cohort. For bounty: the ideator reads
   audit reports, known-issue lists, and the current PoC results, then seeds
   new hypotheses per flow/entry point.
2. **Generalized unseen testsuites (most important).** Agents overfit to the
   eval suite. Promotion must be based on large, randomly generated UNSEEN
   test sets that estimate the real test population. Never reuse the same test
   cases across generations. Test suites must have low variance (same
   submission scores about the same across runs). For bounty: a hypothesis is
   promoted only if its PoC reproduces on FRESH states/inputs, not just the
   one crafted repro — vary amounts, actors, orderings, and contract states.
   Red-team the environment first so it is anti-cheese before pouring
   compute in.
3. **Profiling and visibility tooling FIRST.** Build tooling so agents can
   inspect a run and know exactly when and why something fails, before doing
   the work. Saves tokens and context rot, and turns a failing good idea
   (buggy implementation) into a success. For bounty: Foundry/Hardhat
   traces, state diffs, and a one-command PoC runner the agents can call.
4. **Merge winners, learn from losers.** When parallel attempts produce more
   than one winner, merge the winning ideas instead of picking one. Inspect
   losers: did it lose because it does not generalize, or is there an
   iteration of it that does?
5. **Keep it simple.** Do not overengineer. Think, then solve — do not create
   problems for yourself.
6. **Scale what works.** If an agent does something as well as you, it is
   scalable and you are not. Even ~5% worse at the mean, 1000 of them win.
   Spend energy on the workflow and ideas, not on subagent work.

## Bounty-specific rules

- Strictly-better promotion: an attempt is submitted/kept only if it passes
  a strict bar on the unseen suite. The author relaxed "strictly better on
  every workload profile" mid-run because it was losing juicy gains — relax
  deliberately, not by accident, and record the change.
- Assume organizers (or triagers) generate unseen cases with AI: have an
  agent role-play the organizer/triager and generate workload profiles from
  their perspective.
- Most time goes to running test cases, not R&D. Budget for it.
- Keep a human in the loop for submissions: agents propose, the user approves
  the draft before anything is sent. Never submit without approval.

## Source

- https://blog.joeyta.ng/posts/huawei-icpc-challenge
- Companion repo linked in the post (scripts only, "slop" per author).
