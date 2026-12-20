---
name: anthropic-plugin-dev-reference
description: "Plugin dev Anthropic (reference): 7 skill bikin plugin Claude Code — hook, MCP integration, struktur/manifest, settings, command, agent, skill development + workflow 8 fase create-plugin. Reference saja; tidak install/publish tanpa instruksi."
---

# Plugin Dev (adaptasi anthropics/claude-plugins-official, reference)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/plugin-dev`, Apache-2.0, 7 skill + agents/commands.
- Skill: hook-development, mcp-integration, plugin-structure, plugin-settings (.claude/plugin-name.local.md), command-development, agent-development, skill-development (progressive disclosure, trigger kuat). Workflow create-plugin 8 fase: discovery → component planning → design → structure → implementation → validation → testing → documentation.

## Guardrail kita
- Reference metodologi saja; tidak install plugin, tidak publish ke marketplace, tidak ubah konfigurasi global tanpa instruksi eksplisit.
- Hook = kode yang jalan otomatis; hook dari plugin pihak ketiga divet text-only dulu, jangan aktifkan buta.
- Skill development-nya sejalan sistem custom-skills kita: deskripsi trigger jelas, isi ramping, referensi terpisah.

## Yang kepakai
- Kalau user suatu saat mau bikin plugin/skill pack sendiri: struktur manifest, progressive disclosure, validasi sebelum distribusi.
