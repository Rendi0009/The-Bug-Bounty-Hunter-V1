---
name: anthropic-claude-security-reference
description: "Claude Security plugin Anthropic (reference-only): tim agent security researcher map arsitektur, hunt per komponen, verifikasi independen tiap finding, patch file usulan. Autonomous scan = reference saja; bounty tetap manual, scope program, severity dari bukti backend, draft approval sebelum submit."
---

# Claude Security (adaptasi anthropics/claude-plugins-official, reference-only)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/claude-security`, lisensi sendiri (bukan Apache-2.0 generik; ada NOTICE/SECURITY/ATTACK-SURFACE/CI/TUI docs), berisi agents/hooks/scripts/workflows + binary/launcher `claude-security`.
- Isi: versi in-session produk hosted Claude Security — agent memetakan arsitektur codebase, hunt di semua komponen, verifikasi independen tiap finding sebelum masuk report, lalu opsional bikin patch file terarah yang user review/apply sendiri. Rekomendasi model Opus/Fable kelas atas (berbayar lewat langganan/API Claude).
- README sendiri: scan jalan dengan permission user, tanpa isolasi tambahan; hanya scan kode milik sendiri / yang ada izin tes; repo tak tepercaya harus di-sandbox dulu.

## Guardrail kita (mengoverride upstream)
- **Reference-only, tidak diinstall/dijalankan.** Autonomous multi-agent security scanning bertabrakan dengan aturan manual-only bounty kita.
- Buat bounty: metodologinya saja yang diambil — map arsitektur dulu, hunt per komponen/flow, verifikasi independen (role terpisah) sebelum finding dinyatakan, patch usulan terpisah dari report. Severity hanya dari bukti eksekusi backend, honest zero valid, stop at first proof, draft approval sebelum submit, hanya target in-scope dengan akun tes sendiri.
- Scan repo pihak ketiga yang di-clone (skill/repo user share) = kode tak tepercaya: jangan jalankan hooks/scripts-nya; vet text-only seperti biasa.
- Biaya model Claude Code/API di luar free-only; jangan langganan/beli kredit demi plugin ini tanpa keputusan eksplisit user.

## Yang kepakai
- Pola map → hunt → independent verify → report persis role-split pipeline kita; pakai sebagai penguat disiplin, bukan pengganti PoC manual.
- Patch-file terpisah yang di-review manusia = format rekomendasi fix yang rapi buat report bounty.
