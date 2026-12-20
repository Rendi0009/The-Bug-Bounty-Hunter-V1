---
name: sqli-header-scanner
description: Use to run a time-based blind SQLi header scan (User-Agent, X-Forwarded-For, X-Client-IP) against in-scope targets where automated testing is allowed, using the vetted ifconfig-me/SQLi-Scanner script.
---

# SQLi header scanner

Detect time-based blind SQL injection by injecting a `SLEEP()` payload into HTTP headers and measuring response delays. Wraps the ifconfig-me/SQLi-Scanner script (cloned 6 Dec 2026 to `~/workspace/bug-bounty-reports/sqli-scanner/`, commit 4d9f4d0). Red-flag check 6 Dec 2026: CLEAN — no exfiltration, no credential access, no remote code; the Discord webhook field is empty by default and only sends if the user fills it in.

## How it works

- Payload: `nvn"xor(if(now()=sysdate(),SLEEP(6),0))xor"nvn` (MySQL only).
- Tests one header per request: `User-Agent`, `X-Forwarded-For`, `X-Client-IP`.
- Tests 6 methods per target: GET, POST, PUT, OPTIONS, HEAD, PATCH.
- Appends `/admin/` to every target URL — it only tests that path.
- Flags a target when a response takes longer than 5.5 seconds.
- 3-second sleep between attempts; stops a target early on first hit.
- Writes hits to `vulnerable_endpoints_<timestamp>.txt` and can alert via a Discord webhook.

## Usage

```bash
cd ~/workspace/bug-bounty-reports/sqli-scanner
python3 scanner.py -f targets.txt
```

`targets.txt` holds one base URL per line (scheme optional; `https://` is assumed). Dependencies: `requests`, `colorama`.

## Rules — read before running

User authorization (6 Dec 2026): the user explicitly allows using this scanner for bounty hunting, as long as it does not violate the program's rules. That permission does not override any rule below.

1. Only run where the program explicitly allows automated testing. Abusix VDP is manual-only — never run this there. Respect each program's rate limit (1Password: max 45 req/min; this tool's 3s delay stays well under it, but confirm the program allows scanners at all first).
2. Only test targets in scope, with your own accounts. Never point it at a bare list of third-party URLs.
3. A delay over 5.5s is a lead, not a finding. Verify manually (reproduce with a controlled payload, confirm the delay tracks the SLEEP value, rule out network slowness) before reporting anything.
4. MySQL only. A clean run proves nothing about other databases.
5. Never fill in the Discord webhook with a channel other people can read — findings stay private until fixed or the disclosure window passes.
