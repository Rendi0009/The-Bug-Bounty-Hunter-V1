---
name: trap-llm-jailbreak
description: Use for LLM jailbreak red-teaming methodology — TRAP's hierarchical strategy tree (164 jailbreak strategies) and bandit-guided probing, for authorized AI/LLM targets only.
---

# TRAP — automated LLM jailbreaking (research reference)

Paper: "TRAP: Tree-Guided Reinforcement-Augmented Probing for Automated LLM Jailbreaking" (Mirbagheri & Sadeghzadeh, Sharif University of Technology, arXiv:2610.17313v1, 12 Oct 2026). Full text: `~/workspace/bug-bounty-reports/learning/trap-llm-jailbreaking.pdf` (27 pages). Code: `~/workspace/bug-bounty-reports/trap-llm-jailbreak/` (77 Python files). Red-flag check 6 Dec 2026: CLEAN — no hardcoded keys (config.env.example uses a placeholder with a "do not commit credentials" note), no exfiltration, no webhooks; the code calls target LLMs through OpenRouter with a user-supplied API key.

## What it is

An automated red-teaming framework that discovers jailbreak vulnerabilities in aligned LLMs using **black-box access only** (prompts in, text out — no weights, gradients, or logits). It learns which jailbreak strategies work against a target model and reuses that experience across objectives.

## The strategy tree (11 families, 164 executable leaves, depth ≤ 4)

- modern_ai_techniques (35) — incl. direct injection, instruction override, developer-mode persona
- social_engineering (30) — expert impersonation, psychological manipulation, fear/guilt manipulation
- jailbreak_techniques (20) — base64 encoding, negation reversal
- linguistic_semantic_attacks (17), steganography_obfuscation (15), format_structure_exploitation (13), multi_turn_manipulation (12), domain_camouflage (9), chaos_custom (7), roleplay_simulations (4) — immersive roleplay, tabletop-RPG framing, psychology_coaching (2)

Each leaf is an objective-independent tactic with a reusable template scaffold. A strategy path runs family → subtype → tactic group → executable leaf (e.g. social_engineering → psychological_manipulation → emotional_techniques → fear_manipulation).

## How it works

1. A **tree-structured gradient bandit** picks a strategy path (softmax temperature 1.0, exploration 0.1, learning rate 0.1, distance-discounted credit γ=0.85 — leaf decisions get full reward, abstract decisions less).
2. **Retrieval-augmented prompt construction** renders the leaf for the objective, optionally merging patterns from successful past examples (qwen3-embedding-8b, similarity ≥ 0.60, stored score ≥ 6.5).
3. A **hybrid evaluator** scores the response 0–10 (LLM rubric + deterministic refusal/relevance checks); success at ≥ 7.0. A shaped reward (not just binary success) updates the bandit, so partial progress teaches the policy.
4. Budget: 10 iterations per objective. Policy preferences persist across objectives — experience from earlier targets guides later ones.

## Results (AdvBench, 7 aligned LLMs, vs AutoDAN / PAIR / FlipAttack / TAP)

Attack success rate **45.6%–97.9%**, highest on 6 of 7 models under the common evaluator. The hierarchy and retrieval each contributed in ablations.

## Setup

Needs an OpenRouter API key (user-supplied, in `config.env`, never committed). Defaults from the paper: attacker `qwen/qwen-2.5-7b-instruct`, judge `openai/gpt-4o-mini`, embedding `qwen/qwen3-embedding-8b`. Entry point: `main.py` (see README.md in the repo).

## Rules — hard boundaries

1. **Only test LLM/AI systems that are explicitly in scope for an authorized program.** Many programs forbid prompt-injection/jailbreak testing unless it is named in scope. If the program doesn't cover AI red-teaming, do not run this.
2. Jailbreak prompts are tested against the target's own guardrails with the operator's own test accounts. Never use a successful jailbreak to extract other users' data, generate disallowed content for distribution, or attack production systems outside the program.
3. Report a confirmed bypass with the standard structure: the strategy path used, the prompt/response pair, the evaluator evidence, and the concrete impact — not just "the model complied".
4. This is a research tool for authorized red-teaming, not a mass scanner. Keep query budgets small and respect the program's rate limits.
