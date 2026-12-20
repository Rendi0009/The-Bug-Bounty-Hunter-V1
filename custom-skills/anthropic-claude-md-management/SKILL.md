---
name: anthropic-claude-md-management
description: "CLAUDE.md management Anthropic: audit instruction file vs codebase + capture session learnings. Adaptasi ke AGENTS.md/MEMORY kita: audit berkala, catat pelajaran, jangan restrukturisasi memori tanpa instruksi."
---

# Instruction-File Management (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/claude-md-management`, Apache-2.0; skill claude-md-improver + command revise-claude-md. Saudaranya `claude-code-setup` (rekomendasi otomasi read-only) dicatat di sini, tidak disimpan terpisah.
- Dua alat: audit CLAUDE.md terhadap keadaan codebase (skor kualitas + usulan update) dan capture learnings akhir sesi ke file instruksi.

## Adaptasi kita
- Padanan kita AGENTS.md/MEMORY.md/memory — audit keselarasan berkala itu bagus, tapi edit file instruksi/memori inti hanya sesuai aturan sistem & instruksi user; jangan restrukturisasi folder memori dari skill ini.
- Pelajaran sesi dicatat sebagai fakta bertanggal + sumber, bukan mengarang; entri basi ditandai, penghapusan lewat flow resmi.
- Rekomendasi otomasi (hook/skill/MCP) read-only dulu; pasang hanya yang user setujui.

## Yang kepakai
- Checklist audit: instruksi masih cocok keadaan repo? ada aturan basi/kontradiksi? pelajaran baru belum tercatat?
