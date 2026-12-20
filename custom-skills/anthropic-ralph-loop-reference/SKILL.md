---
name: anthropic-ralph-loop-reference
description: "Ralph Loop Anthropic (reference-only): loop agent self-referential via Stop hook, prompt sama diulang sampai completion promise/max iterations. Autonomous loop = reference; tidak dijalankan, Stop user tetap menghentikan apa pun."
---

# Ralph Loop (adaptasi anthropics/claude-plugins-official, reference-only)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/ralph-loop`, Apache-2.0, commands/hooks/scripts.
- Teknik Ralph Wiggum: Stop hook mencegat exit, prompt yang sama dimasukkan lagi, kerja sebelumnya persisten di file/git history, iterasi sampai completion promise tercapai atau max-iterations.

## Guardrail kita
- **Reference-only, tidak diinstall/dijalankan.** Loop otonom tanpa pengawasan bertabrakan dengan kontrol user; "Stop" dari user menghentikan item itu juga, bukan dilawan hook.
- Risiko: biaya token/model jalan terus, perubahan file berulang tanpa review, loop tidak konvergen. Kalau suatu saat user eksplisit minta loop terbatas: max-iterations kecil, scope file jelas, kriteria selesai terverifikasi mesin (tes lulus), laporan tiap iterasi.
- Jangan arahkan loop ke target bounty/probing; manual-only tetap berlaku.

## Yang kepakai
- Ide intinya saja: state persisten di file + kriteria selesai eksplisit + iterasi terukur — sudah kita pakai manual lewat checklist/ledger.
