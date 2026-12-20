---
name: webapp-testing-playwright
description: Webapp testing Playwright — uji aplikasi web lokal (server lifecycle, reconnaissance-then-action, screenshot, console log). Parafrase anthropics/skills webapp-testing (Apache-2.0), vetted 2026-12-18. Pasangan openai-playwright-reference.
---

# Webapp Testing — lokal saja, recon dulu baru aksi

Sumber pola: anthropics/skills `skills/webapp-testing`, Apache-2.0. Script helper upstream tidak dijalankan/disalin; pola alurnya yang diambil.

## Pohon keputusan
- HTML statis → baca file, identifikasi selector, tulis script Playwright.
- Dinamis, server belum jalan → helper pengelola lifecycle server (satu/lebih server: backend+frontend) membungkus script uji; script isinya logika Playwright saja.
- Server sudah jalan → **reconnaissance-then-action**: navigasi → tunggu `networkidle` → screenshot/inspeksi DOM → identifikasi selector dari keadaan ter-render → baru aksi.

## Aturan main
- Script helper diperlakukan black-box: `--help` dulu, jangan baca source-nya kecuali kustomisasi benar-benar perlu.
- Chromium headless, `sync_playwright()`, selalu tutup browser. Tunggu networkidle sebelum inspeksi DOM dinamis — jebakan paling umum.
- Selector deskriptif: `text=`, `role=`, CSS, id. Tunggu selector eksplisit, bukan sleep buta.
- Tangkap console log + screenshot full-page buat bukti; laporkan yang teramati, bukan asumsi.

## Guardrail kita (penting)
- Hanya aplikasi **lokal/milik sendiri** (localhost, build kita, Space kita). Bukan alat probing bounty: bounty tetap manual sesuai aturan program, tanpa scanning/brute-force/rate-limit bypass.
- Situs login pihak ketiga tetap lewat browser live Muse + Secure Vault, bukan Playwright lokal dengan kredensial tempel.
- Install Playwright/browser hanya di workspace proyek atas izin user (download besar).
