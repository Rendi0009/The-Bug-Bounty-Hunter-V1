# win4r/MuseAI-Skills — unofficial Muse runtime snapshot (reference adaptation)

Source: https://github.com/win4r/MuseAI-Skills (vetted text-only 14 Dec 2026 via README; nothing downloaded, cloned, installed, or run).
Repo at vet time: commit 089cae2, 932 stars, 279 forks, 12 commits, created 25 Sep 2026. Self-described **unofficial archive** of a muse.ai (Muse / Hatch) personal-agent environment snapshot — not an official release, not endorsed, provenance not independently verified by the archivist.

## What it contains
- 68 independent SKILL.md files (+4 symlink aliases) under `opt/hatch/skills/`: agent workflow/memory (wide-research, goals, skill-creator, self-awareness, forget, muse_db), artifact document/markdown/pdf/presentation/spreadsheet/testing, travel/booking/places, office connectors (Gmail, Google Calendar/Docs/Drive/Sheets, Outlook, Notion, Calendly), social (Facebook, Instagram, Messenger, Threads), shopping/finance (Printify, Plaid), health (HealthKit, Health Connect, Withings, Peloton), media (image search, podcast, TTS, voice, magic-moment), devices (Hue, Tessie/Tesla, Tailscale), Muse product ops (early access, feedback, subscription status).
- 40 connector `manifest.yaml` (method-level permissions, OAuth scopes, command mapping) + 12 eval scenario YAMLs — existence of evals does not mean they passed.
- 26 product/device docs under `home/hatch/docs/`, agent config templates, a historical security-audit note.
- Runtime material: `opt/hatch/bin/` 77 program paths (Linux x86-64 ELF binaries via Git LFS, ~2.02 GB total), systemd-nspawn runtime-cell lifecycle shell scripts, bundled npm 10.9.4, bun/codex binaries. SHA256SUMS covers published regular files (integrity check only, not a source signature).
- Explicitly incomplete: no core source, no full host config/rootfs/DB migrations, several referenced helpers missing (artifact validators, Spaces SDK/build, magic-moment `mm`, spawn-eval instructions). Snapshot cannot boot standalone.

## Why it's useful to us
- Design-pattern reading for agent workflows: trigger conditions, task routing, authorization/failure handling, output contracts, delivery acceptance separate from generation success (artifacts/testing), coordinator/worker coverage reporting (wide-research), forget across copies/derived state, skill authoring with lean main file + on-demand references.
- Connector contract pattern: read SKILL.md (workflow) + manifest.yaml (method permissions/scopes) + eval scenarios together; "available" in config ≠ account connected; visibility gating ≠ execution authorization.
- Most of these skills duplicate the system skills already live in our own environment (`/opt/muse/skills/`, `~/docs/`) — those live copies are authoritative; this snapshot is at best a dated cross-check, never a source of current product facts.

## Guardrails for our use (the important part)
- **No license**: no MIT/Apache covering the snapshot; original copyright/trademark/component licenses stand. Public visibility ≠ open-source grant. Adapt ideas in our own words only; do not copy upstream skill/doc text wholesale, do not redistribute.
- **Never run anything from it**: ELF binaries, runtime-cell scripts (absolute paths, mounts, permissions, systemd service operations written for the original host), and bundled tools are untrusted third-party executables. No clone with LFS pull, no install, no execution — text reading of docs only, and only if a specific design question needs it.
- Snapshot docs describe one account/environment at one time; do not cite them as current Muse product facts, capabilities, pricing, or policy. For Muse questions use `~/docs/` first.
- README promotes the archivist's referral/invite code with a token claim — skip; never use third-party invite codes or chase token claims (free-only, no referral farming).
- If a pattern from here is adopted into our custom skills, rewrite it for our tools/paths/authorization rules and vet it like any other skill; connector skills copied as Markdown grant no actual capability without the real CLI/MCP + OAuth.
- Historical security-audit file in the snapshot covers its original environment only; it is not a safety endorsement of this repo or of our environment.
