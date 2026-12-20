# Decepticon — reference only

Source: github.com/BitterSecurity/Decepticon (Apache-2.0), vetted text-only 14 Dec 2026, commit 76849b1. NOT installed, NOT run.

## What it is
Autonomous Red Team Agent: multi-agent offensive framework (LangGraph, Docker Compose stack: LiteLLM, Postgres, Neo4j, sandbox; on-demand BloodHound CE, Sliver C2, Havoc C2, Ghidra/REA). Install via curl|bash / irm|iex launcher.

## Red flags / why reference-only
- Autonomous offensive agent with C2 frameworks — conflicts with manual-only bounty guardrails; never point at bounty targets.
- curl|bash install + Docker stack + API keys in onboard wizard — credential exposure surface.
- Telemetry: opt-in (default off), but `research` tier sends objectives, chain-of-thought, commands, observations (masked identifiers, pattern-based only). Never enable.
- Execution-risk check flagged the clone; do not run/build/import its code without user's plain-words approval.

## Usable methodology (manual adaptation only)
- OPPLAN phases recon→exfiltration tracking, finding model (severity/CWE/MITRE/confidence), RoE provisioning before engagement, knowledge graph of assets, benchmark-driven validation.
- Apply manually: scope/RoE first, structured finding records, evidence over verdicts.
