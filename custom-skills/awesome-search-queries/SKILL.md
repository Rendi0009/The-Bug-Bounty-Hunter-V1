# Awesome Search Queries (ProjectDiscovery)

Source: https://github.com/projectdiscovery/awesome-search-queries
(MIT, 443 stars, 1,959 commits). Community-curated list of search queries
for finding instances of products across multiple search engines. Pairs with
`spa-api-recon` and the recon phase of `claude-bounty-workflow`.

## What it is

`QUERIES.yaml` (and generated `QUERIES.json`) holds one entry per product:

```yaml
- name: jira
  type: product
  category: productivity
  engines:
    - platform: shodan
      queries:
        - '"Jira" http.title'
    - platform: censys
      queries:
        - services.software.product=`Jira`
    - platform: fofa
      queries:
        - title="Jira"
    - platform: hunterhow
      queries:
        - product.name=="Jira"
```

- `name` is CPE-formatted (Common Platform Enumeration) where available.
- `type`: product, vendor, honeypot, etc. `category` is optional.
- `engines`: shodan, censys, fofa, hunterhow, and others supported by
  ProjectDiscovery's `uncover` (same engine list as
  awesome-hacker-search-engines).

## How to use it in a hunt

- **Asset discovery:** when a program's scope names a product (or a CVE
  names one), pull its queries and run them through `uncover` to enumerate
  exposed instances — then filter to in-scope assets only.
- **Version fingerprinting:** queries keyed on titles, banners, and product
  strings help find instances running a vulnerable version before touching
  them.
- **Nuclei integration:** the project plans auto-populating search-query
  metadata in nuclei templates for related products — a template and its
  target list stay linked.
- **Contributing:** add queries for an existing product or a new product
  with queries; `QUERIES.json` is auto-generated, do not edit it by hand.

- **Worked example (user-shared 6 Dec 2026):** Netlas query `tag.name:"vbulletin"` lists internet-exposed vBulletin forums (3,176 results at share time, e.g. vBulletin 3.8.11 / 4.2.5 / 6.2.4 instances) — useful for version fingerprinting when a program's scope names vBulletin or a vBulletin CVE, and only then.

## Rules

- Search-engine results are public data, but **an instance found is not an
  instance in scope**. Only probe assets the program's scope actually
  covers; a Shodan result for a product is not authorization to test it.
- Never use these queries to mass-scan or enumerate outside a program's
  scope. One product, one scope check, then targeted testing.
