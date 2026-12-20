---
name: grok-x-search
description: "Referensi pencarian X (Twitter) real-time via Grok Build CLI x_search untuk reaksi/tren post publik — REFERENSI SAJA, butuh langganan SuperGrok/X Premium atau XAI_API_KEY berbayar, jangan aktifkan/install/login tanpa persetujuan eksplisit user (free-only)."
---

# Grok X Search — referensi saja (berbayar)

## Sumber & status vetting (12 Des 2026)
- Repo persis: https://github.com/kgmkm/muse-grok-x-search — commit ter-clone `03c5d13f40600ffe8239e547a5eea6d626be1e85`, MIT.
- Clone teks: `~/workspace/bug-bounty-reports/muse-grok-x-search/repo/` (8 file: README EN/JA, SKILL.md, skill.yaml, docs/, LICENSE; tanpa script executable).
- Vetting: tidak ditemukan exfiltrasi/telemetri/curl|bash/instruksi tersembunyi. SKILL upstream justru melarang membaca `~/.grok/auth.json`, meminta password/OTP, dan melarang aksi tulis (posting/reply/like/repost/follow).
- **Status: REFERENSI SAJA — TIDAK diinstall tool-nya, TIDAK login, TIDAK ada API key dimasukkan.** Alasan: butuh akun Grok Build berbayar (SuperGrok / X Premium family) atau `XAI_API_KEY` berbayar; user free-only. Instruksi install di repo bukan perintah user.

## Apa gunanya (kalau suatu saat user punya akses berbayar & menyetujui)
Muse bawaan tidak search X. Skill ini memanggil CLI Grok Build (xAI) yang punya tool `x_search` untuk post publik X: reaksi/tren/quote/reply dengan tanggal, akun, ringkasan, URL. Hasilnya ringkasan model Grok, bukan teks mentah — verifikasi post asli via URL untuk keputusan penting. Satu search ter-scope ~26 detik di tes penulis (2026-11-01) dan mengonsumsi kuota langganan.

## Guardrail wajib sebelum pakai
1. Minta persetujuan eksplisit user dulu (biaya/langganan + install CLI resmi x.ai + login device-code oleh user sendiri di device-nya). Jangan pernah minta/terima/ketik password X atau OTP; jangan baca/cetak file auth Grok.
2. Jangan masukkan/simpan API key apa pun dari chat; kredensial hanya lewat jalur aman resmi bila user memilih.
3. Read-only mutlak: prompt harus eksplisit melarang posting, reply, like, repost, follow. Satu search ter-scope per pertanyaan, sebut topik/hashtag + rentang tanggal, minta jumlah terbatas + tanggal/akun/ringkasan/URL, dan "not found" jujur daripada mengarang post.
4. Catatan versi upstream (2026-12-01): Grok Build 2.x "unified" XSearch-nya gagal ("not available for this account"); yang terverifikasi jalan standalone 1.x (1.0.97). Cek ulang fakta ini sebelum pakai — beta, plan eligible bisa berubah. Sesi login sering kedaluwarsa; itu rutin, bukan kerusakan.
5. Atribusikan klaim ke akunnya, kutip seperlunya saja. Untuk web umum pakai browser.search; IG/FB/Threads pakai social search bawaan.

## Update vet ulang 14 Des 2026 (commit `7d88548`, 13 Des 2026)
- Repo masih 8 file teks (README EN/JA, SKILL.md, skill.yaml, docs/terms-research + findings, LICENSE MIT), tanpa script executable. Vet text-only; tidak ada yang diinstall/dijalankan, tidak login, tidak ada API key. Status tetap REFERENSI SAJA (berbayar, free-only).
- Temuan baru upstream (issue #1, sejak 24 Nov 2026): di sebagian akun, tool hosted `x_search` tidak pernah diekspos ke model walau install+login benar (terkena akun unified-subscription, SuperGrok, dan SuperGrok/X Premium; CLI 1.0.70–1.0.106). Di akun penulis (X Premium, grok-4.7) versi yang sama jalan (terverifikasi 1 Nov, 1 Des, 13 Des 2026) — jadi ini gating server-side per akun/plan, bukan konfigurasi lokal.
- Kalau suatu saat dipakai: probe dulu (minta agent pakai X search bawaan untuk topik terkini, atau balas persis `NO_X_SEARCH_TOOL` kalau tidak ada). Kalau probe gagal, berhenti — jangan debug config lokal: `search_tool`/`use_tool` hanya menjangkau MCP lokal, flag/env tidak ada yang diketahui bisa memunculkan tool-nya. Waspada jebakan halusinasi: prompt yang memaksa `x_search` bisa bikin model mengarang shell command bernama itu dan memicu prompt izin — jangan approve.
- Catatan sampingan docs/findings: SearXNG/RustXNG tidak punya engine X sama sekali, jadi bukan jalur alternatif buat search X.
