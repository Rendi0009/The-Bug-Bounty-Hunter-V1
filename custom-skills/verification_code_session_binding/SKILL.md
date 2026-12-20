# Verification Code Session Binding

## Keep the requesting session open

- Leave the browser tab on the verification page after a site asks for a code.

- Do not close the tab, log out, or start a second login while a code is still expected.

- Name the attempt that requested the code when you ask the user for it, so the code can be matched to that attempt.

## Deliver the code to that session only

- Enter a code the user sends only into the verification page that requested it.

- Do not start a new browser check or a new login to deliver a code, because a new login can replace the code session.

- If the original tab or task can no longer receive the code, stop and say so instead of entering the code elsewhere.

## Restart only with a fresh code

- Treat a code as tied to one verification session, not as reusable across logins.

- Discard a code once a new login has started, even when the user sent it minutes earlier.

- Ask for a fresh code from the new attempt, and name that new attempt in the request.

## Report a rejection plainly

- Read the exact rejection the site shows after a code is entered.

- Report the rejection, the attempt it belonged to, and whether a fresh code from the current attempt is needed.

- Do not guess another code, reuse a rejected code, or fetch a code from email unless the user explicitly asks for that route.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a connector or API for the same service when one exists, instead of a browser session that needs a verification code.

- Check the session before it expires, so a verification code is rarely needed at all.

- Schedule the next check before the session ends when the site shows a countdown.
