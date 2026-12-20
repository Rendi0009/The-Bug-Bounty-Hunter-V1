---
name: awk-reference
description: Use when text needs understanding, not just searching — field extraction, filtering, counting, ranking, grouping, and joining from logs, recon output, and probe results with awk.
---

# AWK — The Linux One-Liner That Turns Chaos Into Data

Source: Devansh Patel, 3 Sep 2026 (updated 7 Sep 2026). PDF: `~/workspace/bug-bounty-reports/learning/awk-reference.pdf` (50 pages).

## What awk is

A pattern-scanning and text-processing language: INPUT → RECORDS → FIELDS → CONDITIONS → ACTIONS → OUTPUT. By default it reads one line at a time (a record), splits it into fields, and runs `pattern { action }` on each. Named after its creators Aho, Weinberger, Kernighan (Bell Labs, 1970s). The difference from grep: grep answers "which lines contain this pattern?"; awk answers "what do the fields inside those lines mean, and what do I extract, calculate, count, transform, or report from them?"

## Core model

- `$0` entire record, `$1` first field, `$2` second, `$NF` last field, `NF` number of fields. Explore unfamiliar text first: `awk '{print "fields=" NF, "first=" $1, "last=" $NF}' file`.
- `print $1, $3` uses the output separator (OFS); `print $1 $3` concatenates (`Alice85`). One comma, completely different result.
- **FS** (input field separator, `-F:` or `BEGIN {FS=":"}` — e.g. `awk -F: '{print $1, $7}' /etc/passwd`), **OFS** (output separator), **RS/ORS** (record separators — a record does not have to be a line; `RS=""` treats paragraphs as records).
- **NR** (record number across all input), **FNR** (record number inside the current file — resets per file), **FILENAME**.
- **BEGIN** runs before input, **END** after all input — accumulators live here: `awk '{sum += $3} END {print "Total:", sum}' file`, averages, min/max.

## Patterns and conditions

- `pattern {action}` — either side can be omitted (no pattern = every record; no action = print matching records).
- Regex: `/Science/` anywhere in the record; `$2 ~ /^Sci/` on a field; `!~` negates; portable case-insensitive via `tolower($2) == "science"`.
- Comparisons `== != > < >= <=`; logical `&& || !`; `if/else if/else`; arithmetic on numeric fields (`$2 * $3`, totals, averages with `printf "%.2f"`).
- `printf` for clean output: `awk '{printf "%-12s %-10s %5d\n", $1, $2, $3}' file` (`%s %d %f %.2f %-12s %5d`).
- Loops (`for (i=1; i<=NF; i++)`), string functions: `length()`, `toupper()`/`tolower()`, `substr()`, `index()`, `split()`, `sub()` (first match) / `gsub()` (all matches), `match()`.

## Associative arrays — the feature that changes everything

Arrays take string keys: `count["404"]++`. The pattern `array[key]++` is worth memorizing — use it for IPs, status codes, endpoints, usernames, ports, error types, domains. `!seen[$1]++ {print $1}` prints each value once (arrays as sets).

## Log analysis

Common access-log fields: `$1` = client IP, `$7` = path, `$9` = status code.

- 4xx/5xx: `awk '$9 >= 400 {print $1, $7, $9}' access.log`
- Status distribution: `awk '{code[$9]++} END {for (c in code) print c, code[c]}' access.log | sort -n`
- Top IPs: `awk '{hits[$1]++} END {for (ip in hits) print hits[ip], ip}' access.log | sort -nr`
- Top paths: `awk '{path[$7]++} END {for (p in path) print path[p], p}' access.log | sort -nr`
- Rank failure patterns: `awk '$9 >= 400 {key=$9 " " $7; count[key]++} END {for (k in count) print count[k], k}' access.log | sort -nr`
- Failed SSH by source (don't assume the IP's field position — loop for the word `from`): `awk '/Failed password/ {for (i=1;i<=NF;i++) if ($i=="from") failed[$(i+1)]++} END {for (ip in failed) print failed[ip], ip}' auth.log | sort -nr`

## Bug bounty and authorized recon (post-processing only)

Use only against targets you are authorized to test. awk does not replace recon tools — it makes their output understandable.

