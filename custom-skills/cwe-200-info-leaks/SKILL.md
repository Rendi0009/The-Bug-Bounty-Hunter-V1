# cwe-200-info-leaks

CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor) —
"info leaks". Methodology guide adapted from "Panduan Pemburu Bug untuk
CWE-200" (Medium, @4osp3l), shared by the user 10 Dec 2026.

## What counts as a leak

An info leak is when an application reveals information to someone who
should not see it or is not authorized to access it — "the app talks too
much". Not every piece of information is a leak. The test:

**Does this information help an attacker understand, target, or abuse the
system?** If yes, it is a leak. If no, it is just information.

When you find information, ask:
1. Is it sensitive?
2. Should it be private?
3. Am I allowed to access it?
4. As an attacker, what could I do with it?
5. Would I want this hidden if this were my application?

If you can answer these, report it.

## Clearly NOT leaks (do not waste reports)

- Website title, company name, public documentation
- Explicitly documented public API fields
- Generic error message ("Something went wrong")
- "This site uses HTTPS" (public knowledge, helps nobody)

## Golden rule — where to look

**"Do things the application does not expect, and watch how it talks."**
Info leaks are everywhere, but they surface when you step off the happy
path. Examples from the guide:

- `/api/admin/user` returns your own info, but `/api/admin/user/*`
  returns ALL users' PII — the app did not expect the wildcard `*`.
- `/home` returns 200 with the needed info, but `/home/` (trailing slash)
  redirects to `http://localhost:6500/api/v2/home/contacts` — the app did
  not expect the `/`, and the redirect leaks internal host, port and route.

Hunting grounds: error messages and stack traces, redirects (Location
headers pointing at localhost/internal hosts), API responses (extra fields,
internal IDs, debug data), JS bundles (internal URLs, keys, comments),
response headers, verbose 404s, trailing-slash / wildcard / encoded-char
variations of known endpoints, and Google dorking (the guide rates
dorking as 100% useful for finding leaks).

## Severity — rated by sensitivity and attacker value, not flashiness

- **Low:** internal file paths / ports / IP addresses
- **Medium:** user PII (contact details not meant to be public)
- **High:** internal API keys that can lead to restricted-resource access
- **Critical:** credentials or tokens, database connection strings

Info leaks are often the FIRST step, rarely the final exploit — attackers
collect leaks before exploiting. A leak's value is what it enables next.

## Impact framing (how to get leaks accepted)

The biggest misconception that kills leak reports: "it can't be
exploited". Often technically true and completely irrelevant. Two real
outcomes from the guide:

- The author reported a leak revealing internal hostname + port + endpoint.
  The program asked for impact; the author answered honestly: "I can't
  prove impact by connecting because I can't reach the service
  (localhost:6500)". The report was ACCEPTED and paid ($$$). Honest
  scoping of what you cannot do beats inventing impact.
- The same author reported leaked internal database table names; that
  company closed it as Informative, demanding proof of exploitability.
  Verdict varies by company — some understand the risk, others need
  convincing. Frame the report around what the leak enables (infra mapping,
  targeting, next-step attacks), not around an exploit you did not run.

## Guardrails

- Check the target program's "do not pay" list FIRST. Many programs
  explicitly exclude version disclosure, error pages showing nothing
  sensitive, and public info — e.g. BetterTeam excludes software version
  disclosure and error pages/stack traces showing nothing sensitive.
- A leak that is already public or documented is not a finding.
- Stop at first proof. Never use leaked credentials, tokens, or keys, and
  never keep other people's data found through a leak.
- Do not confuse "interesting" with "sensitive" — run the five questions
  above before writing a report.

## Related skills

- spa-api-recon (JS bundle mining — internal URLs and keys live there),
  ssrf-internal-discovery (internal host/port leaks feed SSRF),
  low-hanging-bugs, bug-bounty-triage (check the not-paid list first).

## Source

- Medium, @4osp3l — "Panduan Pemburu Bug untuk CWE-200" (link shared
  truncated as medium.com/@4osp3l/the-ar…; full URL not available).
