---
name: waf-bypass-methodology
description: Use when a filter or WAF blocks your input on a web target — how to confirm a filter exists, identify the vendor, isolate the exact trigger token, mutate systematically, and attack the request position instead of the payload.
---

# WAF Bypass Methodology for XSS

Source: Nitin Yadav, 19 Sep 2026 (Freedium export). PDF: `~/workspace/bug-bounty-reports/learning/waf-bypass-xss.pdf` (8 pages). This is a methodology reference — how to think about filters, not a payload list.

## The framing that matters

**A web application firewall does not fix anything.** It sits in front of the application and rejects requests that look suspicious. The vulnerability behind it is still there, unchanged. If you get input past the filter, you have not created a bug — you have demonstrated that a bug the application already had is reachable.

Two consequences:

1. When a WAF blocks you, the correct conclusion is not "not vulnerable." It is **"I cannot currently tell."** Treating the first as the second is how people walk away from real findings.
2. When you report, **the finding is the application flaw. The WAF bypass is how you proved it.** Reports that lead with "I bypassed your WAF" invite the response "we will add a rule," which fixes nothing.

## Step 1: confirm it is actually a WAF

Distinguish three things that look similar in a browser and are completely different in a proxy:

- **403, 406, 501, a challenge page, or a connection reset** → something in front rejected you.
- **200 with characters stripped or encoded** → the application processed your input. Not a WAF problem.
- **400 or a validation message** → input validation in the app.

Clean test: send something that a signature would hate but that is meaningless to the application — a classic attack string in a parameter the endpoint does not use. If that gets blocked while a normal request succeeds, there is a filter in front.

## Step 2: identify the vendor

Worth two minutes, because knowing the vendor tells you what class of rules you are facing. Read response headers (`Server`, `Via`, `x-*`, `cf-*`, `Set-Cookie`), cookie name prefixes, characteristic block-page wording, and the error-reference format on the block page. Fingerprinting tools exist and are fine, but reading the headers yourself teaches you more.

If the target sits behind a large CDN, also check whether you can reach the origin directly. A WAF deployed at the edge protects nothing if the origin IP is exposed and accepts direct connections — that is worth checking early, and is itself a reportable finding.

## Step 3: isolate the trigger, one change at a time

**Do not start with a maximally obfuscated payload.** If it works, you have learned nothing about why. If it fails, you have learned nothing about what to change. Either way you are guessing.

Instead, binary-search down to the exact token that trips the rule: start with input that gets blocked, cut it in half, send both halves separately, take the half that gets blocked, cut that in half again, repeat until you have the shortest string that still triggers a block. Now you know precisely what the rule matches — everything after this is targeted rather than random. If the trigger is an event-handler name, you need a different event; if it is a tag name, a different tag; if it is any angle bracket followed by a letter, you need attribute context instead.

This one habit will do more for your success rate than memorising payloads.

## Step 4: mutate while preserving meaning

Once you know the trigger, change only that, using the fact that the browser accepts far more variation than a signature anticipates:

- **Case**: tag names, attribute names, and schemes are case-insensitive in HTML.
- **Whitespace and separators**: tab, newline, carriage return, form feed are valid between attributes; a slash also separates them. Whitespace is permitted around the equals sign.
- **Encoding layers**: percent-encoding, double percent-encoding, HTML entities in decimal and hex, with and without padding and trailing semicolons. Key question: how many decodes does the WAF perform versus the application?
- **Alternate constructs**: a different tag with the same effect, a different event that fires the same way, a different way to reach the same function. Custom elements with event handlers are useful because signatures tend to enumerate known tag names.
- **Avoiding the literal keyword**: property access via brackets, string reconstruction, tagged templates instead of parentheses. The browser evaluates code; the signature matches text.
- **Comments and junk**: some parsers tolerate comment sequences inside constructs where a signature does not expect them.

