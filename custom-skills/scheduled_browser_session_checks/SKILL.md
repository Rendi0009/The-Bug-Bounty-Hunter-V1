# Browser Session, Route Switching, and Connection Checks

## Probe the live session first

- Open the dashboard and read its state before you start any login flow.

- Leave a live session alone and do the scheduled work from it.

- Never log out of a session you intend to reuse.

- Treat a login page as an expired session, not as proof that work was attempted.

## Switch route at once when a route is blocked

- Change browser, profile, or sign in route in the same run when the current route returns a block such as a 403 on authorisation, a dead session that will not restore, or a page that never loads, instead of reporting the failure and waiting to be told to switch.

- Work through the other runnable routes you already have, such as a fresh browser window, the other saved sign in method, a connector or API for the same service, or a direct page on the same service, before any failure report.

- Report a failure only when every runnable route has actually been tried or the remaining step needs money, a new account, or verification only the user can do, and name the routes tried so the user can judge that it is genuinely stuck.

- Keep the human verification limit separate from route switching, because a second browser does not pass a human check, while a blocked authorisation route often works from another browser or sign in method.

- Carry the switch into the saved instructions for a recurring job that hit the block, so the next scheduled run starts from the working route instead of repeating the dead one for days.

## Treat each approval as scoped

- Treat a saved-login approval as valid only for the exact site and job scope that received it.

- Never tell the user that an approval for one job covers another site or a new manual check.

- If a new approval card appears, report it once with the site and the job that needs it, then stop that run.

- Do not start a login flow in a background run when no approval for that scope is already recorded.

## Secure approval before starting a background connection

- Make one lightweight connection attempt to the host that needs approval before you launch a daemon or start a pairing loop.

- Stop when that attempt waits on an approval card, and report the host and the one action the user must take.

- Do not retry the connection while the approval is missing, because each retry creates another approval card.

- Do not restart a daemon that died while its approval was missing until the approval is recorded.

- Fetch a fresh pairing code only after the approval is recorded, and pair at once because a code can expire in minutes.

## Schedule from the observed countdown

- Read the session countdown or expiry time when the dashboard shows one, and base the next check on that time.

- Schedule the next check before the session ends when the goal is only to confirm that it is still live.

- Do not rely on a fixed interval that is longer than the session lifetime.

- Do not create a duplicate one-off retry for the same approval blocker while the original approval is still missing.

- If the session has already ended, schedule one retry at the next time the user is likely present, and say so in the report.

## Report one blocker and stop

- Report the result, the single blocker that remains after the runnable routes are tried, and the next check time in a short report.

- Do not repeat an explanation from an earlier run when the blocker has not changed.

- Do not promise that the next run will succeed until the needed approval has been recorded for that scope.

- Keep the browser tab on the page the run reached, and say which page it is on.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to approve the saved login once for the exact scheduled job before the first unattended run.

- Shorten the check interval for a service whose sessions end in hours rather than days.
