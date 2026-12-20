---
name: geminihunter
description: Use when hunting exposed Google Gemini API keys — discover candidates in JS, source maps, Wayback snapshots, and APKs, validate them, and report restrictions and bypasses.
---

# geminiHunter (devploit)

https://github.com/devploit/geminiHunter — secret scanner for exposed Google Gemini API keys in JavaScript, source maps, Wayback snapshots, and Android APKs. Validates keys, reports restrictions and bypasses. MIT, created Apr 2026, 144 stars, 27 forks, 30 commits. Local clone: `~/workspace/bug-bounty-reports/geminihunter/` (884 KB, cloned 6 Dec 2026).

## What it does

Discovers candidate keys in web assets and Android apps, deduplicates findings, validates access to the Gemini API, and reports source locations and observed restrictions. For forbidden keys, an optional bounded bypass engine tests request variations and records the outcome.

- **Web discovery**: HTML scripts, linked JavaScript, JSON manifests, framework assets, source maps, webpack chunks, Wayback snapshots.
- **Android discovery**: jadx decompilation when available, ZIP and binary-string scanning as fallback.
- **Extraction**: plain keys, concatenated strings, arrays, template literals, reversed strings, hex escapes, Base64.
- **Reporting**: readable terminal output, JSON, and shell-quoted curl evidence.

## Usage

Requires Python 3.11+. Install with pipx (`pipx install git+https://github.com/devploit/geminiHunter.git`) or into a venv. For full APK decompilation, install jadx on PATH (without it, ZIP and binary-string extraction still work).

```bash
geminihunter example.com                    # discover keys in a web target
geminihunter --key-file keys.txt            # check collected keys (never pass keys via -k: shell history)
geminihunter --apk app.apk                  # scan an Android app (XAPK and split APKs supported)
geminihunter example.com -o results.json    # structured report (empty report if no keys found)
geminihunter example.com --depth 3 --no-wayback
geminihunter example.com --no-sourcemaps --no-bypass
geminihunter -f targets.txt --concurrency 5 --rate-limit 2 --delay 0.5
geminihunter example.com --timeout 20 --proxy http://127.0.0.1:8080
```

Defaults: depth 2, Wayback on, source maps on, bypass on, rate-limit 10/s, delay 0, timeout 15s, concurrency 20, rotating user agent. Config via `.geminihunterrc` or `.geminihunter.toml` in the working or home directory (first file found wins; CLI options override).

## Understanding results

| Status | Meaning |
|---|---|
| `valid` | Initial model-list request returned 200 |
| `bypassed` | A forbidden key subsequently returned 200 with a recorded request variation |
| `rate_limited` | A 429 was observed; a working generation call is not confirmed |
| `forbidden` | Access remains forbidden, including cases where the error reason changed |
| `invalid` | Validation returned 400 or 401 |
| `unknown` | Transport failure or unexpected endpoint response prevented validation |

Exit codes: 0 = at least one valid/bypassed/rate-limited key; 1 = no such findings or operational error; 2 = invalid arguments/config; 130 = interrupted. A valid JSON report is emitted even when no keys are found. **Exit code 0 alone does not establish unrestricted access** — use the status fields.

## The bypass engine (docs/bypass.md)

When a key returns 403, the active bypass engine builds candidate domains and browser contexts from the target, source URLs, and Google web origins, then runs deduplicated probes until the first useful result or until the 4-second bypass budget is exhausted. Techniques (dynamic names, by prefix): browser-like `Origin`/`Referer` against `GET /models`, key via `x-goog-api-key`, `POST generateContent` with the key in the query string, common hard-coded referers, target-derived referers/origins (including `app.`/`api.`/`www.`/`m.` variants), Google web origins (AI Studio, Cloud Console, ai.google.dev, MakerSuite, Google Search), host overrides (`Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`, `Forwarded`), SDK-like headers, and different API versions/endpoints (`generateContent`, `countTokens`, `streamGenerateContent`, `embedContent`). A 429 candidate is rechecked twice: it becomes `bypassed` only after a 200.

## What a valid key does NOT prove

- A successful generation request does not establish paid billing — Gemini also offers a free tier. `billing_enabled` stays `null` unless a billing-disabled response is explicitly identified.
- A successful request with an arbitrary referrer cannot rule out IP or API restrictions. The tool records `no_referrer_restriction_observed` instead of declaring the key unrestricted.
- Model lists reflect the returned API page; pagination is not followed. A tuned-model listing does not establish access to training data.
- Some probes use fixed model names and API versions that may become unavailable — a failed probe is not proof that all model access is blocked.

## Safety rules (from the README and SECURITY.md)

- **Use only within an authorized testing scope.** This is an active scanner: API validation, bypass probes, and intelligence gathering contact Google, and some probes can generate content and consume quota.
- **Reports and evidence can contain complete credentials.** Treat output as sensitive; `-v` diagnostic logs too.
- **Discovery can fetch linked assets on external hosts.** Wayback queries expand targets to an inferred parent domain (heuristic, not a full public-suffix lookup) — review that scope before enabling them.
- Never supply keys with `-k KEY` — values appear in shell history and process listings. Use `--key-file` or `-k -` (stdin).
- APK limits: archives validated before decompilation; unsafe paths and symlinks rejected; 10,000 entries / 512 MiB uncompressed per archive (256 MiB per APK inside an XAPK); source files above 10 MiB skipped; jadx runs with a 180-second timeout.

## Red-flag check (6 Dec 2026)

CLEAN: 44 Python files, no webhooks, no Discord/Telegram callbacks, no exfiltration hosts. The only outbound hosts are Google's own APIs (`generativelanguage.googleapis.com`, `googleapis.com`) — exactly what a Gemini key validator should contact. The bypass engine only varies request headers/endpoints against Google's API; it does not phone home anywhere else.

## How this fits our work

Pairs with `low-hanging-bugs` (Sensitive Information Disclosure) and the JS-analysis tools there (LinkFinder/SecretFinder): when a target's JS or APK exposes an API key, geminiHunter is the specialized validator for Gemini keys specifically — it distinguishes a dead key from a live one and from one whose referrer restriction can be bypassed, which is what turns "key found" into a reportable finding.