Change **one** variable per request, and keep a log of what you sent and what came back. A spreadsheet with input, status code, and notes will out-perform intuition every time.

## Step 5: attack the position, not the payload

Often the more productive route — put the input somewhere the filter inspects less carefully:

- **Request method and location**: if the endpoint accepts both, move the parameter between query string, body, and headers. Inspection depth frequently differs.
- **Content type**: the same data as form-encoded, JSON, multipart, or XML. Parsers differ, and a WAF that understands one format may treat another as opaque.
- **Parameter pollution**: supply a parameter twice, with the input split across both, where the WAF reads one occurrence and the application concatenates or takes the other.
- **Body size**: inspection often stops after a configured number of bytes. Padding before the input can push it past the inspection window.
- **Encoding of the transport**: chunked bodies, unusual charsets, and multipart boundaries have historically created parser differentials between an inspector and an application.
- **The fragment**: the strongest position of all for DOM sinks — put the input after the hash and the WAF never receives it. This is not a bypass so much as a demonstration that the WAF was never in the path. Always try the fragment first when the sink is DOM-based.

## Step 6: tooling, and its limits

Automation helps with the mechanical part — Burp Intruder with a wordlist of variants, or a purpose-built fuzzer, churns through mutations faster than you can by hand. What automation will not do is reason about *why* something was blocked. It produces a list of hits and misses. The isolation step (step 3) is what turns that list into understanding, and understanding is what lets you construct the next bypass instead of waiting for a tool to stumble onto one. A sensible division: automate the mutation sweep once you know the trigger token, and do the isolation by hand. The reverse order wastes thousands of requests and teaches you nothing.

Two practical cautions:

- **Rate**: high-volume fuzzing against a WAF-protected target is the fastest way to get IP-banned, and on some programs account-banned. Slow down — adaptive blocking makes later results unreliable anyway once you have annoyed the system.
- **Never rotate infrastructure to evade blocking.** Testing whether a control fails to protect the application is research. Actively evading a target's defensive controls to keep hammering them is not, and programs treat it very differently. If you get blocked, pause, reduce rate, and if necessary contact the program.

## Impact ladder

- **Informational** — WAF blocks everything, no evidence of an underlying flaw. You cannot conclude the application is safe; you can only report that you could not test properly. Say exactly that if you report at all.
- **Low** — bypass demonstrated, but the application behind it correctly encodes output. The WAF is redundant here. Minor finding, if any.
- **Medium to high** — bypass plus a real application vulnerability behind it. The severity is the application flaw's severity. The bypass is evidence, not the finding.
- **High** — origin reachable directly, making the entire edge protection irrelevant for anyone who finds the address.
- **Critical** — any of the above on an authenticated, high-value origin with a stored or no-interaction path.

Include this sentence in every report of this type: *the underlying vulnerability is in the application, and the filter should not be treated as the remediation.* That single line prevents the most common bad outcome — a team adding one signature and closing your report.

## Checklist

- A WAF does not fix the bug. Getting past it proves the bug is reachable, not that you created it.
- Blocked does not mean not vulnerable. It means you cannot tell yet.
- Distinguish block from sanitise from validation by status code and response shape before doing anything else.
- Confirm a filter exists by sending something signature-hostile but meaningless to the endpoint.
- Identify the vendor from headers, cookies, and block-page format. Two minutes, shapes everything after.
- Check whether the origin is reachable directly. Edge protection with an exposed origin is not protection.
- **Binary-search down to the exact trigger token.** This single habit beats memorising payloads.
- Mutate one variable per request and log everything.
- Attack the position as well as the payload: method, content type, parameter pollution, body size, transport encoding.
- **Try the fragment first for DOM sinks.** It removes the WAF from the path entirely.
- Automate the sweep after isolation, never before.
- Keep the rate sane, and never rotate infrastructure to evade blocking.
- Report the application flaw as the finding, and say plainly that the filter is not the fix.
