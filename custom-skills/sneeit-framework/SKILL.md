---
name: sneeit-framework
description: Use for CVE-2026-106125 (Sneeit Framework <= 8.7 unauthenticated RCE) — probe-only testing of confirmed in-scope WordPress targets with the vetted PoC script. Never mass-run against the unscoped asset list.
---

# Sneeit Framework — CVE-2026-106125

Unauthenticated remote code execution in the Sneeit Framework WordPress plugin (versions <= 8.7). The `sneeit_compact_menu_mega_content` AJAX action is registered on `wp_ajax_nopriv_` and passes the attacker-supplied `callback` parameter straight into `call_user_func()` after only a `function_exists()` check, with the single argument controlled via JSON-decoded `args`. No nonce, no capability check, no allow-list.

- **CVE:** CVE-2026-106125, published 27 Nov 2026, assigned by Wordfence. **CVSS 9.8 Critical**, CWE-94. EPSS ~2.1%. Not in CISA KEV as of 5 Dec 2026. Researcher: BEKKARI AMR.
- **Fixed version:** none confirmed as of 5 Dec 2026 (sources conflict — one roundup says "patched"; verify against the vendor advisory before claiming a fix exists).
- **PoC:** `~/workspace/bug-bounty-reports/sneeit-framework/Sneeit-Framework.py` (307 lines, by one0one, dated 26 Nov 2026). Red-flag check 6 Dec 2026: CLEAN — posts only to the target's own `/wp-admin/admin-ajax.php`, writes results to a local `valid_106125.txt`, no third-party exfiltration, no hardcoded C2.
- **Asset list:** `~/workspace/bug-bounty-reports/sneeit-framework/asset-data.csv` — 4,280 hosts, 2,325 unique domains (columns: host, ip, domain), global TLD mix. This is an UNSCOPED scraped list, not a program's scope.

## How the PoC works (3 stages, each optional)

1. **probe** — calls `var_dump()` and requires marker `HG106125` in the response. Harmless confirmation the callback sink is live.
2. **rce** — calls `system('id')` when the host leaves `system()` enabled. Confirms code execution.
3. **admin** — calls `wp_insert_user()` to create an administrator (`hgadm<random>` / generated password / `@example.com`), then verifies login via `/wp-login.php`.

```bash
python3 Sneeit-Framework.py -u https://target.example --probe-only
python3 Sneeit-Framework.py -u https://target.example --rce-only
python3 Sneeit-Framework.py -l targets.txt
```

Options: `--timeout`, `--sleep` (default 0.6s), `--max-failures` (default 3), `--admin-only`, `-o` output file.

## Rules — hard boundaries

1. **Never mass-run this against the asset list.** The 4,280 hosts are random global WordPress sites with no confirmed program scope. Running unauthenticated RCE against them is unauthorized access, not bounty hunting. Each target needs confirmed scope first: (a) it runs Sneeit <= 8.7, (b) it belongs to a program the user is authorized to test.
2. **Probe-only first.** `--probe-only` is the default posture. The `rce` and `admin` stages only run with explicit per-target authorization from the user — creating an admin account or running `system()` on someone else's site is a high-impact action.
3. **Never install persistence.** The script's suggested next step (appending a one-shot initializer to `404.php` via Theme Editor) is post-exploitation persistence — out of scope for bounty work unless the program explicitly authorizes it. Do not do it.
4. **Never exfiltrate data.** Confirm execution with `id` output only; do not read files, dump databases, or touch user data.
5. Report a confirmed finding with the standard report structure (title, summary, CVSS, step-by-step repro, PoC, realistic impact, remediation, CWE-94). A probe hit alone is a lead — verify the plugin version and that the target is in scope before reporting.
6. User authorization (6 Dec 2026): the user allows using this tool for bounty hunting only as long as it does not violate the program's rules. That permission does not cover running it against unscoped targets.