- Unique hosts from a URL list: `awk -F/ '{print $3}' urls.txt | sort -u` (splitting `https://app.example.test/...` on `/` puts the host in `$3`).
- Unique query parameter names: `awk -F'?' 'NF > 1 {n=split($2, pair, "&"); for (i=1;i<=n;i++) {split(pair[i], kv, "="); print kv[1]}}' urls.txt | sort -u`
- Probe triage (`probe.txt` lines are `STATUS URL`): successful `awk '$1 >= 200 && $1 < 300 {print $2}' probe.txt`; 403+5xx `awk '$1 == 403 || $1 >= 500 {print $1, $2}' probe.txt`; status distribution `awk '{count[$1]++} END {for (c in count) print c, count[c]}' probe.txt | sort -n`.

## Pipelines and advanced patterns

- Reads stdin when no file is given: `ps aux | awk 'NR == 1 || $3 > 1.0 {print $1, $2, $3, $11}'`; `df -h | awk 'NR == 1 || $5+0 >= 80 {print}'` (the `$5+0` trick forces `81%` to behave numerically).
- One awk program can replace `grep | cut | sed` chains once the task involves matching + extraction + conditions + calculations + grouping.
- `next` skips the current record (e.g. skip comments/blanks: `awk '/^[[:space:]]*(#|$)/ {next} {print $1, "=", $2}' config.txt`). Range patterns: `awk '/--- START ---/,/--- END ---/' report.txt`.
- Pass shell variables with `-v`: `awk -v min="$limit" '$3 >= min {print $1, $3}' scores.txt` — cleaner and safer than injecting shell variables into the program.
- **NR == FNR multi-file trick** (join): `awk 'NR == FNR {name[$1]=$2; next} $1 in name {print $1, name[$1], $2}' users.map roles.map` — while reading the first file NR==FNR is true (store the lookup); in the second file FNR resets and NR doesn't, so the stored array is used.
- User-defined functions; when a one-liner gets too big, use `-f script.awk` (readable 20-line script beats a legendary 400-character one-liner nobody can debug).
- **gawk vs POSIX awk**: check with `awk --version`. gawk extensions: `FIELDWIDTHS` (fixed-width data), `FPAT` (define what a field looks like, the opposite of FS), array controls, richer input handling, CSV support in modern versions (`gawk --csv 'NR > 1 {print $1, $3}' data.csv`). Prefer portable features for scripts that must run everywhere.

## Limits and cautions

- **CSV**: `awk -F, ` is not a complete CSV parser — quoted commas break it (`"Charlie, Jr.",red,88`). Use gawk's `--csv` or a real parser.
- **JSON/HTML/XML/complex URLs**: use a real parser (`jq` for JSON), not awk. For binary formats, format-aware tools. For large-scale dataframe work, Python/pandas or SQL.
- **`getline` and `system()`**: awk can read external command output and execute commands — powerful in controlled scripts, but **never concatenate untrusted input into shell commands** (logs, HTTP responses, filenames, user input → command injection). Text is data; commands are execution; keep that boundary clear.
- Array iteration order (`for (k in array)`) is not guaranteed sorted — pipe through `sort` when order matters.

## Tool roles (grep / cut / sed / awk)

| Tool | Best first question |
|---|---|
| grep | Which lines match this pattern? |
| cut | Which fixed columns do I want? |
| sed | How do I transform this text stream? |
| awk | How do I parse fields, apply logic, calculate, remember state, and format the result? |

They overlap and are designed to work together (`grep 'Failed password' auth.log | awk '{print $1}'` is perfectly valid). Use the tool that best matches the structure of the problem.

## Five common mistakes

1. Forgetting shell quoting — use single quotes around the program (`awk '{print $1}'`), never double quotes (the shell expands `$1`).
2. Confusing commas with concatenation (`print $1, $2` uses OFS; `print $1 $2` joins directly).
3. Assuming every format is simple (CSV/JSON/HTML/XML need real parsers).
4. Assuming array output is automatically sorted (pipe to `sort`).
5. Turning every problem into a giant one-liner (use `-f`, functions, comments).

## Cheat sheet

`$0` record · `$1…$N` fields · `NF` field count · `$NF` last field · `FS`/`OFS`/`RS`/`ORS` separators · `NR`/`FNR`/`FILENAME` · `BEGIN`/`END` · `~`/`!~` regex match · `&&`/`||`/`!` · `next` · `length()` `substr()` `index()` `split()` `sub()` `gsub()` `match()` `tolower()` `toupper()` · `array[key]++` frequency counter · `key in array` membership · `delete array[k]`.

## Learning order

`{print $1}` → `$0, $1, $NF, NF` → `-F`/`FS` → `OFS` → `NR, FNR, FILENAME` → `pattern {action}` → regex with `~` → comparisons → `if/else` → `BEGIN`/`END` → arithmetic → loops → string functions → associative arrays → `NR == FNR` → functions and `-f` → gawk extensions.
