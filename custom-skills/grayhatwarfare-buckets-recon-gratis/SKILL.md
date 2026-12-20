---
name: grayhatwarfare-buckets-recon-gratis
description: GrayhatWarfare Public Buckets free recon lead untuk bug bounty — cari bucket cloud publik yang terkait brand/aset in-scope program lain, nilai metadata saja, verifikasi kepemilikan dan dampak tanpa download file orang. Bukan program bounty yang membayar, jangan bayar Premium/credits, jangan buka/unduh isi bucket siapa pun. Use saat recon target bounty dan mau cek apakah storage publik mereka terindeks (S3/Azure/GCP/Spaces/OSS), sebagai lead bukan finding.
---

# GrayhatWarfare Buckets Recon Gratis (adaptasi, vetted 2026-12-18)

Sumber dicek 2026-12-18: grayhat.beacon.host (halaman kurasi
MAX, gerbang follow/subscribe/join — jangan kerjakan tugas
sosialnya, situs resminya bisa diakses langsung), lalu sumber
resmi grayhatwarfare.com/packages, /terms, dan
buckets.grayhatwarfare.com/docs/api/v2. Parafrase, bukan salinan.
Tidak ada akun dibuat, tidak bayar, tidak ada API key dipakai,
tidak ada bucket/file orang dibuka atau diunduh saat skill ini
disimpan.

## Apa ini, apa bukan

- Search engine bucket cloud yang publicly accessible (Amazon
  S3, Azure Blob, Google Cloud Storage, DigitalOcean Spaces,
  Alibaba OSS) beserta indeks file di dalamnya. Perusahaan yang
  sama juga mengindeks short link terekspos dan file repo Git
  publik — skill ini fokus Buckets.
- Gunanya buat kita: lead recon — apakah brand target bounty
  punya bucket publik terindeks yang mungkin berisi file yang
  tidak seharusnya publik.
- **Bukan program bounty yang membayar.** Tidak ada reward,
  scope, atau jalur submit di GrayhatWarfare. Report hanya lewat
  program target.
- Bucket publik **bukan otomatis vulnerability**: banyak bucket
  memang sengaja publik (aset web, download, media). Listing
  terindeks saja = observasi Rp0. Finding butuh bukti: bucket
  terbukti milik target in-scope, isinya terbukti sensitif/
  tidak dimaksudkan publik, dan masih terekspos saat diverifikasi
  — tanpa mengunduh isinya.

## Tier gratis (free-only, jangan bayar)

- Tanpa akun: search bisa, coverage file ±2,9 miliar, listing
  hasil/file/bucket dibatasi (500 hasil, 1.000 bucket), tanpa
  API, tanpa filter ekstensi.
- Registered gratis: coverage sama ±2,9 miliar, listing naik
  (2.000 hasil/bucket), API access dengan token akun, 5 saved
  searches, 5 filter ekstensi, 5 excluded buckets. Shortener
  dan Git juga dapat jatah gratis terbatas (Git hanya file
  termodifikasi sampai Mar 2019).
- Berbayar (jangan beli): Premium/Enterprise membuka indeks
  penuh ±19,5 miliar file, listing unlimited, full filename
  matching, sorting/filter bucket+domain, bucket GCP, export
  jutaan baris, regex, credits/addon. Coverage gratis yang
  lebih kecil artinya hasil nol di tier gratis **bukan bukti**
  target tidak punya bucket terekspos — catat sebagai
  keterbatasan, jangan dipaksa jadi kesimpulan bersih total.
- API v2: `GET /api/v2/files`, `/api/v2/buckets`, `/api/v2/stats`
  di buckets.grayhatwarfare.com. Auth wajib API key akun
  registered; kirim lewat header `Authorization: Bearer`,
  **jangan** query `access_token` (bocor ke log/history).
  Parameter GET harus URL-encoded. Limit per halaman maks
  1.000; bucket/file ID bisa berubah tiap update indeks —
  cari ulang by name, jangan simpan ID sebagai identitas tetap.
- API key = kredensial: hanya Secure Vault, jangan pernah di
  chat/file/log/commit.

## Guardrail keras (terms + aturan kita)

Terms GrayhatWarfare: pakai hanya untuk tujuan yang diizinkan
terms dan hukum; jangan akses di luar interface yang disediakan
(API resmi = interface yang disediakan, scraping web UI bukan);
jangan ganggu layanan; jangan reproduksi/jual ulang layanan
atau kontennya. Halaman beacon sendiri mengingatkan: hanya
search dan akses data yang memang berwenang diuji.

- Query **hanya** nama brand/domain/bucket yang eksplisit
  in-scope di program bounty lain yang sedang dikerjakan.
  Dilarang hunt korban acak per ekstensi/keyword sensitif
  (mis. cari `.env`, `backup.sql`, `password` global tanpa
  target in-scope = jangan).
- **Metadata saja.** Nama bucket, jumlah file, nama/path file,
  ukuran, tanggal modifikasi dari hasil indeks cukup untuk
  triage. Jangan buka, preview, atau download file siapa pun —
  termasuk yang kelihatan sensitif. Jangan pakai kredensial/
  token/key yang mungkin ada di dalamnya. Jangan list isi
  bucket langsung ke provider di luar yang program izinkan.
