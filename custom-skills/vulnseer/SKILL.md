# VulnSEER — LLM-guided exploit payload synthesis for Java

Source: https://github.com/Ylkylkylk/VulnSEER (research artifact, paper code).
Cloned to `~/workspace/bug-bounty-reports/vulnseer/` (1.2 GB, ~40k files —
mostly bundled Java client apps and datasets). Red-flag check CLEAN:
requirements are standard ML/LLM deps (openai, torch, transformers, trl,
peft); the only webhook hits are a Gitter URL inside a bundled third-party
sample project's own `.travis.yml`; no hardcoded keys; `subprocess.run` calls
are Joern invocations, not exfiltration.

## What it is

An LLM-guided framework for **client-level exploit payload synthesis in Java
projects with vulnerable third-party dependencies**. Instead of throwing a
whole codebase at an LLM, it:

1. **Builds a Joern CPG** (code property graph) of the Java client project.
2. **Extracts call chains** from entry points to sink methods (methods
   matching a sink pattern, e.g. a vulnerable library call).
3. **Selects exploit-relevant context** with an RL-trained selector
   (Qwen3-8B base + LoRA checkpoint; CodeBERT / Qwen-LoRA / GPT policies
   exist for ablation).
4. **Asks a solver LLM** (e.g. GPT-5.2) to resolve the exploit state and
   produce a VulnSEER-format payload JSON.
5. **Validates by replay**: a Java engine replays the payload against the
   client project and reports whether the vulnerable behavior is reached and
   triggered.

Final artifact per payload: call chain, entry method, sink method, generated
payload, replay status, trigger observed or not.

## Pipeline (from the README)

- Step 1: `joern-parse /path/to/client-project --language javasrc --output
  project-cpg.bin --frontend-args --enable-file-content`
- Step 2: `VULNSEER_CPG_FILE=... VULNSEER_SINK="sinkNameOrRegex" python
  joern.py` (call-chain extraction)
- Step 3: `python main_train.py --config configs/default_config.yaml
  --curriculum configs/curriculum_config.yaml --dataset
  data/dataset_with_gt.json --total_timesteps 1000` (RL selector training)
- Step 4: `python run_multi_chain_pipeline.py --policy rl --base_model
  /path/to/Qwen3-8B --lora_path /path/to/vulnseer-rl-selector
  --solver_models gpt-5.2` (`--policy codebert|qwen_lora|gpt|
  always_include|always_exclude|random` for ablations; `--save_trace` keeps
  per-layer context-selection traces)
- Step 5: `mvn clean package` then `java -jar -noverify
  vulnseer-engine-1.0.jar -p /path/to/client-project -input
  generated-payload.json -output /path/to/validation-report`
  (batch: `bash run_selected_clients_parallel.sh`)

`prompts.txt` holds the prompt inventory used by the source code.

## Requirements

Python 3.10/3.11, JDK 17, Maven 3.8+, Joern CLI (`joern`, `joern-parse`),
CUDA GPU for RL/LoRA selector training, an OpenAI-compatible API key
(`OPENAI_API_KEY`, `OPENAI_BASE_URL`, e.g. OpenRouter). Do not commit keys.

## When this matters for bounty work

- **Java / Spring targets with a known vulnerable dependency**: the transferable
  idea is CPG call-chain → sink → minimal exploit-relevant context → LLM
  payload → replay validation. It is the systematic version of "trace the
  vulnerable library call from an entry point and build the smallest input
  that reaches it."
- Pairs with `pro-spring-security` (know the correct config, test for
  deviations) and `deep-hunting-methodology` (depth over volume, one target).
- The repo's `exploit-sketches/` are CVE-specific examples — read them as
  patterns for how a sink is reached, not as copy-paste payloads.

## Limits — read before promising anything

- **Cannot run as-is on this VM**: no CUDA GPU, no Joern CLI installed, no
  JDK/Maven verified here. Treat it as methodology + reference code, not a
  tool ready to execute.
- RL training is the expensive part; the pipeline can run with the
  `--policy gpt` or `--policy always_include` selectors instead of a trained
  RL checkpoint, at lower precision.
- Joern parsing is sensitive to Java version and project dependencies — use
  JDK 17 unless the client project requires otherwise.
- LLM outputs vary across providers/models: record solver model, endpoint,
  and selector checkpoint per run.

## Hard rules

- Only run the pipeline against code you own or that is explicitly in scope.
  Generating exploit payloads for a target's dependencies is active testing —
  it needs program scope, and a generated payload is never submitted without
  manual validation (the replay engine's "triggered" verdict is the minimum
  bar, not proof of impact on the real target).
- Never point it at a live production service; the validation engine is for
  local Java client projects.
