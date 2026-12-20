# Real-Time Browser Game Routing

## Spot a real-time game early

- Read the task for signs of live control such as WASD movement or arrow keys or holding a key or dodging enemies in real time.

- Treat a 3D world or a timed combat game as real time when progress needs continuous input instead of clicks on menus.

- Check `muse.skill_search` for a game specific skill before you start a long browser attempt.

- Classify the task as turn based or menu based when the game waits for your next click before time moves.

## Probe the controls quickly

- Open the game in `browser.browse` and read the controls list before you move the character.

- Try one held key and one mouse move and watch whether the character keeps moving while the key is held.

- Stop the probe after about two minutes when held keys do not move the character or taps move only a few pixels.

- Record the exact failure such as keys not held or clicks not landing or movement too slow for combat.

## Route the game to the user

- Stop the browser attempt as soon as the probe shows the browser cannot hold keys or cannot react in time.

- Report the game name and the goal and the exact control failure in one short message.

- Ask the user to play the game themselves on a real keyboard and give the steps that remain such as where to go and what to submit.

- Do not spend a second long attempt on the same game after the probe fails.

- Keep the wallet address and the submission steps ready so the user can finish the last step without new research.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to play on a PC with a real keyboard when the game needs held keys or fast mouse moves.

- Offer to handle the non game steps such as reading the rules and preparing the wallet and checking the result after the user plays.

- Skip a game that needs real time control when the user cannot play it and say so plainly instead of retrying in the browser.
