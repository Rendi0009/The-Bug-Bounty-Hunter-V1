# Daily Browser Quota Completion

## Read the quota before you start

- Read the quota, the remaining count, and the reset time from the live page before you do any counted action.

- Record the starting remaining count and the target count for that run.

- Treat the starting remaining count as the work for that run, even when another item in the same run already succeeded.

## Work the quota to zero in the same run

- Continue counted actions in the same run until the page shows no counted actions remain.

- Do not stop after one counted action to test the flow unless you then continue to zero in that same run.

- Work a large quota in batches inside the same run and re-read the remaining count after each batch.

- If the browser task interrupts, resume the same run and pick up from the last verified remaining count.

## Verify before you report

- Re-read the live page after the last counted action.

- Confirm the remaining count is zero and the counted control is inactive or the page states no actions remain.

- Report the quota as complete only after that re-read confirms zero remaining.

## Report a partial result honestly

- If you cannot reach zero, report the run as incomplete.

- Give the completed count, the remaining count, the blocker, and the next attempt time.

- Do not ask the user to finish the remaining count unless a blocker only the user can clear stopped the run.

- Do not fold a partial count into a report that reads as a completed daily run.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a connector or API for the same service when one exists, instead of repeated browser actions.

- Start the run with enough time before the quota reset so an interruption can still be resumed in the same run.
