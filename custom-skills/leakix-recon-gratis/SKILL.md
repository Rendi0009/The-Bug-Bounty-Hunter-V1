---
name: leakix-recon-gratis
description: LeakIX free recon lead untuk bug bounty — query exposed service/misconfig hanya domain/IP yang in-scope program lain, verifikasi manual minimal, stop bukti pertama. Bukan program bounty yang membayar, jangan bayar paketnya, jangan pakai/download data bocor orang. Use saat recon target bounty dan mau cek exposure terindeks (git config, .env, DB terbuka, admin panel) sebagai lead, bukan sebagai finding.
---

# LeakIX Recon Gratis (adaptasi, vetted 2026-12-18)

Sumber resmi dicek 2026-12-18: leakix.net/researchers, /about,
/terms-and-conditions, docs.leakix.net/docs/query/dorks + /fields.
Parafrase, bukan salinan. Tidak ada script/MCP yang diinstall atau
dijalankan, tidak ada akun dibuat saat skill ini disimpan, tidak ada
data bocor yang diakses. LeakIX MCP/API client pihak ketiga =
reference-only sampai divet terpisah (API key = kredensial, simpan
hanya di Secure Vault, jangan pernah di chat/file/log).

## Apa ini, apa bukan

- Search engine exposed service / misconfiguration / leak, mirip
  Shodan tapi fokus leak. Gunanya buat kita: lead recon target
  bounty yang sedang di-hunt.
- **Bukan program bounty yang membayar.** Nama paket berbayarnya
  "Bounty Hunter" bukan janji reward. Researcher sponsoring untuk
  volunteer juga bukan bounty per laporan. Jangan hunt demi LeakIX.
- Listing LeakIX saja **bukan finding**: datanya bisa basi (grace
  period), sudah diperbaiki, atau duplikat. Severity label LeakIX
  bukan severity kita — severity hanya dari bukti eksekusi backend
  yang kita verifikasi sendiri, dalam scope, akun/aset sendiri
  sejauh program mengizinkan.

## Tier gratis (free-only, jangan bayar)

- Tanpa login: hasil terbatas, hanya terlihat 1 minggu setelah
  grace period lewat.
- Registered gratis: maks 3.000 request/bulan, hasil tidak
  dibatasi ke belakang, bisa bikin responsible-disclosure report
  dari event terindeks, grace period tetap berlaku.
- Grace period: event disembunyikan dari user tak tepercaya
  30 hari; trusted researcher + hosting/CERT (kalau kritis)
  dapat akses duluan; setelah 30 hari jadi publik untuk
  registered user. Artinya lead gratis selalu telat — rawan basi
  dan duplikat, perlakukan sebagai petunjuk arah, bukan bukti.
- Trusted user gratis: kuota penuh, kecuali akademik / hosting
  provider / CSIRT-CERT. Jangan ngemis/daftar palsu.
- Berbayar (jangan beli): Bounty Hunter ±€25/bulan (tanpa delay,
  plugin critical/RCE, alert), Enterprise ±€350/bulan (komersial)
  — angka dari pricing page via pihak ketiga Nov–Des 2026,
  verifikasi ulang kalau perlu, tetap tidak dibeli.

## Guardrail keras (terms + aturan kita)

Terms LeakIX: data hanya untuk penyelesaian vulnerability/
exposure; dilarang penetrasi/merusak sistem pihak lain, publish/
distribusi data tanpa izin tertulis, pemakaian eksternal/
komersial tanpa persetujuan tertulis.

- Query **hanya** domain/IP/ASN yang eksplisit in-scope di program
  bounty lain yang sedang dikerjakan. Dilarang hunt korban acak
  per negara/plugin/port (mis. `+plugin:"RedisOpenPlugin"
  +country:"Indonesia"` tanpa target in-scope = jangan).
- Jangan download isi database, .git, .env, file, atau dataset
  siapa pun. Jangan pakai kredensial/token/key yang ditemukan.
  Jangan login ke layanan orang, jangan enumerate key/record DB.
- Verifikasi hanya kalau program target mengizinkan dan asetnya
  in-scope: satu request benign manual, stop di bukti pertama
  (status/header/penanda minimal), redaksi semua secret/PII.
  Di luar scope = cukup catat lead, jangan sentuh targetnya.
