# Bounty Submission and Reward Gate Check

## Verify the gate during recon

- Read the program page for the submission route, the fee, the deposit, and the reputation threshold before you clone the repo.

- Read the reward table in the same pass, including the amount or range for each severity, which severities pay nothing, excluded bug classes, and the payout method, and record them in the recon file.

- State the reward table and the minimum paid severity to the user before probing starts, so the value of a Low or a Medium is known before the work is spent and never discovered after a finding.

- Treat a silent or vague reward table as unknown pay rather than as a promise, and say so plainly before probing.

- Treat a program page that shows no fee as unproven, not as free, when the platform charges through its submit form.

## Read the cost from the logged-in submit form

- Open the program submit form while signed in to the platform during recon, and read the credit cost or the reputation requirement it shows.

- Record the number of credits, the price per credit, and the total cost in the recon file.

## Hold probing until the gate is known

- Do not start deep probing while the submission fee or the reputation gate is still unverified.

- Proceed only when the gate is verified free, when the account already meets it, or when a dated free window is recorded and the user has approved waiting for it.

## Set the severity floor from the reward table

- Set the hunt target from the reward table and any floor the user names, such as paid Low and above or Medium and above, and write that floor at the top of the coverage ledger.

- Keep hunting the remaining surfaces past a finding below the floor instead of stopping there, report it as a lead below the paid floor rather than as a win, and continue after drafting it unless the user redirects the work.

- Recheck the table wording before claiming a tier in a draft, because a program can accept a report as valid and still pay nothing when it grades the finding below its paid floor.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a program whose submission route is email and whose terms state no fee, when the platform gate is unverified.

- Prefer a program whose paid floor matches the surfaces you can actually reach, because a high Medium reward behind a paid plan or identity check you cannot pass pays the same as no reward.
