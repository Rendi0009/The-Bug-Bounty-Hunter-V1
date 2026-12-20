# Vault-Backed Account Signup

## Verify the username before submitting

- Read the filled username field back and compare it character for character with the intended username before you submit any signup or login form.

- Treat extra characters appended to the username, or two values merged into one field, as a corrupted saved login rather than a site rejection.

- Stop before submitting when the username does not match exactly, because a submitted attempt can consume a limited signup try and create confusion about which account exists.

- Try one manual correction only when the field accepts typing and stays corrected after you leave the field.

- Stop correcting by hand when autofill overwrites the field again, and ask the user to re-save the vault login instead of retrying the same garbled value.

- Name the exact username to save on the re-save request, and say plainly that the currently saved username is corrupted.

- Verify the field again after the re-save before you submit, since a completed card does not prove the stored value is now correct.

## Sequence two accounts on the same site

- Assume the vault holds only one saved login per site until you have verified otherwise for that site.

- Finish the first account completely before you touch the saved login, including email verification, authenticator enrollment, and a dashboard check that shows which account is signed in.

- Create any API keys or other account artifacts the work needs while the first account is still the saved login, and store secrets only through the approved secret route without printing them in chat or reports.

- Record the non-secret label of each account and which one the vault currently holds, so a later session never guesses which login will autofill.

- Warn the user before replacing the saved login that saving the second account overwrites the first account login in the vault, while the first account itself stays intact and recoverable through its own verification methods.

- Put the second account exact username on the save request, never the first account username, and check the request once more before sending it.

- Log out of the first account and verify the filled username belongs to the second account before you start the second signup.

## Hand the login to the user correctly

- Tell the user that signing in on their own phone does not carry the session into the browser window you are showing them.

- Ask the user to sign in inside the shown browser window when the work needs that session, and name the exact account they should use there.

- Ask for one user action at a time, such as re-saving one login or completing one verification, and stop that signup chain until it is done.

- Never ask the user to paste a password into chat to work around a corrupted saved login.

## Report the account state plainly

- Report which accounts exist, which one is verified, which login the vault currently holds, and the single next action that unblocks the chain.

- Say when a signup was stopped before submitting because the username was corrupted, so the user knows no attempt was consumed.

- Keep passwords, codes, and API keys out of the report, and refer to accounts by their non-secret labels only.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use an API key or a connector for the service when one exists, instead of depending on a browser session and a saved login.

- Prefer one account with separate keys over two accounts when the task only needs separate credentials, and confirm the keys belong to genuinely separate identities when the task needs two identities.

- Postpone the second account until the first account work is finished when replacing the saved login would strand work still in progress.
