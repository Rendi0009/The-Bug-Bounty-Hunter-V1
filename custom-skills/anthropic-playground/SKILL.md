---
name: anthropic-playground
description: "Playground Anthropic: HTML interaktif single-file — kontrol + live preview + prompt output copyable; template design/data-explorer/concept-map/document-critique. Cocok buat explorer visual Detektif 777/Space."
---

# Playground (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/playground`, Apache-2.0, skill template playground.
- Playground = satu file HTML mandiri: kontrol interaktif di satu sisi, live preview di sisi lain, output prompt di bawah dengan tombol copy; user utak-atik lalu copy prompt balik ke agent. Template: design-playground, data-explorer (SQL/API/regex), concept-map, document-critique (approve/reject/comment).

## Guardrail kita
- Di environment kita deliverable interaktif lewat artifact/widget resmi, bukan file HTML lepas yang dipublish sendiri; publish/share hanya atas instruksi user.
- Data yang dimasukkan ke playground jangan data pribadi/rahasia kalau file akan dibagikan.
- Template upstream tidak disalin; bikin sendiri sesuai kebutuhan.

## Yang kepakai
- Explorer visual buat user memilih gaya thumbnail/video, parameter strategi, atau review draft dengan approve/reject — kontrol + preview + ringkasan pilihan.
