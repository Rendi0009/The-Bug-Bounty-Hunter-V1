---
name: hunterx-recon
description: Recon modular dengan HunterX (ReconHive) — subdomain, DNS, HTTP fingerprint, crawling, analisis JS, parameter, directory, port, TLS, takeover — dengan guardrail manual-only dan cek aturan program sebelum scan aktif.
---

# HunterX Recon (ReconHive)

Sumber: https://github.com/ReconHive/hunterx (v0.3.2 saat divetting 12 Dec 2026). Clone teks: `~/workspace/bug-bounty-reports/reconhive-hunterx/`, catatan vetting: `reconhive-hunterx-NOTE.md`. User menyetujui penyimpanan sebagai skill 12 Dec 2026.

## Vetting (12 Dec 2026)
- Dependensi wajar: typer, rich, dnspython, httpx, h2, beautifulsoup4, lxml. Python >=3.13.
- Tidak ada telemetri/eksfiltrasi: URL eksternal hanya sumber recon pasif standar (crt.sh, certspotter, hackertarget, bufferover, AlienVault OTX, rapiddns, urlscan, api.github.com).
- `eval(`/`exec(`/`subprocess.` hanya string pola deteksi di modul patchdiff, bukan eksekusi. Socket hanya di modul ports/TLS (sesuai fungsi). Scanner JS mencari pola secret (termasuk token Telegram) di JS target — temuan secret TIDAK boleh dipakai/dipakai login; laporkan sebagai temuan saja sesuai aturan program.
- Belum diinstall/dijalankan di VM ini. Install hanya bila dibutuhkan untuk target tertentu yang aturannya mengizinkan, dan laporkan dulu ke user.

## Kemampuan
Workspace bersama antar plugin + dependency resolution: hasil satu modul dipakai modul berikutnya.
Modul: `dns`, `subdomain` (pasif via sumber di atas), `http` (fingerprint/probe), `crawler`, `javascript` (kumpul + analisis + pola secret), `params` (ekstraksi parameter), `directory` (enumerasi path), `ports` (port scan + banner), `tls` (inspeksi sertifikat), `takeover` (cek subdomain takeover), `patchdiff`, `report`, screenshots.
CLI: `hunterx scan`, `hunterx modules`, `hunterx version` (typer/rich).

## Guardrail wajib (mengikat di atas skill ini)
1. **Manual-only di target bounty.** HunterX adalah scanner aktif untuk modul `directory`, `ports`, `crawler`, dan probing `http`. Jalankan hanya bila aturan program target secara eksplisit mengizinkan automated scanning, dan hanya pada scope tertulis program itu. Bila aturan melarang scanner (mis. LinkGenetic, Digiteal), jangan jalankan modul aktif sama sekali.
2. Modul pasif (`subdomain` dari sumber publik, `dns`, `tls`) tetap hanya untuk domain dalam scope.
3. Jangan arahkan ke cloud metadata/IMDS, alamat private/internal, atau host di luar scope. Jangan rate-limit bypass/IP rotation. Volume rendah, satu target sekali jalan.
4. Temuan secret/kredensial dari analisis JS: jangan dipakai, jangan diuji login, jangan diunduh massal; catat lokasi + jenisnya untuk laporan.
5. Severity hanya dari bukti eksekusi/dampak terverifikasi backend, bukan dari output scanner. Output HunterX adalah bahan recon, bukan temuan.
6. Jangan masukkan token/API key user ke konfigurasi HunterX tanpa persetujuan eksplisit per kasus.
