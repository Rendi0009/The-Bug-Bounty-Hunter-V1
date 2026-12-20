# Command Injection Methodology

Source: "Command Injection: Leveraging OS Commands for Exploits"
(HackLido, mccleod1290),
https://hacklido.com/blog/989-command-injection-leveraging-os-commands-for-exploits
— black-box and white-box walkthroughs of PortSwigger Academy labs and
HackTheBox challenges (Looking Glass, TimeKORP, LoveTok). CWE-78.

## Shell metacharacters

`&`, `&&`, `|`, `||`, `;`, `\n`, `>`, `<`, `$()` — and URL-encoded forms
`%26`, `%26%26`, `%7C`, `%7C%7C`, `%3B`, `%0A`, `%3E`, `%3C`, `%24%28%29`.
These chain, execute, and redirect commands alongside a legitimate parameter
(e.g. `ping 127.0.0.1; cat /etc/passwd`).

## Black-box method

1. Click through the app and find endpoints that plausibly run OS commands
   (ping, check stock, submit feedback, file operations, date/time, image
   processing).
2. Fuzz **one parameter at a time** with the metacharacter wordlist (Burp
   Intruder, battering-ram). Never fuzz two insertion points at once — if
   `productId` is clean but `storeId` is vulnerable, a combined test hides
   which one fired.
3. Read the responses: a metacharacter that returns different output, an
   error, a number, or nothing (vs. errors for the rest) marks the accepted
   separator. `;` sometimes leaks the backend script path in the error.
4. Confirm with a harmless command (`;whoami`, `|whoami`, `;id`) and read
   the output.

## Blind variants

- **Blind with time delays:** no output returns. Use `sleep 10` or
  `ping -c 10 127.0.0.1` and measure response time. If the delay does not
  trigger, the rest of the original command may be erroring — comment it
  out with `#` (URL-encoded as `%23`).
- **Blind with output redirection:** redirect output to a file the app
  serves, then read it through another feature: `;whoami > /var/www/images/output.txt`
  then fetch `?filename=output.txt` (an LFI-style read of the file you
  wrote). URL-encode as needed; `#` again comments out trailing errors.

## White-box patterns (source review)

- PHP `system("ping -c4 ${ip_address}")`, `exec("date '+" . $format . "' 2>&1")`,
  `eval(...)` on user input — unsanitized input concatenated straight into a
  shell command or into `eval()` is the classic sink.
- `addslashes()` does **not** save you under `eval()`: it escapes quotes, but
  `${...}` interpolation still executes. Payload shape:
  `/?format=${system($_GET[1])}&1=whoami` — the injected `${system(...)}`
  runs inside the double-quoted string `eval()` builds.
- Newline injection (`%0a`) breaks out of single-quoted shell contexts:
  `date '+\ncat /flag\n'`.
- Where to look in code: `system()`, `exec()`, `shell_exec()`, `passthru()`,
  `popen()`, backticks, `eval()`, and any wrapper that builds a shell string
  from request data (ping/traceroute, date formatting, file conversion,
  report generation).

## Proof and severity

- Proof is a command whose output you control and can show: `whoami`, `id`,
  `sleep`-based timing, or a redirected output file you read back. Never run
  destructive commands (`rm`, shutdown, fork bombs) on a real target.
- Command injection is typically Critical: it is unauthenticated or
  low-privilege remote code execution on the server. Report the sink, the
  exact request, the metacharacter that worked, and the observed output.

## Rules

Authorized scope only, own test data only. Test in a lab (PortSwigger
Academy labs are free and listed in the source article) before touching a
live program. Stop after impact is proven — do not explore the filesystem
beyond what the report needs.
