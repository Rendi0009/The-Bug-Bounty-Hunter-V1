# Vercel skills CLI — open agent skills tool (reference adaptation)

Source: https://github.com/vercel-labs/skills (vetted text-only 14 Dec 2026, README + docs/troubleshooting; not installed, no code run).
Repo at vet time: commit d6a9216, MIT, ~43.5k stars, 796 commits, created Jan 2026, actively released (59 releases).

## What it is
`npx skills` — CLI for the open agent skills ecosystem (discover at skills.sh). Agent skills are reusable SKILL.md instruction packs for coding agents; supports OpenCode, Claude Code, Codex, Cursor + 75 more agents. Requires Node.js 22.20+.
Commands: `add <source> [--skill X] [-a agent] [-g]`, `find [query]`, `use <source>@<skill>` (run/print prompt without installing), `list`, `check`, `update`, `remove`, `init [name]`, `install` (restore from `skills-lock.json`), `sync` (link skills bundled in npm packages / declared in package.json).
Project installs land in `.agents/skills/<name>` and are recorded in `skills-lock.json` (v2) with a `computedHash` (SHA-256 over installed files, CRLF-normalized text) + source `commit` pin for git sources; `--frozen-lockfile` restores exactly that commit/hash. Good reproducibility design — borrow the lock+hash idea for our own skill vetting records.

## Security posture seen in docs (positive signs)
- Git submodules of a cloned skill repo initialize only if same-host; cross-host skipped with warning (untrusted `.gitmodules` could make git connect anywhere with your SSH keys/credential helpers). Opt-in `git.submodules: all` is global-config only, ignored in project config.
- Telemetry is anonymous, opt-out via `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` (also disables security-audit requests). Repo/skill identifiers sent only for GitHub-confirmed-public repos; other remote source types may include source/skill identifiers — another reason to disable telemetry by default.
- `GITHUB_TOKEN`/`GH_TOKEN` optional for authenticated API/private repos — if ever used, least-privilege fine-grained token only, never a broad classic PAT, never paste in chat.
- Well-known index responses capped at 1 MiB by default (raise via config) — sane DoS guard.

## Guardrails for our use (the important part)
- A skill is instructions + possibly scripts that an agent will follow/run: installing one is supply-chain trust, same class as installing a package. Every skill from skills.sh or any repo gets vetted text-only first (red flags: exfiltration, credential/cookie export, curl|bash, IMDS/cloud-metadata, autonomous scanning, paid API keys) before it enters ~/workspace/custom-skills/ — the CLI's popularity/audit badge does not replace our vet.
- `npx skills ...` itself downloads and executes npm code. If we ever run it: explicit user instruction, pin a version, set `DISABLE_TELEMETRY=1`, prefer `find`/`use` (print prompt, inspect) over blind `add`, and never `-g` global installs into agent dirs we don't control.
- `skills sync` linking skills from npm dependencies means a dependency update can change agent instructions — treat like a code change, review diffs; `--frozen-lockfile` in CI.
- Offensive/autonomous skills found through it stay reference-only; manual-only on bounty targets per program rules; severity from backend evidence only.
- Free-only: CLI and skills.sh discovery are free; individual skills may require paid APIs — check before adopting, paid ones reference-only.
- Our primary system remains ~/workspace/custom-skills/ + skill_search; this CLI is a discovery/reference source (skills.sh catalog, lock-hash scheme, find-skills pattern), not a replacement installer unless user explicitly asks.
