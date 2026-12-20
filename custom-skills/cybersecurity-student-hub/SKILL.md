---
name: cybersecurity-student-hub
description: Use as a learning reference during bounty hunting — beginner-friendly notes on recon, web security, and common tools from the Akira-8/cybersecurity-student-hub repo.
---

# Cybersecurity Student Hub (learning reference)

Public learning repository for cybersecurity students (MIT license, educational use only). Cloned 6 Dec 2026 to `~/workspace/bug-bounty-reports/cybersecurity-student-hub/`. Red-flag check 6 Dec 2026: CLEAN — markdown notes only, no executable code, no credentials, no exfiltration. The payload strings in the notes (command-injection bypasses, LFI paths, XXE entities) are educational examples, not runnable code.

## Notes available (`notes/`)

- **Foundations:** networking-basics, linux-for-security, security-analyst-basics
- **Recon:** enumeration-basics, nmap-basics, osint-basics
- **Web security:** web-application-testing-basics, burp-suite-basics, authentication-and-sessions, sql-injection-basics, xss-basics, file-inclusion-lfi-rfi, command-injection, ssrf, csrf, xxe, idor
- **Tools:** gobuster-basics, ffuf, netcat, wireshark, cyberchef, metasploit-basics, password-attacks-basics
- **Blue team:** log-analysis-basics, siem-basics, incident-response-basics
- **Advanced:** privilege-escalation-intro, active-directory-basics, red-teaming-vs-pentesting, ctf-tips

Also: `roadmap/index.md` (6 learning phases) and `resources/` (platforms/tools, YouTube/blogs).

## How to use

Read the matching note before probing a vulnerability class — e.g. `sql-injection-basics.md` before SQLi work, `nmap-basics.md` / `enumeration-basics.md` before recon. Use the notes as checklists and reminders, not as authority: they are beginner-level material, so verify techniques against the program's scope and current tooling.

## Rules

1. Notes are for learning. Lab payloads in the notes are never run against a real target outside the program's scope and rules.
2. If a note contradicts a program's rules (e.g. automated scanning), the program's rules win.
3. User authorization (6 Dec 2026): use this reference during bounty hunting when needed.
