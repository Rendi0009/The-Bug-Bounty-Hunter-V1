# Human Verification and Login Handoff

## Relay an expiring phone prompt at once

- Put the number or choice a sign in page shows for the user to tap on their phone in the first line of your next message, before any status report or other work, because that prompt expires in seconds.

- Ask the browser task to surface that number immediately when it appears, instead of finishing other steps first.

- Say at once that the number is not visible on your side and where it appears when you cannot see it, instead of asking the user a question back while the prompt expires.

## Stop after two failed attempts

- Try the human verification checkbox at most twice in the assistant browser.

- Stop as soon as the second attempt fails and do not try a third time.

- Do not open a second browser to retry the same check, because a new browser does not make the assistant human.

- Treat a failed checkbox, a spinning widget, or a repeated challenge as the same blocker.

## Hand the check to the user once

- Report the site, the form, and the single action the user must take in one short message.

- Name the exact account to use by its non secret label and what the login unlocks, and never switch to a different email or account for the attempt without asking first, because which identity to use is the user's decision.

- Say plainly when signing in on the user's own phone or through a plain link will not create the session in the shown browser, so the user signs in inside that browser instead of finishing on the wrong surface.

- Ask the user to click the checkbox themselves through a live browser takeover.

- Wait for the user to finish the click before you continue the signup or claim.

- Do not ask the user to share a password or a code to pass the check for you.

## Only claim a handoff the user can see

- Say a browser, card, or QR code is shown only when the tool result or a shown item in that same turn proves it reached the chat, and never answer a request to show it with a bare claim that it is displayed.

- Believe the user at once when they say the browser, card, or QR code is not there, admit it did not reach them, and stop repeating the same claim.

- Reissue that same handoff once through the proper browser or secure card route when it never reached the user, and when it still does not reach them, switch route or park that login and say what remains untested instead of asking for the same login again.

- Report what each login attempt actually unlocked or failed to unlock before asking for another one, and park the login after two handoffs that never reached the user unless the user reopens it.

- Treat a QR code shown on the same phone the user must scan with as hard to use, and offer manual key entry copied by the user inside the takeover browser or parking that side as blocked.

- Explain once that an authenticator secret, recovery code, or API key is never typed into chat, in the same message as the manual entry or park offer, instead of looping on the refusal.

## Resume from the page the user reached

- Read the page the user reached after the click before you take any further step.

- Continue the signup, login, or claim from that page without restarting the form.

- Say what the check unlocked and what still needs the user, such as a code or a password they type themselves.

- Stop and report plainly when the page still shows the verification challenge after the user click.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a connector or an API for the same service when one exists, instead of a browser form guarded by human verification.

- Skip a signup whose only route is a verification the user cannot or will not click, and say so plainly instead of retrying it.

- Return to a blocked signup later only when the user asks, instead of retrying it on a schedule.
