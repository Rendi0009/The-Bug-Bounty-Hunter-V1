# Awesome Public Datasets — reference adaptation

Source vetted 14 Dec 2026: `awesomedata/awesome-public-datasets` (user link `awesomedata/aw` was truncated/404; this is the org's flagship repo, ~80.9k stars, commit `f29e61f`, MIT). Text-only vet: repo is just `README.rst` (2,473 lines, 1,157 dataset entries, auto-generated from `apd-core`) + LICENSE. No code, scripts, install, or API keys in the repo itself. Upstream files were NOT copied; this is a summary adaptation.

## What it is
Topic-centric curated list of high-quality public datasets across ~36 categories: Agriculture, Biology, Climate+Weather, ComputerNetworks, CyberSecurity, Economics, Education, Energy, Entertainment, Finance, GIS, Government, Healthcare, ImageProcessing, MachineLearning, NaturalLanguage, Physics, Psychology+Cognition, SocialNetworks, Software, Sports, TimeSeries, Transportation, eSports, and more. Entries carry OK/FIXME health icons (FIXME = link reported broken). Most datasets are free, some are not — the list says so explicitly.

## Useful for us
- **Video/content facts**: Sports (Football/Soccer resources + APIs, Football Charts 91 leagues, Ergast F1 API), Entertainment, PublicDomains — source material for Detektif 777 fact videos; verify numbers at the primary source before scripting.
- **Bounty/security research**: CyberSecurity (malware corpora like CCCS-CIC-AndMal-2020, breach/scam case datasets, npm/PyPI dependency-risk data), ComputerNetworks, Software — background research and training data only.
- **Finance/trading context**: Finance (central-bank exchange rates, BIS statistics, FOMC decisions register), Economics, TimeSeries.
- **General**: Government, GIS, Climate+Weather, Healthcare, MachineLearning/NaturalLanguage for future projects.

## How to use
1. Find the category in the upstream README, shortlist entries, then go to the dataset's own page (Meta link in apd-core has structured metadata).
2. Check the dataset's own license and terms before downloading or redistributing — list inclusion grants no rights.
3. Prefer OK-icon entries; FIXME entries need a live check first.

## Guardrails (explicit, do not skip)
- Index ≠ endorsement or safety audit: vet each dataset/source separately before use; downloads can be large, stale, or mislabeled.
- Free-only: some entries are paid/paywalled — check price at the source; never pay for data without explicit user approval.
- Personal-data caution: SocialNetworks/SocialSciences/Healthcare datasets may contain PII — do not download, republish, or deanonymize personal data; aggregate/public-official data only.
- Malware corpora (CyberSecurity) are reference-only: never download/run malware samples on this VM or anywhere without explicit per-case user approval in plain words.
- Copyright: datasets and derived content keep their own licenses; attribute as required, especially for monetized video use.
- Links rot and repos change owners: verify live at time of use, cite the primary source, not the list.
