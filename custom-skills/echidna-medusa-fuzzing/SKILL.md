---
name: echidna-medusa-fuzzing
description: Smart contract property fuzzing Echidna/Medusa complement Foundry invariant. Use when forge invariant kurang atau repo punya echidna/medusa config.
---
# Echidna/Medusa Fuzzing (adaptasi, vetted 2026-12-17)
Sumber pola: github.com/nuroctane/nur-cli fuzzing-with-echidna-and-medusa (Apache-2.0), Trail of Bits. Parafrase. Lokal/fork saja, no broadcast mainnet.

## Kapan
Foundry invariant default (foundry-invariant-harness). Echidna/Medusa kalau butuh coverage-guided/assertion, campaign panjang, atau config sudah ada. Medusa paralel lebih cepat; Echidna property klasik.
## Langkah
1. Tulis hukum konservasi dulu: solvency (balance>=deposits), supply, share price monoton, no free mint, access control.
2. Property `echidna_*() returns bool` / assertion mode.
3. Constrain handler: bound amount, actor set, filterFunctions/onlyFunctions — jangan fuzz upgrade/admin tanpa sengaja, hindari revert storm.
4. Run lokal: `echidna . --contract X --config echidna.yaml` / `medusa fuzz --config medusa.json`, satu fuzzer saja, timeout jelas.
5. Counterexample → shrink → replay jadi Foundry test `test/Replay_*.t.sol`, verifikasi di fork pinned commit.
## Severity
Hanya counterexample replayable di kode deployed = bukti. Crash fuzzer/config bukan finding.
## Guardrail
Jangan install script asing tanpa vet, jangan broadcast, jangan eksploitasi mainnet, free-only.
