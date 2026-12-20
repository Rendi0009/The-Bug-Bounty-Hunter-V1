---
name: idor-archive-hunting
description: Hunt IDORs via archived URLs (Wayback/Waymore), keyword path filtering, and targeted fuzzing of dynamic-ID paths — manual, program-rules-bound, two-identity proof.
---

# IDOR Archive Hunting

Tip shared by user 12 Dec 2026. Use during bug bounty recon/probing for IDOR/BOLA.

## Method

1. **Archive recon (passive):** pull historical URLs for in-scope subdomains from Wayback Machine or Waymore (`python3 waymore.py -i sub.target.com -mode U -xcc`). Old/removed endpoints often still respond and may lack current authorization checks.
2. **Keyword filtering:** extract paths containing sensitive keywords to narrow targets:
   `cat result.txt | grep -E "admin|manager|invoice|order|user|account|export|download"`
3. **Parameter/path fuzzing:** for a suspicious path that returns nothing, fuzz the tail segment with a small wordlist to uncover hidden parameters/sub-paths:
   `ffuf -u https://sub.target.com/promo/offer/1234/FUZZ -mc 200`
4. **Dynamic ID probing:** where a path carries a numeric/sequential ID (e.g. `/promo/offer/1234/details`), test neighboring IDs to see whether objects belonging to another account are reachable.

## Guardrails (standing, override the tip where they conflict)

- Only on targets explicitly in program scope, and only where the program allows the technique. Fuzzing/brute-forcing is automated testing — banned on manual-only programs (e.g. Abusix). Check program rules first.
- Prove IDOR with two identities you own (account A object accessed as account B), per two-identity-bola-confirmation. Stop at first proof; do not enumerate or download other users' data at scale.
- No rate-limit bypass, no IP rotation, low request volume, respect 429s.
- Never probe cloud metadata/IMDS endpoints.
- Severity only from execution evidence: a reachable archived path is a lead, not a finding, until cross-account access is proven.
