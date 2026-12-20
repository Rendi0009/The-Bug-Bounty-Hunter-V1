---
name: flowsint-spiderfoot-recon-ng-osint
description: Pilih dan pakai aman Flowsint (graph OSINT self-hosted), SpiderFoot (sweep OSINT 200+ modul), dan Recon-ng (console workspace/modul marketplace) untuk recon bug bounty pasif in-scope. Manual-only default, automation hanya kalau program eksplisit mengizinkan, seed hanya aset in-scope, tanpa doxxing/breach credential. Use saat memetakan attack surface target bounty dan butuh graph, sweep lebar, atau rantai modul terstruktur.
---

# Flowsint / SpiderFoot / Recon-ng — OSINT Aman (adaptasi, vetted 2026-12-18)

Sumber dicek 2026-12-18: repo resmi Flowsint
(https://github.com/flowsint/flowsint, Apache-2.0, README + ETHICS),
repo resmi SpiderFoot `smicallef/spiderfoot` (MIT, rilis v4.0),
repo resmi Recon-ng `lanmaster53/recon-ng` (GPL-3.0, v5.1.2) +
review independen Okt–Des 2026 untuk status maintenance.
Parafrase, bukan salinan. **Tidak ada tool yang diinstall atau
dijalankan saat skill ini disimpan, tidak ada target disentuh,
tidak bayar.** Melengkapi `acs-performing-osint-with-spiderfoot`,
`bugbounty-recon-toolkit-index`, `leakix-recon-gratis`, dan
`grayhatwarfare-buckets-recon-gratis` sebagai peta pilih-tool +
guardrail, bukan duplikat teknik.

## Tiga tool, tiga pekerjaan

| Tool | Bentuk | Kekuatan | Batas jujur |
|---|---|---|---|
| **Flowsint** | Web app self-hosted (Docker: FastAPI + Neo4j + Postgres/Redis/Celery), graph visual + enricher | Pivot entitas kelihatan: domain ↔ IP ↔ ASN ↔ org ↔ wallet; data tinggal di mesin sendiri; enricher domain/IP/ASN/website/email/crypto | Early development, test belum lengkap; stack Docker berat; enricher = query ke layanan pihak ketiga (egress IP kita terlihat); versi V2/enrichment berbayar = skip, pakai Community Apache-2.0 saja |
| **SpiderFoot** | Python, web UI lokal + CLI, 200+ modul pub/sub, correlation rules, export CSV/JSON/GEXF | Sweep paling lebar dari satu seed: DNS, cert transparency, search engine, threat intel, bucket, crawl, port scan | Rilis terakhir v4.0 (Apr 2022), commit melambat; modul bisa basi; **web UI tanpa auth** — bind 127.0.0.1 saja; paket `spiderfoot` di PyPI bukan resmi (placeholder terkarantina) — jangan install dari PyPI; SpiderFoot HX komersial = skip |
| **Recon-ng** | Console Python gaya Metasploit, workspace per target (SQLite), modul dari marketplace, `recon-cli`/`recon-web` | Rantai terstruktur dan bisa diulang: domains → hosts → IPs/contacts; workspace memisahkan engagement; enak di-script | Framework datang **tanpa modul**; modul marketplace = kode pihak ketiga yang dieksekusi, dependensinya tidak diinstall otomatis; banyak modul tua/scraping bisa diam-diam kosong; analytics per load modul kecuali `--no-analytics` |

Aturan pilih cepat:

- Butuh **melihat hubungan** antar aset / presentasi graph → Flowsint.
- Butuh **sweep lebar sekali jalan** dari domain in-scope → SpiderFoot
  mode pasif dengan daftar modul eksplisit.
- Butuh **rantai berulang yang tercatat** per program → Recon-ng
  workspace, modul dipasang satu-satu setelah divet.
- Target kecil / program manual-only ketat → **tidak usah ketiganya**;
  recon manual + skill recon yang sudah ada lebih aman dan cepat.

## Guardrail keras (berlaku ketiganya)

1. **Scope tertulis dulu.** Seed hanya domain/IP/ASN yang eksplisit
   in-scope program bounty yang sedang dikerjakan. Hasil pivot yang
   keluar scope = catat sebagai observasi, jangan di-enrich/disentuh
   lebih jauh. Aset saudara (ASN/org sama) bukan otomatis in-scope.
2. **Manual-only default.** Ketiganya adalah automation. Jalankan
   hanya kalau aturan program mengizinkan automated recon/scanning,
   volume rendah, rate limit program menang. Program diam soal
   automation = anggap tidak diizinkan, pakai sebagai referensi
   daftar sumber saja lalu query manual satu-satu.
3. **Pasif dulu, aktif hampir tidak pernah.** Modul/enricher aktif
   (port scan, web crawl, DNS brute-force, subdomain brute,
   screenshot, vulnerability scan) hanya kalau program eksplisit
   mengizinkan dan asetnya in-scope. Default matikan.
4. **Orang bukan target.** Dilarang seed email/telepon/nama/username
   orang buat doxxing/profiling. Modul breach, account-finder,
   Maigret/Sherlock, phone/email-to-breaches = reference-only untuk
   bounty kita; pengecualian hanya akun/email milik user sendiri
   untuk cek exposure sendiri. Kredensial bocor yang muncul tidak
   boleh dipakai login, divalidasi, atau disimpan plaintext.
5. **API key = kredensial.** Hanya Secure Vault, jangan di
   chat/file/log/repo. Free-tier saja (free-only); modul yang butuh
   key berbayar = lewati. Ingat query ke pihak ketiga membocorkan
   seed target + IP kita ke layanan itu — pilih sumber yang perlu.
6. **UI lokal saja.** SpiderFoot UI tanpa auth, Flowsint register
   terbuka di instance sendiri, Recon-web — semua bind
   127.0.0.1, jangan expose ke LAN/internet. Flowsint: ganti
   secret `.env` (`AUTH_SECRET`, `MASTER_VAULT_KEY_V1`,
   `NEO4J_PASSWORD`) dari default, pin versi, jangan pakai
   `latest` membabi buta.
7. **Kode pihak ketiga = vet dulu.** Modul marketplace Recon-ng,
   enricher komunitas Flowsint, modul SpiderFoot non-resmi adalah
   kode yang jalan di mesin kita: baca sumbernya, cek lisensi/
   red flag (exfiltrasi, remote code, kredensial), jangan
   `marketplace install all`, jangan `curl|bash`, jangan install
   dari sumber tak resmi.
8. **Output = lead Rp0.** Graph/modul/correlation flag bukan
   finding. Severity hanya dari dampak backend yang terbukti
   manual dengan akun sendiri, stop di bukti pertama, draft
   laporan ditunjukin user dulu sebelum kirim.

## Workflow aman per target bounty

1. **Bekukan scope:** domain, wildcard, IP range, ASN, exclusions,
   aturan automation/rate limit program. Tulis di file probing.
2. **Pilih satu tool** sesuai tabel; jangan jalankan ketiganya
   sekaligus ke target yang sama (volume + duplikasi).
3. **Susun daftar modul/enricher eksplisit pasif** sebelum jalan,
   contoh kelas yang umumnya pasif: cert transparency (crt.sh),
   passive DNS, WHOIS/RDAP, ASN/CIDR mapping, search-engine dork
   metadata, threat-intel lookup. Kelas yang dimatikan default:
   port scan, crawl, brute-force, breach, account finder,
   bucket enumeration aktif, vuln scan.
   - SpiderFoot: mode `passive` + `-m` daftar modul eksplisit,
     bukan `all`/`investigate` membabi buta.
   - Recon-ng: workspace baru per program, `marketplace info`
     dulu (dependensi + key), install modul yang perlu saja,
     jalankan dengan `--no-analytics`.
   - Flowsint: satu graph per program, enricher dijalankan
     manual per node in-scope, bukan expand-all rekursif.
4. **Triage hasil:** buang host bukan milik target (shared
   hosting/CDN tetangga), tandai tanggal sumber (data basi =
   lead mati), cek duplikat disclosed report.
5. **Verifikasi manual minimal** hanya aset in-scope dan hanya
   kalau program mengizinkan: satu request benign, stop bukti
   pertama, redaksi secret/PII. Di luar scope = berhenti di catatan.
6. **Catat** di file probing program: tool + versi, seed, daftar
   modul persis, tanggal, hasil ringkas, lead dibuang + alasan.
   Nol hasil dicatat nol. Hapus workspace/graph berisi data
   target setelah program selesai bila tidak lagi dibutuhkan.

## Anti-pattern (jangan)

- Scan `all` SpiderFoot / expand-all Flowsint / `install all`
  Recon-ng ke target bounty.
- Seed email/nama/telepon orang, hunt breach/account orang.
- Expose UI SpiderFoot/Flowsint/Recon-web ke jaringan.
- Install SpiderFoot dari PyPI, bayar HX / Flowsint enrichment /
  API key berbayar.
- Anggap node graph / correlation flag sebagai finding critical.
- Simpan API key di `.env` yang ikut ter-commit atau di chat.
- Jalankan modul marketplace tanpa membaca kodenya.
