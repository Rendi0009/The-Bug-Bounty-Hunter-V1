---
name: mobile-runtime-first-bounty
description: Mobile APK/IPA bug bounty runtime-first — proxy traffic dulu, decompile/Frida hanya kalau pinned/encrypted. Use when program scope includes mobile app.
---
# Mobile Runtime-First (adaptasi, vetted 2026-12-17)
Sumber pola: github.com/awarexone/Agentic-Bug-Hunter mobile-pentest, tsheil/cohunt mobile-security. Parafrase, bukan salinan. Reference workflow; ofensif hanya dalam scope program, akun sendiri, manual.

## Urutan
1. Scope: app package in-scope atau cuma domain API? SDK pihak ketiga (Firebase/Sentry/ads) out.
2. Install app di device/emulator sendiri, proxy Burp/mitmproxy, jalanin flow asli (login, profil, share, checkout berhenti sebelum bayar).
3. Traffic kebaca+replayable → tes API seperti web: BOLA/IDOR dua akun, auth, mass assignment, business logic. Stop decompile.
4. Pinned/encrypted/kosong → baru jadx/apktool: endpoint/base URL staging, exported activity, deep link→WebView bridge, hardcoded secret (jangan pakai secret orang; bukti minimal, redaksi).
5. Frida/objection hanya device sendiri untuk pinning/root check client-side; bypass client bukan finding — finding = backend tidak enforce.
## Severity
Dari bukti backend: secret prod terbukti akses, deep link token theft terbukti, BOLA data akun B sendiri. Exported/pinning saja = observasi.
## Guardrail
Free-only, jangan bayar, jangan akses data orang, stop proof pertama, draft ditunjukin sebelum kirim.
