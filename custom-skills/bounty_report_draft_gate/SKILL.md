# Bounty Report Draft Gate

## Report the finding and its evidence level at once

- Tell the user what was found, where, and what the proof shows or still lacks as soon as the finding or candidate is identified, before drafting, so they never learn of it only by asking.

- Keep updating the user while duplicate and by design checks run, instead of going quiet until a draft exists.

- Label the evidence level in that first report, such as executed proof, code level candidate, or unproven lead, and never call a candidate valid or assign it a proven severity tier before the proof runs.

- Name what proof is still missing for a candidate and the concrete route to get it, such as a local test, a fork test, or a second account check, before you talk about sending anything.

## Find the standing format before drafting

- Search memory and the saved report skills with `muse.memory_search` and `muse.skill_search` for the report format the user already settled on before you write the first draft.

- Read the closest report skill in full and draft to that format the first time.

- Write the draft itself in English when the program works in English, even when the chat with the user is in another language, and keep only your explanation to the user in the chat language.

## Run the pre-write gates

- Confirm the finding is in scope, not a known duplicate, and tested only on accounts you control before you write it up, and re-verify by execution before you call it verified or claim a proven severity.

- State severity only from what the backend or contract actually enforced in your proof, never from a parameter, header, or frontend behavior alone.

- Report an honest zero or an inconclusive result plainly when the proof does not hold, instead of inflating the finding to fill the format.

## Write the draft in the full structure

- Open the draft with the scope, duplicate, safe testing, and verification checks, in that order, before the title.

- Title the report with the bug type, the exact location, and the proven impact.

- Follow the title with a summary of what is wrong, where it is, and what an attacker gains.

- Give the severity with a CVSS score and vector, and justify each metric from the proof.

- Write reproduction steps a stranger can follow from zero, with the exact requests or calls and the observed responses.

- Attach or quote the proof of concept that demonstrates the impact, and state plainly what it does not demonstrate.

- Close with the realistic impact, a concrete recommendation, and additional information such as the CWE and OWASP category.

- Leave any requested bounty amount out of the draft unless the program form explicitly asks for one, because the program sets the reward from its own table.

- Treat a short summary, a list of headings, or a one line version of each section as a status note and never as the draft, because approval given on a summary is not approval of the report text.

## Show the draft before sending

- Show the full finished draft in the chat itself, not only a note that a draft is ready, and wait for approval of that exact text before submitting it or emailing it to the program.

- Put send choices in front of the user only after that full text is in the same message or an earlier one, and when the user says send before seeing it, show the full draft first and ask for approval of that text.

- Treat an email to a security address as a submission under the same gate, never as a lighter step that can skip approval.

- Treat a general continue or go ahead as approval to keep working, never as approval to send a draft the user has not seen.

- Send without a fresh approval only when the user has explicitly authorized direct submission of that named report in advance.

- Disclose at once, with what was sent and to whom, when a report leaves before approval, and show the corrected full version before any follow up is sent.

- Stop and report to the user when the submission form asks for a fee or a credential only they can supply, instead of paying or improvising.

## Check the send route before offering to send

- Verify the exact submission route, address or form, fee, and any payout detail the form requires before you offer to send, so an offer never has to be withdrawn after the user accepts it.

- State the evidence level again beside the offer, so the user decides with the missing proof in view rather than after a refusal.

- When a limit blocks the proof or the send, say once and plainly what cannot be done, what is saved, and what lawful next step remains, then stop instead of repeating apologies or debating the limit while the user repeats the order.

- Keep the saved draft and its evidence level recorded when sending is parked, and name that parked state in later status reports instead of presenting the finding as submitted or dropped.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Score the draft against the program reward table wording before sending, so the claimed severity matches the tier the program actually pays.

- Keep one bug per report and file a separate draft for each additional finding, so triage can accept or reject each on its own proof.
