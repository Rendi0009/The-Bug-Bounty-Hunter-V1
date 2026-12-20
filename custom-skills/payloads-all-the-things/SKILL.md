---
name: payloads-all-the-things
description: Use as the payload lookup for any web vulnerability class during bounty hunting — tested payloads, bypasses, and Burp Intruder files for ~70 vuln categories, from the swisskyrepo reference.
---

# PayloadsAllTheThings (swisskyrepo)

https://github.com/swisskyrepo/PayloadsAllTheThings — a list of useful payloads and bypasses for Web Application Security and Pentest/CTF. MIT, created Oct 2016, 83,236 stars, 17,651 forks, 2,207 commits, actively maintained. Web version: https://swisskyrepo.github.io/PayloadsAllTheThings. Local clone: `~/workspace/bug-bounty-reports/payloadsallthethings/` (22 MB, 481 files, cloned 6 Dec 2026).

## How it is organized

Every vuln category is a folder containing a `README.md` (vulnerability description, how to exploit it, payloads), an `Intruder` folder (files to feed Burp Intruder), plus `Images` and `Files` where needed. A `_template_vuln` folder documents the layout for new chapters.

## Categories (~70)

Account Takeover, API Key Leaks, Brute Force Rate Limit, Business Logic Errors, CORS Misconfiguration, CRLF Injection, CSS Injection, CSV Injection, CVE Exploits, Clickjacking, Client Side Path Traversal, Command Injection, Cross-Site Request Forgery, DNS Rebinding, DOM Clobbering, Denial of Service, Dependency Confusion, Directory Traversal, Encoding Transformations, External Variable Modification, File Inclusion, Google Web Toolkit, GraphQL Injection, HTTP Parameter Pollution, Headless Browser, Hidden Parameters, Insecure Deserialization, Insecure Direct Object References, Insecure Management Interface, Insecure Randomness, Insecure Source Code Management, JSON Web Token, Java RMI, LDAP Injection, LaTeX Injection, Mass Assignment, Methodology and Resources, NoSQL Injection, OAuth Misconfiguration, ORM Leak, Open Redirect, Prompt Injection, Prototype Pollution, Race Condition, Regular Expression, Request Smuggling, Reverse Proxy Misconfigurations, SAML Injection, SQL Injection, Server Side Include Injection, Server Side Request Forgery, Server Side Template Injection, Tabnabbing, Type Juggling, Upload Insecure Files, Virtual Hosts, Web Cache Deception, Web Sockets, XPATH Injection, XS-Leak, XSLT Injection, XSS Injection, XXE Injection, Zip Slip.

Notable depth: SQL Injection has per-engine files (MySQL, PostgreSQL, MSSQL, Oracle, SQLite, BigQuery, Cassandra, DB2) plus an SQLmap guide; XSS Injection has filter bypass, polyglot, WAF bypass, CSP bypass, and Angular-specific pages.

### SQLi parameter discovery (Top 25 parameters to investigate)

A parameter name alone does not mean SQL injection exists — always validate the application's actual behaviour and authorization scope. But these are the parameter names where user input most commonly reaches a backend query, so they are the first places to look:

`id` · `page` · `region` · `nav` · `main` · `dir` · `search` · `category` · `url` · `class` · `file` · `news` · `item` · `menu` · `lang` · `name` · `ref` · `title` · `view` · `topic` · `form` · `data` · `type` · `join` · `date`

Workflow: discover parameters → identify where user input reaches the application → review how the backend processes the input → test safely in an authorized environment → confirm the behaviour before reporting. Combine with the per-engine payload files above and the `sqli-header-scanner` skill (header-based time-based blind SQLi) where the target fits.

## Sister projects (same family)

- **InternalAllTheThings** — Active Directory and internal pentest cheatsheets.
- **HardwareAllTheThings** — Hardware/IoT pentesting wiki.

## How to use this in a hunt

When you have a hypothesis for a vuln class (e.g. "this parameter looks injectable"), open that category's README first and pull the payloads that match the target's stack — don't spray the whole list. Use the Intruder files only within the program's scope and rate limits, and stop after impact is proven. A payload from here is a starting point, not a finding: it still needs a real, reproducible impact on the target.

## Red-flag check (6 Dec 2026)

CLEAN as a reference repo: no exfiltration, no webhooks, no C2, no hardcoded credentials — the grep for webhook/discord/ngrok/pastebin-style callbacks across all scripts returned nothing. **Known contents to handle with care**: `Upload Insecure Files/Extension PHP/` contains working PHP webshell test files (`shell.php`, `tiny.php`, `phpinfo.php`, disguised `shell.jpg.php` etc.) and `File Inclusion/Files/` has LFI-to-RCE helpers (`LFI2RCE.py`, `phpinfolfi.py`, `uploadlfi.py`) — these are the intended test payloads, but they are live shells: upload them ONLY to targets you are authorized to test, never to a third-party site, and never leave one behind.
