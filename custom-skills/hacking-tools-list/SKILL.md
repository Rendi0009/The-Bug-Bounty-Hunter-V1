---
name: hacking-tools-list
description: Use as a tool-discovery index during bounty hunting — yogsec's curated list of 900+ penetration testing and ethical hacking tools across ~50 categories, from recon to exploitation.
---

# Hacking Tools — curated list of 900+ tools (yogsec)

Repo: https://github.com/yogsec/Hacking-Tools (MIT, 2,646 stars, created Feb 2025). Local copy: `~/workspace/bug-bounty-reports/hacking-tools/` (1.5 MB — README.md only, no code, nothing executable; red-flag check not applicable). ~995 links across ~50 categories.

## When to use

When you need a tool for a job and don't have one yet — look up the category in the README instead of searching blindly. The list covers far more than web bounty (wireless, telecom/5G, satellite/RF, automotive, ICS/SCADA, game hacking, malware dev/analysis, forensics, cloud, containers, supply chain, AI/ML security), so treat it as an index, not a shopping list.

## Bounty-relevant categories

- **Information Gathering**: Nmap, theHarvester, Recon-ng, Amass, Sublist3r, Assetfinder, crt.sh, Shodan, Netlas, Maltego, SpiderFoot, Kismet, Dnsrecon, Fierce, WhoisFreaks.
- **Vulnerability Analysis**: (see README section at line 373).
- **Web Application Analysis**: Burp Suite, OWASP ZAP, SQLmap, Nuclei, FFUF, Gobuster, Dirb, Dirsearch, Nikto, XSStrike, Commix, WPScan, Cmsmap, Arachni, Wappalyzer, WhatWeb, Waybackurls, Unfurl, Httpx, Sublist3r, Amass.
- **Password Attacks, Exploitation Tools, Binary Exploitation, Reverse Engineering, Mobile Security, Cloud Security, Container & Kubernetes Security, Supply Chain Security, AI & ML Security, Red Team / Offensive, Blue Team / Defense, Threat Hunting, SIEM & Log Analysis, Forensics, Cryptography, Privacy & Anonymity, Compliance & Auditing, CTF & Wargames, Scripting & Automation, Reporting Tools, Browser Extensions, Penetration Testing Distributions, Cybersecurity Labs.**
- **Top 10 Tools of 2026** (README): Burp Suite, Nmap, Nessus, BloodHound, Ghidra (+ several sponsored/commercial entries — treat the "Top 10" as partly promotional).

## Rules

- A list entry is not an endorsement: verify each tool's reputation and read its code/README before installing or running it, especially tools in the Malware Development / Exploitation sections.
- Only use a tool against targets explicitly in scope for an authorized program, within that program's rules (rate limits, forbidden test types, manual-only clauses).
- The README contains sponsored "Supporters" entries and course/bootcamp promos — ignore the marketing, use the tool index.
