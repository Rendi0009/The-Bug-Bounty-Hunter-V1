# Volatile Live Facts and Trading Prices

## Check live status before you answer it

- Treat a leaderboard rank, points total, balance, follower count, team activity claim, and last update date as volatile facts that expire, the same as a price.

- Check the live source in the same turn before you answer a question about the current value, and give the value with the time you checked it.

- Give the last known value only with its date attached and say plainly that you have not checked it since, when you cannot reach the live source.

- Never present a remembered rank or points total as the current one, because the user may be looking at a newer figure while you answer.

- Read the numbers on a screenshot the user sends digit by digit, and say that a live recheck can differ by the time you open the page.

- Say you could not find or open the page when that is what happened, instead of filling the gap with an older figure.

## Judge project liveness from team presence, not from a running app

- Separate three different claims when the user asks whether a project or its team is alive: the app or testnet still runs, named team members are publicly present, and independent operators such as validators exist.

- Never answer a team presence question with testnet or app activity, because a chain can keep producing blocks after the team goes quiet.

- Read the actual date shown on the docs, changelog, or last post you cite, quote that date, and work out how long ago it was from the date itself instead of guessing a relative age.

- Name the team members you can verify, or say plainly that the team is anonymous or not publicly visible, instead of claiming the team is present.

- Say who operates the validators or nodes when you cite them, because team run validators do not prove independent activity.

- Correct a wrong date or rank plainly with the verified value as soon as you find it, and name what the earlier answer got wrong.

## Tell a fact question from an opinion question

- Give a rough opinion at once and label it an estimate when the user asks for a kira kira opinion, instead of launching a check they did not ask for.

## Treat every searched price as a stale snapshot

- Label each price you quote with its source and the time it was recorded.

- Never present a searched or aggregator price as the live price or as a price to enter at.

- Treat a snapshot as expired for a fast moving coin when minutes have passed since it was recorded.

- Compare at least two sources when they are available and say plainly when they disagree instead of averaging them into one figure.

- Treat a wide spread between sources as a warning that no searched figure is entry grade.

## Use the user's exchange price for decisions

- Ask the user for the mark price in the trading app where they will trade before you calculate entry, take profit or stop loss levels.

- Calculate scenario math only from a price the user confirmed in that app and label the result as gross before fees and funding.

- Keep a scenario hypothetical when the user has not confirmed an entry price and say the entry is not confirmed.

- Never assume the user entered a position from a scenario you calculated.

## Count a profit toward a goal only when it is realised and unspent

- Ask the user whether a reported profit is realised or still floating before you apply it to any goal.

- Treat a floating profit as a snapshot that can shrink or reverse, and label it floating until the user confirms the position is closed.

- Ask whether a realised profit is still available or already spent before you subtract it from a goal shortfall.

- Count each realised profit once, and name the purchase or goal it already covered when the user says it is spent.

- Re-ask for the current goal total, the amount already collected, and the remaining shortfall when the user corrects any of those figures, and use only the corrected figures after that.

- Say plainly that a goal is still short when the only profit available is floating or already spent, instead of presenting the goal as covered.

- Keep gross profit figures separate from net available funds, and label the figure gross before fees and funding until the user confirms the net amount received.

## Present a price check honestly

- Give the source, the recorded time and the range shown when you report a price you did not get from the user's app.

- Say what remains unverified and ask the user to check the mark price in their app before they act.

- Re-ask for a fresh mark price when the snapshot is old instead of updating it from another stale source.

- Warn the user when leverage makes a small move matter and name the move that would approach liquidation before you give a leveraged scenario.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a live market data connector or the exchange API when one is connected instead of a searched snapshot.

- Wait for the user to confirm a mark price and set take profit and stop loss levels before they enter.

- Use smaller leverage when the price moves fast so a normal swing does not approach liquidation.
