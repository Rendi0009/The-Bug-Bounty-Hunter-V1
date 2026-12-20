---
name: anthropic-security-guidance
description: "Security guidance Anthropic: 3 lapis review kode AI — pattern warnings ~37 pola berbahaya, LLM diff review, agentic commit review trace data flow (IDOR/auth bypass/SSRF) + scan live key di commit. Metodologi dipakai manual; hook/plugin tidak diinstall tanpa instruksi."
---

# Security Guidance (adaptasi anthropics/claude-plugins-official)

## Sumber & vet
- anthropics/claude-plugins-official commit c976f69 (11 Des 2026), vet text-only 14 Des 2026, tidak diinstall/dijalankan, file upstream tidak disalin — adaptasi ringkasan ini saja. Plugin `plugins/security-guidance`, Apache-2.0, hooks + tests.
- Tiga lapis: (1) pattern warnings regex instan saat edit/write untuk ~37 pola berbahaya (yaml.load tak aman, pickle/torch.load untrusted, innerHTML mentah, hardcoded secret, curl -k, SSH host-key check mati, TLS lama); (2) LLM diff review di akhir turn, finding high-severity dikembalikan untuk diperbaiki sebelum user lihat; (3) agentic commit review saat git commit yang trace data flow lintas file (IDOR, auth bypass, cross-file SSRF) + scan live key ~20 provider & private key tanpa passphrase di baris yang ditambah commit, lokal tanpa model/kredensial, yang dilaporkan file/baris/jenis key saja bukan nilainya.

## Guardrail kita
- Plugin/hook tidak diinstall tanpa instruksi eksplisit; metodologinya dijalankan manual di review kode kita.
- Scan secret: jangan pernah cetak/commit nilai key; temuan key orang lain jangan dipakai/disebar.
- LLM diff review mengirim diff ke provider model — kode rahasia/bounty sensitif jangan dikirim ke layanan luar tanpa instruksi yang menyebut data+tujuan.
- Pattern warning ≠ bukti vuln; severity tetap dari eksekusi/konteks backend.

## Checklist manual yang diambil
1. Saat nulis/edit kode: cek pola berbahaya di atas + secret hardcoded + TLS/host-key verification.
2. Sebelum selesai: review diff sendiri khusus high-severity.
3. Sebelum commit/submit: trace data flow lintas file untuk IDOR/auth/SSRF + scan key di diff (termasuk .env yang tak ter-review).
