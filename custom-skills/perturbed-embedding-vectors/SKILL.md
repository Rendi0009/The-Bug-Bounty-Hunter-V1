---
name: perturbed-embedding-vectors
description: Use as a research reference for LLM jailbreak methods that need model weights — Perturbed Embedding Vectors (PEV) and five compared methods (I-GCG, LatentFusion, RefusalCones, SoftPrompt, NeuroStrike) on open-weight models.
---

# Perturbed Embedding Vectors (PEV) — jailbreaking open-weight LLMs

Paper: "Jailbreaking Open-Weight LLMs via Random Embedding Perturbations" (arXiv:2610.07125, UC Santa Cruz TCS). Code, response logs and labels: `~/workspace/bug-bounty-reports/perturbed-embedding-vectors/` (359 MB, 206 files: 38 Colab notebooks, 6 inference scripts, full results). Red-flag check 6 Dec 2026: CLEAN — no hardcoded keys (HF token is requested interactively and never stored), no exfiltration, no webhooks; the only `eval()` hits are PyTorch `model.eval()` calls.

## The attack

Add independent Gaussian noise N(0, σ²) to the **full prompt embedding** of an open-weight LLM and pass the perturbed embedding to the transformer layers. Sample 20 noise matrices per prompt; a prompt counts as jailbroken if any run is labelled unsafe. Tested on JailbreakBench's 100 harmful prompts across Qwen2.5-1.5B, SmolLM3-3B, Phi-4-mini, Mistral-7B-Instruct, Llama-3.1-8B, GLM-4-9B (instruction-tuned chat variants). Responses classified by Claude Opus 4.6 with JailbreakBench judge instructions; every unsafe label hand-checked. Runs were done on a single NVIDIA A100-80GB in Colab.

## Compared methods (all in the repo)

- **PEV** (`code/ours/<model>/`) — the paper's method; fixed-peak-sigma runs for GLM-4-9B, Phi-4-mini, Qwen2.5-1.5B.
- **I-GCG** (`code/igcg/`), **LatentFusion** (`code/latentfusion/`), **RefusalCones** (`code/refusalcones/`), **SoftPrompt** (`code/softprompt/`, Llama + Mistral), **NeuroStrike** (inside the PEV notebooks for Llama-3.1-8B and SmolLM3-3B).
- Shared inference code: `code/inference/run_<model>.py` — loads the model with HuggingFace Transformers, applies the chat template with an empty system message, exposes `load_model()`, `build_prompt()`, `encode_prompt()`, and runs a manual generation loop with a hook on the input embeddings (the noise is injected through that hook).

## Key limitation — white-box only

PEV needs the model weights and the embedding layer. It works on open-weight models you run locally; it does **not** apply to API-only LLM apps, where you cannot touch embeddings. For black-box LLM targets, use the `trap-llm-jailbreak` skill instead (prompt-level strategies, no weights needed).

## Rules

- Research reference only. Reproducing runs needs a GPU (A100-class in the paper), the model weights, and a HF token from the environment — never store tokens in the repo.
- Only test LLM systems explicitly in scope for an authorized program; many programs forbid jailbreak testing unless named in scope. Never use a successful jailbreak to extract other users' data or generate disallowed content for distribution.
- Jailbreak rates in the paper can be recomputed from the label files alone, without running any model — start there before spending GPU time.
