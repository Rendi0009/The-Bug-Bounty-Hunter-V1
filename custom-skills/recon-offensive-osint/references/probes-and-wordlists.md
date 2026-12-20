# Probes & Wordlists

> Reference for the `offensive-osint` skill, §16. This file is the routing core: guardrails, the always-on checks, and where each long list lives. Open the detail file for the class you are actually probing — do not load all of them.

## Guardrails (apply to every probe below)

- **Authorized, in-scope targets only**, within program rules and rate limits. Manual probing on bounty targets; no autonomous scanners/agents pointed at a target unless the program allows it.
- **Severity labels are triage hypotheses, not findings.** A reachable spec, open port, header, or parameter proves exposure, not impact. Label severity only from what the backend actually enforces — data returned, access granted, action performed — and report an honest zero when that proof is not there.
- **Stop at first proof.** Do not download heapdumps, dump buckets/repos, or pull records beyond the minimum that proves the issue.
- **Never use found credentials** — no liveness/validation calls with leaked keys. Record where a secret was exposed, redact it, report per program rules.
- **Never probe cloud metadata/IMDS** endpoints.
- Evidence per check: URL/host, UTC timestamp, status, minimal redacted excerpt, SHA-256 of the saved response (recipe in `probes-curl-recipes.md`). Never paste creds/PII/session tokens into reports or chats.
- Active steps beyond plain GET/DNS (direct-IP Host-header probes, bounce mail, triggering CDN errors, batched GraphQL, bucket object reads) only where scope/rules allow; otherwise report the candidate as unverified.

## Routing — §16 map

| Need | § | Detail file |
|---|---|---|
| Swagger/OpenAPI paths (27), GraphQL paths (13) + introspection body, missing headers (6), always-on HTTP checks (15), SAML metadata (5), SSO prefixes (8) + OIDC, JS guess-paths + sourcemaps, endpoint regex tiers, internal-host regexes | 16.1–16.2, 16.4–16.7, 16.9–16.11 | `references/probes-web-api-js.md` |
| High-risk ports (44) + Shodan InternetDB, cloud-bucket permutations + S3/GCS/Azure templates, subdomain-takeover fingerprints (27 providers), cloud-native URL patterns, container/Kubernetes exposure + registries | 16.3, 16.8, 16.12, 16.17–16.18 | `references/probes-ports-cloud-takeover.md` |
| Runnable curl one-liners for the checks above, httpx triage, evidence saving | 16.13 | `references/probes-curl-recipes.md` |
| SPF/DMARC/DKIM/BIMI/MTA-STS/TLS-RPT/DNSSEC, MX→IdP, DMARC-vendor inference, PowerShell parallel, WHOIS/RDAP/historical + reverse-WHOIS, DNS dump + TXT-token→SaaS catalog, autodiscover M365 confirmation, CAA, SOA serial | 16.14, 16.21–16.22 | `references/probes-email-dns-whois.md` |
| Origin/CDN-bypass candidates, vendor edge-appliance fingerprints + KEV CVEs, CI/CD exposure + Actions secret anti-patterns, doc/wiki leak paths + dorks | 16.15–16.16, 16.19–16.20 | `references/probes-origin-vendor-cicd-docs.md` |
| Wayback CDX queries/filters/legacy-extension pivot, common-prefix subdomain sweep (passive enum misses 20–40% of high-value hosts) | 16.23–16.24 | `references/probes-wayback-subdomains.md` |

Overlaps are deliberate cross-references, not separate findings: Docker 2375/2376 appears in ports and Kubernetes; Jenkins/GitLab in always-on, vendor, and CI/CD; origin auxiliary subdomains overlap the prefix sweep (CDN-skip check vs discovery).

## Always-on pass for every alive webapp

Cheap, high-signal; full paths, match logic, and curl in the detail files.

1. **API specs** (§16.1–16.2): probe the Swagger/OpenAPI and GraphQL path lists. Unauthenticated spec/schema = high-value enumeration lead; behind auth but open to any authenticated user = still discloses internal surface. GraphQL: also test field-suggestion leakage and batched-query acceptance where rules allow; GraphiQL/Playground/Altair markers in HTML mean a UI shipped to prod.
2. **Exposed files/endpoints** (§16.5): `/.git/config`, `/.git/HEAD`, `/.env`, `/server-status`, `/server-info`, `/.DS_Store`, `/phpinfo.php`, `/info.php`, `/actuator/env`, `/actuator/heapdump` (headers only — never download), `/_cat/indices`, Jenkins `/script`, `/manager/html`, `/wp-admin/install.php`, `/.well-known/security.txt`. Parse `/robots.txt` `Disallow:` paths as the next wordlist tier for that target.
3. **Headers** (§16.4): missing HSTS (worse on `/login`, `/signin`, `/sso`, `/admin`, `/auth`), CSP, `X-Frame-Options` (or CSP `frame-ancestors`), `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`. These are hardening gaps — usually low/info on their own in bounty triage.
4. **Identity** (§16.6–16.7): SAML metadata paths (EntityID, signing certs, SSO URL, NameIDFormat — worse if internal hostnames/non-public certs leak); SSO prefixes `auth/login/sso/idp/iam/identity/accounts/oauth.{domain}` on the root and sibling brand domains; `/.well-known/openid-configuration` on every alive subdomain.
5. **JS mining** (§16.9–16.11): scraped `<script src>` plus guess-paths, each with a `.map` sourcemap check; extract endpoints with the three regex tiers (generic quoted paths → API-biased filter → fully-qualified URLs), dedup on `(method, normalized-path-template)`; flag RFC1918, internal-suffix, and Kubernetes `*.svc` hostnames as internal-surface leaks and recon seeds.

