---
name: grep-reference
description: Use when searching text — logs, source code, recon output, config files — with grep: pattern modes, the flags that matter, context, recursion control, and the common mistakes.
---

# grep — The Linux Command That Turns 100,000 Lines Into One Answer

Source: Devansh Patel, 28 Jul 2026 (Free). PDF: `~/workspace/bug-bounty-reports/learning/grep-reference.pdf` (23 pages).

## What grep is

Searches input for lines matching one or more patterns and prints the matching lines. Name from the old Unix ed operation `g/re/p` — global / regular expression / print. Syntax: `grep [OPTIONS] PATTERN [FILE...]`. With no file it reads stdin, so it slots into pipelines (`dmesg | grep -i error`, `ps aux | grep nginx`). **Always quote the pattern** — otherwise the shell may expand wildcards/variables before grep sees them.

## The four pattern modes

1. **BRE (default)** — Basic Regular Expressions: `grep '^ERROR' application.log`.
2. **-E (ERE)** — Extended: `|`, `+`, `?`, `()`, `{n,m}` work without backslashes: `grep -E 'ERROR|WARNING|CRITICAL' application.log`.
3. **-F (fixed strings)** — pattern treated literally, no regex interpretation. Use for config keys, URLs, code with punctuation, error messages copied from logs: `grep -F 'user.name[0]' config.txt`.
4. **-P (PCRE)** — Perl-compatible (lookarounds, advanced syntax): `grep -P '\buser\d{4}\b' users.txt`. Powerful but less portable; PCRE support depends on the grep build.

## Flags you will use constantly

- `-i` ignore case; `-v` invert (show non-matching lines — great for removing noise, e.g. `grep -v '^#'` hides comments, `grep -v '^$'` hides blank lines; combined: `grep -Ev '^[[:space:]]*(#|$)'`).
- `-n` line numbers; `-r` / `-R` recursive directory search. `-r` follows symlinks given on the command line but skips them during traversal; `-R` follows all symlinks — use deliberately.
- `-c` counts matching **lines**, not occurrences (one line with ERROR three times still counts as 1; count occurrences with `grep -o 'ERROR' file | wc -l`).
- `-l` print only filenames containing a match (stops scanning a file after its first match); `-L` lists files that do NOT contain the pattern.
- `-o` print only the matched text, one match per line — the extraction engine: `grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort | uniq -c | sort -nr | head` ranks the most frequent IPs.
- `-w` whole word; `-x` entire line must match.
- `-e` multiple patterns (`grep -e 'error' -e 'warning'`), also for patterns starting with `-`; `-f` load patterns from a file (reusable rules, IOCs, error signatures).

## Context and limits

- `-A NUM` lines after, `-B NUM` lines before, `-C NUM` both sides (groups separated by `--`, overlapping regions merged).
- `-m 5` stop after 5 matching lines per file — quick existence check.
- `-q` quiet: no output, exit status only (0 = match, 1 = no match, 2 = error) — ideal in scripts: `if grep -q 'READY' status.txt; then ...`.
- `-H` force filename prefix, `-h` suppress it. `-I` skip binary files. `--include='*.py'` / `--exclude='*.min.js'` / `--exclude-dir='.git'` / `--exclude-dir='node_modules'` define the search boundary.
- `-b` byte offsets (with `-o`, the offset of the match itself). `--line-buffered` flushes each line immediately in live pipelines (`tail -F log | grep --line-buffered -i error`).
- `--` ends options: `grep -- '--password' file` searches the literal `--password`.

## Regex survival kit

`^` line start, `$` line end, `.` any char, `[abc]` one of, `[^abc]` not one of, `*` zero+, `+` one+ (-E), `?` zero/one (-E), `{3}` exactly 3 (-E), `{2,5}` range (-E), `|` either (-E), `(...)` group (-E). POSIX classes: `[[:digit:]]`, `[[:alpha:]]`, `[[:alnum:]]`, `[[:space:]]`, `[[:upper:]]`, `[[:lower:]]`. Example: `grep -E '^(ERROR|WARNING):[[:space:]]+[0-9]{4}-[0-9]{2}-[0-9]{2}' log`.

## Five mistakes

1. Forgetting to quote the pattern (shell expands wildcards).
2. Confusing shell globs (`*.log` = filenames, expanded by the shell) with regex (`.*` = pattern).
3. Thinking `-c` counts every occurrence (it counts lines).
4. Using `-R` without considering symlinks.
5. Expecting normal grep to match across multiple lines — it is line-oriented; for multiline work use awk/sed/Perl (or GNU grep `-z` for NUL-delimited input).

## Practical commands worth saving

- Errors with line numbers: `grep -ni 'error' application.log`
- Several severities: `grep -Eni 'error|warning|critical' application.log`
- Recursive, skip deps: `grep -rni --exclude-dir='.git' --exclude-dir='node_modules' 'TODO' .`
- Config files only: `grep -rni --include='*.conf' 'timeout' /etc`
- Context around a failure: `grep -ni -C 3 'connection refused' application.log`
- Only matching files: `grep -rl 'deprecated_function' src/`
- Files missing a value: `grep -rL 'security_enabled=true' configs/`
- Literal punctuation-heavy text: `grep -F 'array[index++]' source.c`
- Extract + rank repeated values: `grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort | uniq -c | sort -nr | head`
- Value check in a script: `if grep -q 'migration_complete=true' state.conf; then echo 'Migration completed'; fi`

## Bounty use

grep is the pattern question — "which lines contain this?" — for logs, JS bundles, source code, and recon output. Pair with `awk-reference` (the field question — "what do the fields inside those lines mean?") and `wordlist-audit-supplement` (pattern files for directory brute-forcing).
