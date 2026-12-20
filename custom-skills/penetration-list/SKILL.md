---
name: penetration-list
description: Use as a payload and theory reference during bounty hunting — 17 vulnerability categories with payloads, dorks, fuzzing material, and scripts from the AlbusSec Penetration-List repo.
---

# Penetration-List (AlbusSec) — payload & theory reference

Comprehensive pentest resource repo (MIT license). Cloned 6 Dec 2026 to `~/workspace/bug-bounty-reports/penetration-list/` (305 MB, 199 files: 68 txt, 49 pdf, 19 html, 13 py, 6 php, 3 js). Red-flag check 6 Dec 2026: CLEAN — no exfiltration, no webhooks, no hardcoded C2, no stolen credentials. The `os.system()` hits are screen-clear calls; `password = "Support"` is exploit data inside a CVE PoC. The dangerous-looking files are the intended testing payloads (see warning below), not malware aimed at the user.

## Contents (17 categories)

- `01_Information_Disclosure`, `02_File_Upload`, `03_Open_Redirection`, `04_File_Inclusion`, `05_XSS`, `06_SQL_Injection`, `07_Command_Injection`, `08_CSRF`, `09_SSRF`, `10_HTML_Injection`, `11_CORS`, `12_API_Vulnerabilities` (incl. API fuzzing wordlists), `13_GraphQL`, `14_Log4Shell`, `15_Beetle_Shell`, `16_Web_Caching`, `17_XSSI`
- `Study-Resources/` — study material
- `Vulnerabilities_Scripts/` — runnable PoCs/scanners: CPDOS_HHO/HMO (cache-poisoning DoS), CVE PoCs (2017-7529, 2018-13379, 2018-6389, 2021-41773, 2022-31474, 2023-27350, 2023-28121, 2023-28432, 2023-35078), ClickJackingScan, Log4shell scanner, WP-Blind-SQL

## How to use

Pick the folder matching the vulnerability class being tested and pull payloads/theory from it — e.g. `06_SQL_Injection` alongside the `sqli-header-scanner` skill, `04_File_Inclusion` with the student-hub notes, `12_API_Vulnerabilities` with `api-authorization-and-bola`. The PDFs are theory; the txt files are payload lists and dorks.

## Warning — live payloads inside

`02_File_Upload/.../Malicious-Magic-Header-bytes-files/` contains **working PHP reverse shells disguised as DOC/JPEG/MP3/PDF/PNG files**. They connect back to an attacker-controlled host configured by whoever runs them. Treat them as live shells: check the callback IP/port inside the file before any use, and never upload one anywhere outside an authorized test — an uploaded shell on an out-of-scope site is unauthorized access, and a shell pointed at the wrong host hands the target to someone else.

## Rules

1. Payloads and scripts run only against in-scope targets, with your own accounts, under the program's rules. Never mass-scan or mass-exploit.
2. Old CVE PoCs may be patched on the target — verify the version/scope first; a clean run proves nothing by itself.
3. Reverse shells and DoS scripts (CPDOS) need explicit per-target authorization from the user before any use — they are high-impact by design.
4. User authorization (6 Dec 2026): use this reference during bounty hunting when needed, within program rules.
