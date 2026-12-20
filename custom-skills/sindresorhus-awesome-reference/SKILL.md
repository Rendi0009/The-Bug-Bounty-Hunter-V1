---
name: sindresorhus-awesome-reference
description: Awesome lists index (sindresorhus/awesome, reference) — master curated index of awesome-* lists; use to find a vetted sub-list for security/bounty, video/media, free tools, work, or web3, then vet that sub-list separately before use.
---

# Sindresorhus Awesome — reference adaptation

Source: github.com/sindresorhus/awesome (user link `sindresorhus/a` was truncated/404; this is the author's flagship repo). Commit bc98e51, 2026-09-02. License CC0 1.0. Vetted text-only 14 Dec 2026: curated Markdown link index only (readme 866 lines) plus manifesto/contributing docs and logo media; no application code in the repo root listing. Upstream files were not copied/run; this is an adapted summary. Header contains sponsor/app promotion — skip it, it is advertising, not curation.

## What it is
The master index of "awesome lists": hundreds of links to topic-specific curated lists, grouped as Platforms, Programming Languages, Front-End, Back-End, Computer Science, Big Data, Theory, Books, Editors, Gaming, Development Environment, Entertainment, Databases, Media, Learn, Security, CMS, Hardware, Business, Work, Networking, Decentralized Systems, Health/Social Science, Events, Testing, Miscellaneous, Related. Also the awesome manifesto: curation not collection, only include stuff personally recommendable, explain why each item is awesome, clear scope, contribution guidelines, CC0 recommended.

## Most useful entry points for Cartiman (verify live, vet sub-list before use)
- Bounty/security: Application Security (paragonie/awesome-appsec), Web Security (qazbnm456/awesome-web-security), Security (sbilly/awesome-security), EVM Security (kareniel/awesome-evm-security), Fuzzing (cpuu/awesome-fuzzing), Prompt Injection (FonduAI/awesome-prompt-injection), CTF (apsdehal/awesome-ctf), Cyber Security University (free learn-by-doing), Android Security, DevSecOps, CI/CD Attacks (offensive research — reference only), OpenID Connect.
- Video/channel: FFmpeg (transitive-bullshit/awesome-ffmpeg), Stock Resources, Fonts, Icons, GIF, Audio Visualization, Broadcasting, YouTubers (tech tutorials), Creative Coding, Data Visualization.
- Free tools/work: Free for Developers (ripienaar/free-for-dev), No-Login Web Apps, Self Hosted, Remote Jobs (already saved as awesome-remote-job-reference), Niche Job Boards, Productivity, Indie, Discounts for Student Developers.
- Web3/airdrop context: Ethereum, Bitcoin, Cosmos SDK, Substrate, IPFS, Tor — background reading only; presence in list ≠ legitimate airdrop/bounty program.
- Learning: Learn to Program, Roadmaps, Certificates (free CS certs), Tech Videos, CLI Workshoppers.
- AI: ChatGPT, Whisper, Claude Code, Gemini CLI, Copilot Agents lists — check each tool's pricing; many are paid/API-key.

## How to use
1. Start here only to *find* the topic sub-list; the value is two hops away.
2. Vet the sub-list and every tool from it separately (red flags: exfiltration, credential/cookie export, remote code, autonomous offensive behavior, paid/API-key) before saving or running anything, per standing skill rule.
3. Prefer sub-lists that follow the manifesto (why-comments, scope, maintained); stale lists are common.

## Guardrails (ours, override upstream)
- Index ≠ endorsement of every linked item. Inclusion is community curation, not a safety audit.
- Offensive sub-lists (Hacking, Malware Analysis/Persistence, Password Cracking, Vehicle Security, Lockpicking, CI/CD Attacks): reference/methodology only, manual-only on bounty targets within program rules, no autonomous scanners/agents, no rate-limit bypass, stop at first proof, severity only from backend execution evidence.
- Free-only: skip paid tools/courses/memberships found via lists unless user explicitly approves; check pricing on the tool's own site, list blurbs omit cost.
- Never export/paste session cookies, API keys, or credentials into tools found here; never probe cloud metadata/IMDS.
- Links go stale and repos get renamed/hijacked: re-verify owner, recent activity, and license live at use time.