## Asset-level pass

- **Ports** (§16.3): start from Shodan InternetDB (free, ~1 req/sec). The detail table gives per-port triage severity and why it matters; a `vulns[]` entry escalates triage one tier with the CVE list as evidence — still confirm version/reachability before claiming.
- **Buckets** (§16.8): generate candidates from the prefix/suffix/stem arsenal combined with target-identifying tokens (filter bare generic stems), HEAD first (200/301 exists, 403 exists-private, 404 skip). Listable bucket and direct object read are different severities; prove with the minimum.
- **Takeover** (§16.12): match CNAME + provider "unclaimed" signature from the 27-provider table, then confirm with a freshly fetched fingerprint DB (Subzy/Subjack/SubdomainX) — signatures drift, and a dangling CNAME alone is not a takeover.
- **Cloud-native / containers** (§16.17–16.18): fingerprint platform from URL pattern; check public-vs-IAM auth (successful anonymous invocation of a non-public function is the lead to confirm), CORS, and `/api/*` on static+functions hybrids. Docker API, kubelet, etcd, K8s API/dashboard, Helm Tiller ports/probes are in the detail table; scan public registry images for leaked layers/secrets where in scope.
- **Email/DNS identity** (§16.14, §16.22): SPF `all` qualifier + `include:` SaaS inference (>10 DNS-lookup mechanisms likely permerrors), DMARC `p/sp/aspf/adkim/pct/rua/ruf`, DKIM selector sweep + key length, BIMI, MTA-STS, TLS-RPT, DNSSEC, MX→IdP, TXT verification tokens→SaaS tenancies, CAA absence, SOA serial. `autodiscover.{domain}` resolving into Microsoft ranges (`40.96.0.0/13`, `52.96.0.0/14`, `13.107.0.0/16`) confirms M365 Exchange Online even when MX is wrapped by Mimecast/Proofpoint/Barracuda.
- **WHOIS/RDAP** (§16.21): registrant/registrar/dates/nameservers/status/abuse contact; pre-GDPR historical records and reverse-WHOIS by registrant email find adjacent assets.
- **Origin/vendor/CI-CD/docs** (§16.15–16.16, §16.19–16.20): origin candidates from DNS history, cert SANs, favicon mmh3, JARM, and CDN-skipping auxiliary subdomains, filtered against published CDN ranges/ASNs; vendor fingerprints are version+KEV checks, not vulnerability claims; CI/CD and public doc/wiki surfaces (Notion, Confluence, Trello, Miro, Figma, GitBook…) leak by public-share accident — dorks in the detail file.
- **History + subdomains** (§16.23–16.24): Wayback CDX for archived URLs/JS (old JS often held keys later removed); if `*.js` is empty on brochure-ware, pivot to `.asp/.php/.aspx/.jsp/.cgi/.cfm` and config extensions. Always pair passive CT/subfinder enum with the active common-prefix DNS sweep — wildcard certs, HTTP-only hosts, and fresh hosts are invisible to passive sources. Triage hits by ASN ownership; `vpn/gateway/citrix` → vendor fingerprint, `api/app` → webapp pass, `staging/dev/uat` → always-on checks, `intranet/eapps/eproc` → public-intranet lead.

## Detail Files

All under `~/workspace/custom-skills/recon-offensive-osint/`; open with `muse.read` only the one the task needs (contents per file are in the routing table above).

- `references/probes-web-api-js.md` — open when probing a live webapp or mining its JS.
- `references/probes-ports-cloud-takeover.md` — open for port triage, bucket enum, takeover, or platform fingerprinting.
- `references/probes-curl-recipes.md` — open when a check is chosen and you need the runnable command or evidence recipe.
- `references/probes-email-dns-whois.md` — open for spoof-feasibility, SaaS-tenancy inference, or domain pivots.
- `references/probes-origin-vendor-cicd-docs.md` — open for CDN-origin candidates or perimeter/product fingerprinting.
- `references/probes-wayback-subdomains.md` — open for archived-content or subdomain discovery.
