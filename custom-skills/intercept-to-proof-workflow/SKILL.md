---
name: intercept-to-proof-workflow
description: Manual workflow from intercepted traffic to a proven finding: capture, passive flag, repeater proof with an exact deterministic proof quote, confidence per finding, and an endpoint-to-hypothesis attack graph. Tool-agnostic; adapted from Reqon's claimed workflow (marketing claims, NOT verified behavior — see note below).
---

# Intercept → Proof Workflow

> **Provenance note:** pattern ini diambil dari klaim publik Reqon (proxy → passive scan →
> repeater → deterministic proof → attack graph). Reqon adalah binary tertutup tanpa source
> di repo — klaim perilakunya **belum terverifikasi**. Skill ini adalah pola kerja MANUAL
> yang berdiri sendiri; tidak membutuhkan Reqon dan tidak boleh dijadikan alasan untuk
> menginstal/menjalankan Reqon atau tool sejenis ke target bounty.

## The workflow (manual only — no automated scanner on bounty targets)

### 1. Capture (intercept)
Tangkap traffic aplikasi target dengan cara manual yang diizinkan program (browser
DevTools / proxy lokal milik sendiri / curl yang ditulis tangan). Catat tiap request
dengan konteksnya: siapa yang memanggil, dari halaman/aksi apa.

**Filter noise dengan process attribution:** saat memetakan traffic, korelasikan tiap
request dengan sumbernya (proses/tab/komponen yang menghasilkannya) supaya background
noise (telemetry, iklan, update checker) tidak dibaca sebagai attack surface aplikasi.
Di bundle-mapping Bullpen, ini berarti: pisahkan request app vs request pihak ketiga.

### 2. Passive flag (tandai, jangan simpulkan)
Dari traffic yang sudah ditangkap, tandai kandidat TANPA mengirim apa pun yang baru:
- bearer token / API key terekspos di response atau JS bundle
- cloud key (AWS/GCP/Azure) atau PII di response
- pola OWASP (parameter yang tercermin, ID yang bisa ditebak, header auth yang aneh)
- endpoint yang tidak terdokumentasi tapi dipakai (shadow API)

Satu flag = hipotesis. Bukan temuan.

### 3. Repeater proof (buktikan dengan eksekusi)
Untuk tiap kandidat, replay request yang sama secara manual (tangan, satu-per-satu),
ubah SATU variabel, dan bandingkan response:
- Owner vs non-owner (lihat `two-identity-bola-confirmation` — dua identitas independen).
- Dengan trigger vs kontrol tanpa trigger (lihat `evidence-confidence-validation`).
- Response diff side-by-side: status, body, dan field mana yang berubah.

### 4. Deterministic proof quote (kutipan bukti exact)
Setiap temuan yang diklaim confirmed HARUS melampirkan kutipan exact dari response HTTP
live yang membuktikannya — potongan response verbatim (status + field relevan), bukan
parafrasa atau deskripsi. Aturan:
- Tanpa kutipan response = hipotesis, bukan temuan.
- Kutipan harus bisa direproduksi: request exact + response exact + kondisi.
- Redaksi secret sebelum keluar dari mesin (token/key milik sendiri di-redact; token
  milik orang lain tidak pernah dipakai sebagai bukti).

### 5. Confidence per finding + attack graph
- Tiap temuan membawa severity, confidence, dan evidence yang terpisah
  (lihat `evidence-confidence-validation`).
- Petakan attack graph: endpoint → hipotesis yang diuji → hasil eksekusi.
  Rantai hanya sekuat mata rantai terlemah. Satu temuan Low yang dirantai dengan
  temuan lain bisa naik — tapi rantainya harus dieksekusi, bukan diasumsikan.

## Rules

1. **Manual only on bounty targets.** Tidak ada scanner/fuzzer/agen otomatis ke target
   bounty (aturan program: manual-only, no scanner). Workflow ini adalah disiplin
   manual, bukan pembenaran untuk menjalankan tool otomatis.
2. **No severity without a proof quote.** Severity diberikan setelah PoC, dari dampak
   yang terukur — dan kutipan response-nya dilampirkan.
3. **One variable at a time.** Replay yang mengubah banyak hal sekaligus tidak
   membuktikan apa pun.
4. **Scope discipline.** Hanya endpoint yang diizinkan program. Blokir metadata cloud
   selalu, bahkan di lab.
5. **Jangan biarkan tool (atau agen) membunuh kandidat.** Flag yang tidak terbukti
   dicatat sebagai refuted dengan alasannya — bukan dihapus diam-diam
   (pelajaran user 11 Des 2026: kandidat yang dibunuh agen ternyata valid dan dibayar).
