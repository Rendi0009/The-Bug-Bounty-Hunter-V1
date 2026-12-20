# RCE via Reverse Engineering an EXE (CSWSH + localhost service)

Source writeup: "My First RCE by Reverse Engineering an EXE File With the Help of AI",
Yashar Shahinzadeh, Voorivex Team, 3 Jun 2026. Saved at
`~/workspace/bug-bounty-reports/learning/rce-via-reverse-engineering-exe.pdf`.

## The bug class

A desktop app installs a **localhost service** (here a WebSocket server on
`ws://127.0.0.1:3100`) with **zero origin validation** and a powerful API.
Any website the victim visits can connect to it and issue commands — Cross-Site
WebSocket Hijacking (CSWSH) — and a fallthrough gadget turns it into
**zero-click RCE**.

Precedent: Tavis Ormandy, Electrum 2018 — localhost JSON-RPC server, no origin
check, any visited website could drain wallets. Same anti-pattern, different gadget.

## How the author found it

1. **Web app dead-end.** The app encrypted its whole query string client-side
   (JS encryption over SSL). Tampering with the encrypted string, SQLi probes,
   extra `&` — all failed. The app was robust at the web layer.
2. **JS files.** A `downSetup(type)` function called `/lm/downSetup.htm`
   with a `down=` param. The endpoint 404'd at first, but `.htm` endpoints
   were dynamic (the login endpoint also 404'd without the right referrer).
3. **Fuzz the download param.** `dl` values `help`, `backup`, `app`,
   `service`, `ie`, `win` — `service` returned 200 with a 1.1 MB file: a
   .NET EXE (an OfficeHARD / JiranSecurity client, `REDService`).
4. **AI-assisted .NET reverse engineering.** Break the work into small,
   guided prompts — never one big "go hack it":
   - Identify the binary (language, framework, deps, signing). CLR header +
     .NET metadata streams (`#~`, `#Strings`, `#US`, `#GUID`, `#Blob`),
     Costura-embedded DLLs, Newtonsoft.Json + WebSocketSharp refs.
   - Dump hardcoded strings via PowerShell reflection over the `#US` heap
     (`$module.ResolveString(0x70000000 -bor $offset)`), grouped by category:
     URLs, file paths, registry paths, crypto-looking strings, protocol
     keywords, error messages.
   - Two adjacent 16-byte strings that look like neither language nor
     identifiers = crypto material (key + IV).
   - Find the encryption class: which string is the key, which the IV, mode
     (ECB/CBC), padding, key derivation. If standard libs fail (custom key
     schedule), **invoke the binary's own decryption method via PowerShell
     reflection** instead of reimplementing it.
   - Decrypt the downloaded `.ini.enc` configs (revealed the update
     infrastructure: filename, path, version, hash).
   - Build a full URL inventory of unauthenticated resources (installers,
     configs, update binaries).
   - Map how the app talks to its server: HTTP endpoints + params, or the
     protocol it actually uses.
5. **The localhost WebSocket.** The EXE runs as a Windows service and starts
   `ws://127.0.0.1:3100`. The `WebSocketBehavior` class never checks the
   `Origin` header. Confirm from any web page:
   `new WebSocket('ws://127.0.0.1:3100')` then send `{"GET": "VERSION"}` —
   it answered `{"VERSION": "2.7.1.6"}`. CSWSH confirmed.
6. **Find the gadget.** `{RUN: 'AUTH', PARAM: '/SSO:$token'}` passes PARAM
   to a launched process — but via `CreateProcessAsUser` (advapi32.dll),
   **not** `cmd.exe /c`, so shell metacharacters (`&&`, `||`, `|`, `;`, `$()`)
   are literal. No injection there. To see how input is treated, build a fake
   EXE that logs its arguments to a file and swap it in via the registry.
7. **Re-test the FAIL methods.** `{RUN: 'APP', URL: 'https://...'}` always
   returned FAIL — the author nearly moved on. The AI then listed more methods
   from the binary strings. `{RUN: 'DRIVE', URL: 'https://redacted.com'}`
   opened the browser with that URL: when the named app isn't installed, the
   code falls through to `explorer.exe "{URL}"` — **the RCE vector**.
   `{RUN: 'DRIVE', URL: 'calc.exe'}` = code execution.

## Attack flow

1. Victim has the desktop app installed (service running on 127.0.0.1:3100).
2. Victim visits any attacker-controlled page.
3. JS connects to the localhost WebSocket (no origin check, no auth).
4. Sends `{"RUN": "DRIVE", "URL": "calc.exe"}`.
5. App checks if the app is installed — it isn't — falls through to
   `explorer.exe "calc.exe"`. Zero clicks, zero interaction.

## Checklist for hunting this class

- When the web layer is hardened, pivot to JS files and exposed binaries:
  download endpoints, update endpoints, installers, `.ini.enc`-style configs.
- Fuzz download/update parameters (`../`, `....//`, `%2e%2e/`, app names).
- String-dump any exposed binary; look for localhost ports, WS/HTTP URLs,
  registry paths, crypto material, `explorer.exe "{0}"`-style format strings.
- Enumerate **all** WebSocket/JSON-RPC methods from the strings — a method
  that returns FAIL is not necessarily safe; test every variant, including
  fallthrough paths when the named app/component is absent.
- Test CSWSH from a foreign origin: if the localhost service answers without
  an Origin check or token, it is hijackable.
- Remember `CreateProcessAsUser` / direct process launch ≠ shell: metachars
  are literal. Look for the fallthrough / `explorer.exe` / `ShellExecute`
  path instead.
- Severity: unauthenticated, zero-click RCE on any machine with the app
  installed = Critical. Report the full chain (exposed binary → strings →
  localhost service → no origin check → gadget), not just the WS endpoint.

## Fix (for the report's remediation section)

Validate the `Origin` header on the localhost service, or require a
per-instance token in the connection URL — or both. "Only listening on
127.0.0.1" is not authentication.

## Hard rules

- Only test binaries/services that are in scope for the program, or your own
  lab machine. The writeup's target is a real pentest engagement with a
  redacted product — never probe someone else's installed desktop app.
- A CSWSH probe from a web page is an active test: it needs the program's
  scope to cover the desktop client / localhost service, not just the website.
- Do not distribute the exploit page outside an authorized engagement.

## Pairs with

- `bug-bounty-usa-tips` (WebSocket hijacking tip, Part 3) and
  `waf-bypass-methodology` — localhost/origin-check gaps are the same "filter
  is not the fix" family.
- `client-side-crypto-audit` — hardcoded key/IV extraction from a client binary.
- `claude-code-pentesting` — AI-assisted analysis, small guided prompts,
  verify every AI claim against the binary yourself (the AI in the writeup
  initially withheld methods and had to be corrected).
