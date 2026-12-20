---
name: wordlist-audit-supplement
description: Use before directory brute-forcing in bounty hunting — audit wordlists for duplicates and missing segments, and always add the modern API-surface supplement (graphql, actuator, swagger) the default lists lack.
---

# Wordlist audit — why you never find /api/v1

Condensed from "100 of Your 142,515 Wordlist Entries Contain a Slash. That's Why You Never Find /api/v1." (Raj Namdev, 6 Nov 2026). Full text: `~/workspace/bug-bounty-reports/learning/wordlist-slash.pdf` (10 pages).

## The problem (measured, Nov 2026)

- Five standard directory lists (common.txt, raft-small, raft-medium, DirBuster-2007, big.txt): **142,515 entries, only 100 contain a `/`.** raft-small (20,115) is entirely inside raft-medium; common.txt is 88.7% inside big.txt. Merging six lists (incl. dirsearch): 172,675 entries → 115,150 unique → **33.3% duplicates**.
- **graphql, actuator, swagger appear zero times** in the SecLists lists (one graphql in big.txt). dirsearch's dictionary is the exception: 40.9% of its entries contain a slash, incl. 94 actuator, 51 swagger, 13 graphql — plus Spring bypass shapes like `actuator/;/auditevents`.
- Tools (feroxbuster, dirsearch, ffuf, gobuster) recurse, so flat lists can reach `/api/v1/orders` — but only if every segment is in the list. Recursion cannot invent a missing segment. The paths most likely to hand over an app's internals (`/actuator/env`, `/swagger-ui.html`, `/graphql`) are unreachable because their segments aren't in the list.

## The fix (4 steps)

1. **Audit the folder** — per-file unique contribution (script `wl-audit.sh` in the PDF): a file contributing single digits out of 87,649 lines is a download, not a dictionary.
2. **Scan for missing segments** — `for s in graphql actuator swagger openapi .well-known wp-json metrics oauth; do grep -ic -- "$s" list.txt; done`. Zeros are subtrees your scanner cannot reach.
3. **Build a supplement, not a replacement** — 30 lines covering the modern API surface (below). Costs 30 requests per directory.
4. **Merge with a date on top** — `{ cat common.txt raft-small-directories.txt dicc.txt supplement.txt } | tr -d '\r' | grep -v '^#' | sed '/^$/d' | sort -u > wordlist.txt`, then stamp `# built YYYY-MM-DD | sources: ...` as line 1 so you always know which list produced a hit and how old it is. Delete the rest.

## Supplement (30 lines)

```
api
api/v1
api/v2
api/docs
api/swagger
api/swagger.json
api/openapi.json
swagger-ui.html
v2/api-docs
v3/api-docs
graphql
api/graphql
graphiql
actuator
actuator/health
actuator/env
actuator/mappings
actuator/heapdump
.well-known/security.txt
.well-known/openid-configuration
wp-json/wp/v2/users
metrics
healthz
debug/pprof
server-status
phpinfo.php
.env
.git/config
.git/HEAD
config.json
```

## Rules

- Directory brute-forcing only against in-scope targets, with your own accounts, under the program's rules — and keep request rates sane (dedupe first: a third of a naive merge is duplicate requests).
- A 200 on `/actuator/env` or `/graphql` is a lead, not a finding — check what it actually exposes and whether it's in scope before reporting.
- Prefer the dated merged list over the 2 GB archive: SecLists is an archive (passwords, DNS, usernames) with a tool's worth of usable content buried in it.
