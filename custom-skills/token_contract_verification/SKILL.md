# Token Contract Verification

## Ask once for the missing context

- Ask the user once for the network and what to check when they send only a contract address.

- Start the check after that one answer instead of discussing the address further.

- Do the check on the network the user names and say which network you used.

## Match the address to the official source first

- Find the contract address as published by the project itself through its official site, official bot, or official announcement before you report any explorer finding.

- Compare the address the user sent with the published address character for character.

- Report a match or a mismatch before you interpret holder counts, supply, or explorer labels.

- Treat a single holder with all supply as expected when the official source shows distribution has not started yet.

- Treat a mismatch as the main finding and stop before you present the token as the official one.

## Read explorer facts without framing them as a verdict

- Read the explorer for contract type, symbol, decimals, supply, deploy date, transaction count, contract balance, and holder list.

- Say whether the explorer shows a verified badge clearly and say what the badge actually covers when it is absent.

- Say whether a suspicious label sits on one transaction or on the token itself.

- Present a new, quiet, or concentrated token as new, quiet, or concentrated, and do not call it a scam from those facts alone.

## Label team claims as unverified

- Label funding, user counts, distribution dates, listing dates, and no presale claims as team claims until an independent source confirms them.

- Give the distribution and listing dates the team states and say they have shifted before when that is true.

- Say whether a market price exists and say there is none when the token is not trading yet.

- Do not assume the user joined the project bot or app, and ask once when that matters.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Tonviewer](https://tonviewer.com/) for TON jetton master contracts. Carry the exact contract address into the check and verify symbol, decimals, supply, holder list, deploy date, and transaction labels there.

## Alternatives for better results

- Check the official announcement again when the explorer and the official source disagree, instead of trusting the first result you saw.

- Wait for distribution to start before you judge holder concentration, when the official schedule says distribution has not started yet.

- Ask the user for the official link when you cannot find a published contract address, instead of reporting explorer facts as if they were the official token.
