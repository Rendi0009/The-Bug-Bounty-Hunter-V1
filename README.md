# The Bug Bounty Hunter V1

**589 Muse skills for bug bounty hunting, OSINT, API/web security testing, and more — ready to use.**

Repository: https://github.com/Rendi0009/The-Bug-Bounty-Hunter-V1

## What's inside

All **589 skills** are included in the [`custom-skills/`](custom-skills/) folder, unchanged:

- **recon-\*** (130) — full bug bounty pipeline: orchestration, OSINT, vulnerability-class hunting, platform hunting, WordPress, identity, validation & reporting
- **cbh-\*** (72) — lean bug bounty hunting playbooks
- **acs-\*** (64) — structured API/web security testing playbooks with Python probe scripts
- **bh-\*** (9) — defensive code-review pipeline for your own repos
- **osint-\*** (8) — OSINT methodology, specialists, autopilot, risk quantification, monitoring
- Plus video/motion/UI design, Web3/Solana, validation gates, tool catalogs, and platform references

The original ZIP (`skill-bounty-detektif777.zip`, SHA-256 `10ee5d2eeddf30435c899117fa73e72c478a4dadc42485e8e6064a66185992c8`) is attached to the [Releases](../../releases) page, byte-for-byte identical to the original package, including `node_modules` and binary assets. The `custom-skills/` folder in this repo contains every skill's text files (SKILL.md, references, scripts) so each skill is browsable and directly usable from GitHub.

## Install — Option 1: via GitHub link (no manual download)

Give this link to Muse and ask it to install from the repository:

```
Install all skills from https://github.com/Rendi0009/The-Bug-Bounty-Hunter-V1
```

Muse clones/downloads the repository in the background and installs every skill into `~/workspace/custom-skills/`. You do not need to download anything yourself.

## Install — Option 2: via file

1. Download `skill-bounty-detektif777.zip` from the [Releases](../../releases) page.
2. Upload the ZIP to Muse.
3. Ask: `Install all skills from this ZIP, exactly as-is.`

## How to use

After installation, just describe your task — Muse picks the matching skill automatically from its description. Examples:

- "Hunt this bug bounty program: <program URL>. Read the rules and scope first."
- "Run OSINT on this target: <domain>"
- "Test this API for BOLA/IDOR: <base URL>"
- "Make a product video with motion effects."

Best-practice routing: use **one orchestrator** (a deep `recon-*` skill OR a lean `cbh-*` skill, not both), **one evidence gate**, and **1–2 specialists** per task. Always read the target program's rules and scope first, test only what you are authorized to test, and verify findings with reproducible evidence before reporting.

## Severity ratings

Every finding should be rated: **Low / Medium / High / Extreme** (Extreme = Critical in most program tables).

## Notes

- Skills are playbooks (Markdown) plus optional scripts/references. Scripts should only be run after reading them, against targets you are authorized to test.
- Some skills are reference-only catalogs; their upstream tools are not bundled.
- `node_modules`/binary assets are inside the release ZIP; they can also be regenerated with `npm install` where a `package.json` exists.

---

# Bahasa Indonesia

**589 skill Muse untuk bug bounty, OSINT, pengujian keamanan API/web, dan lainnya — siap pakai.**

Semua **589 skill** ada di folder [`custom-skills/`](custom-skills/), tanpa diubah. ZIP aslinya (`skill-bounty-detektif777.zip`) terlampir di halaman [Releases](../../releases), identik byte-per-byte dengan paket original termasuk `node_modules` dan aset binary.

## Install — Opsi 1: via link GitHub (tanpa download manual)

Kasih link ini ke Muse dan minta install dari repository:

```
Install semua skill dari https://github.com/Rendi0009/The-Bug-Bounty-Hunter-V1
```

Muse yang clone/download di belakang layar dan menginstall semua skill ke `~/workspace/custom-skills/`. Kamu tidak perlu download apa pun.

## Install — Opsi 2: via file

1. Download `skill-bounty-detektif777.zip` dari halaman [Releases](../../releases).
2. Upload ZIP-nya ke Muse.
3. Minta: `Install semua skill dari ZIP ini, persis apa adanya.`

## Cara pakai

Setelah terinstall, cukup jelaskan tugasmu — Muse memilih skill yang cocok secara otomatis. Contoh: "Garap program bug bounty ini: <URL>, baca rules dan scope-nya dulu." Gunakan satu orkestrator (`recon-*` atau `cbh-*`), satu gate bukti, dan 1–2 spesialis per tugas. Selalu patuhi rules/scope program dan buktikan temuan sebelum melapor. Setiap temuan diberi rating **Low / Medium / High / Extreme**.
