---
name: anthropic-mcp-server-dev-reference
description: "MCP server dev Anthropic (reference): build-mcp-server/build-mcp-app/build-mcpb — pilih remote HTTP vs MCPB vs local stdio, tool design, auth DCR/CIMD, widget UI, security hardening. Deploy/connect hanya atas instruksi eksplisit."
---

# MCP Server Dev (adaptasi anthropics/claude-plugins-official, reference)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/mcp-server-dev`, Apache-2.0, 3 skill.
- `build-mcp-server` pintu masuk: interogasi use case, pilih deployment (remote streamable-HTTP default untuk wrap cloud API / MCPB bundle lokal / local stdio prototype), pola desain tool, routing ke skill khusus. `build-mcp-app` tambah widget UI interaktif di chat. `build-mcpb` paket server lokal + runtime. Referensi: auth flows, penulisan deskripsi tool, template widget, skema manifest, security hardening.

## Guardrail kita
- Reference saja; tidak scaffold/deploy/connect MCP server, tidak bikin akun/token tanpa instruksi eksplisit yang menyebut layanan+tujuan.
- MCP server = permukaan aksi baru: tool tulis/outbound butuh approval gate; kredensial lewat Secure Vault, scope minimal; deskripsi tool jangan menjanjikan yang tidak dilakukan server.
- Server MCP pihak ketiga (mis. Parallel/Context7) = data keluar ke provider; jangan kirim data sensitif/bounty rahasia.
- Free-only: hosting berbayar diskip; lokal/remote free tier diverifikasi dulu.

## Yang kepakai
- Pasangan `agent-connector-launch-kit-reference` + `anthropic-plugin-dev-reference` kalau user mau bikin connector sendiri.
