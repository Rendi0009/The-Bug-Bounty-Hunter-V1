---
name: x-use-reference
description: x-use REFERENCE-ONLY — pola MCP/CLI otomasi X tanpa API resmi (browser login/cookie sesi, draft gate, queue gate). Jangan install/jalankan, jangan impor cookie. Parafrase ihuzaifashoukat/x-use + dalroot/x-use (MIT), vetted 2026-12-18.
---

# x-use — REFERENCE-ONLY, jangan dijalankan

Sumber pola: ihuzaifashoukat/x-use (MCP, browser login Patchright/Playwright) dan dalroot/x-use (CLI/SDK HTTPS ke API internal X pakai cookie sesi `auth_token`/`ct0`), keduanya MIT. Installer upstream termasuk pola `curl | bash` / `irm | iex` — **jangan pernah dijalankan**. Cookie sesi tidak pernah diekspor/diimpor/ditempel di chat.

## Kenapa reference-only
- Otomasi X tanpa API resmi melanggar ToS X, risiko akun @ItemUpin25 kena restriksi/suspend — aset user, bukan buat eksperimen.
- Jalur kita sudah ada dan aman: browser live Muse dengan login user + persetujuan posting per episode.

## Pola yang layak dicuri (konsepnya saja)
- **Draft gate**: alat tulis (post/reply/engage) menghasilkan draf dulu, tak mengubah apa pun; eksekusi hanya setelah user eksplisit menyetujui draf itu. Persis aturan caption/video kita.
- **Queue gate**: antrean hanya menyimpan; jalan hanya atas perintah eksplisit, dengan cap harian.
- **Circuit breaker + rate limiter persisten**: berhenti total saat trip, reset hanya oleh manusia; operasi sekuensial, jangan burst paralel.
- Baca (search/timeline/inbox) dipisah tegas dari tulis; metrik/review harian dari data akun sendiri.
- Output JSON terstruktur + exit code jelas buat agen; log operasi tanpa menyimpan teks/cookie.

## Guardrail
- Tidak install, tidak MCP-register, tidak cookie setup, tidak multi-account farming, tidak follback/engagement bait.
- Kalau user suatu hari minta otomasi X: tawarkan jalur resmi/browser yang ada + jelaskan risiko ToS dulu, keputusan di user.