- Manual, volume rendah, hormati kuota 3.000/bulan; bukan alat
  mass-scan, bukan rate-limit bypass.
- Report hanya lewat program target (draft ditunjukin user dulu,
  format user), bukan klaim bounty ke LeakIX. Responsible-
  disclosure report dari event LeakIX hanya kalau memang jalur
  yang dipilih user untuk aset tanpa program.

## Sintaks query (YQL)

`+term` = wajib, `-term` = exclude, tanpa operator = opsional,
`field:"exact phrase"`, range `field:>100`. Keyword = case
sensitive persis, text = fuzzy. Field berguna:

| Field | Isi |
|---|---|
| `host` | domain/vhost, tipe dns: `leakix.net` ikut mencakup `*.leakix.net` |
| `ip` | IP atau CIDR |
| `port` | port |
| `plugin` | nama plugin deteksi, mis. `GitConfigHttpPlugin` |
| `leak.severity` / `events.leak.severity` | `critical`, `high`, dst (label mereka) |
| `geoip.country_name` / `country` | negara, case sensitive |
| `ssl.certificate.cn`, `ssl.certificate.issuer_name` | sertifikat |
| `time`, `creation_date` | tanggal indeks / deteksi pertama |
| `network.organization_name` | operator jaringan |
| `http.status` | status HTTP |
| `dataset.*` | metadata dataset — jangan dipakai buat ngintip isi data orang |

Scope search ada dua: `service` (layanan terbuka) dan `leak`
(misconfig/leak terkonfirmasi plugin).

## Workflow per target bounty

1. **Scope dulu.** Baca scope + exclusions program; catat domain,
   wildcard, IP range, ASN yang boleh. Di luar itu berhenti.
2. **Query sempit per aset in-scope**, contoh pola (ganti
   placeholder, jangan query placeholder-nya):
   - `+host:"<domain-in-scope>"` di scope leak lalu service
   - `+host:"<domain-in-scope>" +leak.severity:"critical"`
   - `+host:"<domain-in-scope>" +(plugin:"GitConfigHttpPlugin" plugin:"DotDsStoreOpenPlugin")`
   - `+ip:"<CIDR-in-scope>"` hanya kalau range itu eksplisit scope
   - `+ssl.certificate.cn:"<domain-in-scope>"` buat aset saudara
     yang mungkin belum masuk inventaris subdomain — tetap cek
     kepemilikan/scope sebelum menyentuh apa pun.
3. **Triage lead:** tanggal event (makin tua makin mungkin sudah
   fix/duplikat), plugin, host/port, severity label. Buang yang
   host-nya bukan milik target (shared hosting/CDN tetangga).
4. **Cek duplikat:** disclosed report program + apakah exposure
   yang sama sudah publik lama. Grace 30 hari = orang lain bisa
   sudah lapor duluan.
5. **Verifikasi minimal in-scope** (kalau diizinkan program):
   satu request manual membuktikan backend masih expose penanda
   minimal tanpa mengambil data orang. Sudah 401/403/404/fixed =
   lead mati, catat, jangan dipaksa jadi finding.
6. **Nilai dampak jujur:** exposure terkonfirmasi masih hidup +
   dampak nyata (secret prod terbukti jenisnya tanpa dipakai,
   data sensitif terbukti terekspos tanpa diunduh) baru layak
   draft. Header/banner/plugin label saja = observasi, Rp0.
7. **Catat** di file probing program: query persis, tanggal,
   jumlah hasil, lead yang dibuang + alasan, hasil verifikasi.
   Nol lead pun dicatat sebagai nol, bukan diam.

## Anti-pattern (jangan)

- Bayar Bounty Hunter/Enterprise demi delay hilang.
- Lapor listing LeakIX mentah sebagai critical tanpa verifikasi.
- Download dump/.git/.env, pakai token bocor, masuk DB terbuka.
- Query massal negara/plugin buat cari korban di luar program.
- Anggap host hasil query pasti milik target tanpa cek scope.
- Simpan API key LeakIX di file/chat; install MCP/script
  LeakIX tanpa vetting terpisah.