- Verifikasi kepemilikan sebelum menyentuh apa pun: nama bucket
  mirip brand bukan bukti milik target (squatting, vendor,
  customer, aset lama bisa beda pemilik). Cocokkan dengan
  referensi di situs/app resmi target, sertifikat, atau
  dokumentasi mereka. Tidak terbukti milik target = lead mati.
- Verifikasi eksposur hanya kalau program target mengizinkan
  dan bucket-nya in-scope: request benign manual seminimal
  mungkin membuktikan status publik (mis. listing ditolak/
  diterima) tanpa mengambil isi file. Stop di bukti pertama,
  redaksi semua secret/PII, jangan enumerate file.
- Manual, volume rendah. Automation/API hanya kalau program
  target mengizinkan automation; hormati limit tier gratis,
  jangan bikin banyak akun buat mengakali limit.
- Report hanya lewat program target, draft ditunjukin user
  dulu dalam format user. Jangan publish nama bucket/file
  sensitif target ke mana pun di luar laporan.

## Query yang berguna (dalam scope saja)

Web UI dan API v2 `/files` menerima antara lain:

| Parameter | Isi |
|---|---|
| `keywords` | kata kunci nama file; `-stopword` untuk exclude |
| `buckets` / `bucket` | ID atau URL bucket tertentu (comma-separated) |
| `full-path` | keyword dicocokkan ke seluruh path, bukan nama file saja |
| `extensions` / `stopextensions` | filter ekstensi, mis. `pdf,docx` |
| `types` | `aws`, `azure`, `dos`, `gcp`, `ali` |
| `excluded-buckets` | bucket yang dikecualikan |
| `last-modified-from/to`, `size-from/to` | rentang tanggal/ukuran |
| `order` + `direction` | sort `size` / `last_modified` |
| `limit` + `start` | paging, maks 1.000 per halaman |

`/buckets` menerima `keywords` (nama bucket), `type`, sort
`fileCount`/`bucketName`. Regex (`regexp=1`) dan full filename
matching adalah fitur berbayar — jangan andalkan di tier gratis.

Pola query sempit per target (ganti placeholder, jangan query
placeholder-nya):

- Bucket by name: keywords `<brand>` lalu varian resmi target
  (`<brand>-prod`, `<brand>-assets`, nama produk in-scope).
- File di bucket yang sudah terbukti milik target: `buckets=
  <url-bucket>` + ekstensi yang relevan dengan konteks target,
  nilai nama/path/tanggalnya saja.
- Keyword brand + `full-path` untuk menemukan bucket lain yang
  memuat path brand — hasil dari bucket pihak ketiga tetap
  harus dibuktikan kepemilikannya, mayoritas akan gugur di sini.

## Workflow per target bounty

1. **Scope dulu.** Baca scope + exclusions; catat brand, domain,
   produk, dan apakah cloud storage termasuk aset yang boleh
   diuji. Program yang melarang pengujian storage pihak ketiga
   = berhenti, cukup catat lead tanpa verifikasi aktif.
2. **Query sempit** nama brand/produk in-scope di Buckets.
   Catat query persis, tanggal, tier yang dipakai, jumlah hasil.
3. **Triage metadata:** nama bucket, provider, jumlah file,
   contoh nama/path file, tanggal modifikasi. Buang yang jelas
   aset publik by-design (CDN media, download publik, static
   site) dan yang tidak terkait target.
4. **Buktikan kepemilikan** dari referensi resmi target sebelum
   langkah berikutnya. Ragu = gugur, catat alasannya.
5. **Nilai sensitivitas dari metadata saja:** nama/path yang
   mengindikasikan backup, dump, konfigurasi, data pengguna,
   dokumen internal. Indikasi nama bukan bukti isi — jangan
   buka file untuk "memastikan".
6. **Cek duplikat:** disclosed report program soal bucket yang
   sama; indeks lama bisa berarti sudah lama diketahui/fixed.
7. **Verifikasi minimal in-scope** bila diizinkan program:
   buktikan bucket masih publik dengan request benign tanpa
   mengambil isi. Sudah privat/403/404 = lead mati, catat.
8. **Nilai dampak jujur:** milik target + masih publik + indikasi
   isi sensitif yang kuat = layak draft dengan severity dari
   dampak terbukti, bukan dari jumlah file. Selain itu
   observasi, Rp0, dicatat sebagai nol.

## Anti-pattern (jangan)

- Bayar Premium/Enterprise/credits demi indeks penuh.
- Kerjakan gerbang sosial halaman beacon (follow/subscribe/
  join) demi link yang sebenarnya publik.
- Download/preview file bucket orang, pakai isi/kredensialnya.
- Query keyword sensitif global buat cari korban di luar program.
- Anggap bucket bernama mirip brand pasti milik target.
- Lapor "bucket publik" mentah sebagai critical tanpa bukti
  kepemilikan + sensitivitas + masih terekspos.
- Simpan API key di file/chat; kirim token lewat query string.
- Scraping web UI atau multi-akun buat mengakali limit gratis.
