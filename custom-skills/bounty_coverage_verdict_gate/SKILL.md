# Bounty Coverage Verdict Gate

## Finish one project before starting the next

- Hunt one program at a time until it is finished or genuinely blocked, instead of running several programs in parallel and leaving each one half tested.

- Move to the next program only when the current ledger is exhausted, when every remaining side needs money, identity verification, or a decision only the user can make, when the program is parked waiting on an external approval or reply, or when the user redirects the work.

- Say which program is active whenever you report progress, so a switch never looks like a finished hunt.

- Queue programs the user shares in the order they arrived and name the active one and the queued ones, instead of starting each new link as it lands.

- Stay on the active program when an older queued program resurfaces in a background result, and report that result as parked work rather than drifting back to it mid hunt.

- Run the submission and reward gate check found with `muse.skill_search` during recon for the active program, and put its fee, reward table, and paid severity floor at the top of the ledger before probing.

## Park a blocked program and work the next one

- Park the active program and start the next queued one when the only remaining step waits on an external approval, a trial activation, or a reply, instead of idling on the wait.

- Record the parked program, its ledger state, and the exact event that unblocks it, and return to it when that event lands or the user redirects.

- Report the park and the new active program in one short message, so waiting work never looks finished and new work never looks like drift.

## Keep a coverage ledger from the first pass

- List the in scope surfaces before probing, covering the public side, the authenticated side, a second account for cross account checks, the API and its object identifiers, uploads and downloads, billing and invoice objects, redirects and callbacks, client bundles and chunks, cookies and session handling, and any mobile or sister app the scope names.

- Mark each surface tested, untested, or blocked as work proceeds, and record what was actually executed on it rather than what was only read.

- Read the closest saved coverage skill found with `muse.skill_search` before the hunt and fold its checklist into the ledger, instead of hunting from memory.

- Add a surface to the ledger the moment recon reveals it, because a side found late and never marked is the side a clean verdict later hides.

## Never call a program clean while sides remain

- Report interim results with their exact scope, such as the public side clean so far with the second account and bundle checks still untested, and never shorten that to clean or no bug.

- Keep hunting the untested reachable sides in the same chain when the user says continue, instead of waiting to be told each remaining side one by one.

- Name every untested side and its blocker in any status report, and treat a side blocked by a paid plan, a missing second account, or a human check as blocked rather than tested.

- Give an honest zero verdict only when the ledger shows every reachable in scope surface executed, or every remaining surface blocked for a stated reason the user can judge.

- Reopen the verdict without defensiveness when the user names a side you had not tested, add it to the ledger, and test it before repeating any zero.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Reuse the ledger from a previous program as the starting checklist for the next one, then add the surfaces that program uniquely exposes.

- Review the ledger after each program for the surface class that was almost skipped, and put that class near the top of the next ledger.
