# Device Capability Check

## Check the device you already know first

- Read memory and the conversation for the device model before you search for options.

- Use the known model when it is already recorded instead of asking the user again.

- Treat a known model as the device the recommendation is for until the user says otherwise.

## Ask once when the device is unknown

- Ask the user once for the exact device model when the recommendation depends on a hardware capability and the model is not known.

- Wait for that answer before you present a cheapest option as buyable.

- Say plainly that the options are conditional on the device when you must list them before the answer arrives.

## Verify the capability against the official spec

- Check the official manufacturer spec or a trusted spec database for the exact model.

- Verify the specific capability the option needs, such as eSIM support or dual physical SIM slots.

- Do not infer support from the brand, the price tier, or a newer model in the same line.

- Say which source you checked and what it states for that exact model.

## Present only options that fit the device

- Present only options the verified capability supports, and name the cheapest fitting option first.

- Flag an incompatible option as unusable on that device instead of listing it as a choice.

- Offer the working alternative for that device, such as a physical SIM when the device has no eSIM support.

- Warn the user before any purchase when a recommended option cannot be used on their device.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GSMArena](https://www.gsmarena.com/) for phone specifications. Carry the exact model name into the search and verify the eSIM or SIM slot field there.

## Alternatives for better results

- Ask which device an option is for when the user owns more than one device, instead of assuming the main phone.

- Recheck capability when the user switches to a different device, instead of reusing the earlier verdict.

- Check the travel or usage need first when the fitting options differ by country coverage or data size.
