---
name: awesome-muse-reference
description: Curated index of Muse resources (cszach/awesome-muse) — use-case ideas, prompting tips, connector/tool categories, and official links. Use when looking for Muse use-case inspiration or evaluating a community Muse tool/connector before connecting it.
---

# Awesome Muse — Reference Index

Source: github.com/cszach/awesome-muse (commit de79345, 19 Nov 2026), an
unofficial community-curated list, not affiliated with Meta. Adapted summary;
verify anything time-sensitive against official Meta pages before relying on it.

## Prompting tips worth keeping

- Give context: who the task is for, what it is for, what a good result looks like.
- Name the format: table, list, PDF, short text.
- Set boundaries explicitly, e.g. "only search email, not messages".
- Start small: low-risk, read-only tasks first; grant more access as trust builds.

## Where the value is

- **Use cases:** catalogs of real builds/use cases (Musecases, Ship with Muse,
  50 Real Ways) — good inspiration for new daily automations, Spaces, and
  scheduled tasks. Cherry-pick ideas, adapt to free-only rules.
- **Automation primitives:** connectors + scheduled tasks structured around
  outcomes, not steps (dev.to guide in list).
- **Official starting points:** ai.meta.com/muse, Meta help guide on side
  chats/reminders/artifacts/voice, dev.meta.ai/products/connectors for
  building connectors.

## Community tools/connectors — vet before connecting

The list includes third-party connectors and tools (Discord bot base, LinkedIn
connector, local gateway over Tailscale, Mac connector, gadget SDK firmware,
MCP shims driving a logged-in Chrome, etc.). Guardrails:

- Never install/connect one without reading its code and the permissions it
  asks for; a connector that touches a logged-in browser, local machine, or
  messaging account is credential-adjacent.
- Prefer official connectors and the custom-connector-setup skill flow.
- Gadget/hardware builds (ESP32, PSP, glasses, watches) are irrelevant unless
  the user explicitly wants a hardware project; firmware flashing needs
  explicit approval.
- Some listed features are paid or region-limited (e.g. Muse email address,
  US business calls) — free-only rule applies; check before promising.

## Skip

News/reviews/podcasts and dated launch coverage: read for context only,
nothing to install. Duplicate of docs already in ~/docs — official docs win
on conflict.
