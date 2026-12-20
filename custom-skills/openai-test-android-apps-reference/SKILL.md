---
name: openai-test-android-apps-reference
description: Test Android apps: emulator QA with adb, screenshots, logcat, performance profiling
---

# Test Android Apps (reference)
Plugin OpenAI v0.1.2 MIT: android-emulator-qa (adb launch/input, UI-tree inspection, screenshot, logcat), android-performance (Simpleperf, Perfetto/Compose traces, gfxinfo, meminfo, heap dump).
## Relevansi
- QA app Android sendiri/emulator; pola bukti screenshot+logcat.
## Guardrail
- Hanya emulator/app sendiri atau yang diizinkan program; heap dump bisa berisi token/PII — jangan download/share heap dump target bounty. Jangan arahkan ke app pihak ketiga di luar scope.

Sumber: github.com/openai/plugins commit 31d70cc (10 Des 2026), divet text-only 14 Des 2026. Script upstream TIDAK disalin/dijalankan; ini adaptasi ringkasan metodologi + guardrail kita (free-only, manual-only bounty, severity dari bukti eksekusi, no-mock PoC).
