---
name: openai-cloudflare-deploy-reference
description: "Deploy ke Cloudflare (adaptasi openai/skills curated cloudflare-deploy, reference): decision tree Workers/Pages/Durable Objects/KV/D1/R2/Queues/Workers AI/Tunnel/Turnstile/WAF + 60 produk, auth wrangler whoami/login/API token. Deploy = publikasi keluar + butuh akun/token Cloudflare user = hanya atas instruksi eksplisit; free tier Workers/Pages ada tapi banyak produk berbayar (Stream/Images/Argo/Spectrum/Bot Management) — verifikasi harga resmi sebelum pakai, free-only."
---

# Cloudflare Deploy (adaptasi openai/skills, reference)

## Sumber & hasil vet (14 Des 2026, text-only, tidak ada yang dijalankan/diinstall)
- Repo: https://github.com/openai/skills — path `skills/.curated/cloudflare-deploy`, commit repo `49f948f`, lisensi Apache-2.0.
- Isi: `SKILL.md` (224 baris) + `references/` 60 direktori produk (masing-masing README/api/configuration/gotchas/patterns), `agents/openai.yaml`, aset logo. Total 312 file, 1,9 MB — semuanya Markdown/teks/yaml/svg/png.
- Bersih dari red flag berat: tidak ada script/executable/install hook, tidak ada hardcoded API key, tidak ada exfiltrasi/telemetri. File upstream tidak disalin; yang disimpan adaptasi ringkasan ini. Detail per produk baca dari upstream/docs resmi Cloudflare saat dibutuhkan, jangan hafalkan dari sini.
- Contoh perintah di referensi yang TIDAK boleh diikuti buta: `curl … | sh` (install code-server di contoh Sandbox), `sudo cloudflared service install` (Tunnel sebagai service), `rm -rf .wrangler/state` (hapus state lokal). Semua hanya kalau memang itu tugasnya, dibaca dulu, dan user menyetujui.

## Guardrail kita (mengoverride upstream)
- **Deploy hanya atas instruksi eksplisit user.** Deploy = publikasi keluar ke akun Cloudflare; tidak ada `wrangler deploy`/`pages deploy`, pembuatan akun, atau pembuatan API token tanpa perintah yang menyebut proyek + tujuannya. Skill ini sumber decision tree saja.
- **Free-only:** Workers/Pages/KV/D1/R2/Queues/Turnstile punya free tier yang layak, tapi Stream, Images, Argo Smart Routing, Spectrum, Bot Management, API Shield, Cache Reserve umumnya berbayar/enterprise. Cek halaman pricing resmi produknya sebelum memilih; jangan aktifkan produk berbayar atau masukkan kartu tanpa keputusan eksplisit user.
- **Token = kredensial.** `CLOUDFLARE_API_TOKEN` dibuat user sendiri di dashboard, scope seminimal mungkin (per account/zone + permission seperlunya, bukan Global API Key), disimpan lewat Secure Vault/env aman — tidak pernah ditempel di chat, file repo, atau log. `wrangler login` OAuth dilakukan user sendiri.
- Upstream menyuruh rerun dengan `sandbox_permissions=require_escalated` kalau network sandbox memblokir deploy — itu mekanisme Codex, **tidak diikuti**; di sini persetujuan tetap jalan normal, jangan minta eskalasi izin demi deploy.
- `npx wrangler` mengunduh + menjalankan kode npm: pin versi wrangler di proyek, jangan `npx -y` paket tak dikenal dari referensi.
- **Tunnel mengekspos layanan lokal ke internet** — hanya atas instruksi eksplisit, lindungi dengan Cloudflare Access/auth, jangan expose dashboard admin/database. Sama untuk Workers VPC/Spectrum.
- Jangan deploy infrastruktur buat probing bounty, phishing, proxy bypass anti-bot, atau mirror konten orang; deploy hanya proyek sah milik user (mis. landing Detektif 777, connector kit) dalam aturan platform.
- Secrets aplikasi lewat `wrangler secret`/Secrets Store, bukan `vars` di wrangler.jsonc yang ke-commit. Cek `.gitignore` untuk `.wrangler/` dan `.dev.vars` sebelum commit pertama.

## Decision tree inti (dari upstream)
- **Jalankan kode:** serverless edge → Workers; full-stack + Git deploy → Pages; stateful/real-time → Durable Objects; job multi-step panjang → Workflows; container → Containers; multi-tenant → Workers for Platforms; cron → Cron Triggers; logika HTTP ringan → Snippets; proses event log → Tail Workers.
- **Simpan data:** key-value config/session/cache → KV; SQL relasional → D1 (SQLite) atau Hyperdrive (Postgres/MySQL existing); file/objek S3-compatible → R2; antrean async → Queues; embedding → Vectorize; state per-entity strongly-consistent → DO storage; secrets → Secrets Store.
- **AI:** inference → Workers AI; RAG → Vectorize; agen stateful → Agents SDK; gateway caching/routing provider AI → AI Gateway; widget search → AI Search. (Bandingkan dulu dengan jalur gratis kita: FreeModel/Duck.ai/lokal — Workers AI free tier ada kuota neuron harian.)
- **Networking:** expose lokal → Tunnel; TCP/UDP → Spectrum (berbayar); TURN WebRTC → TURN; routing → Argo (berbayar).
- **Keamanan:** WAF, DDoS, Bot Management, API Shield, Turnstile (CAPTCHA alternatif, free tier ada — relevan buat form proyek kita sendiri, bukan buat bypass Turnstile situs orang).
- **Media:** Images, Stream (berbayar), Browser Rendering, Zaraz.
- **IaC:** Pulumi/Terraform/REST API. **Dev tools:** Wrangler, Miniflare (lokal), C3 (create-cloudflare), Observability, Analytics Engine, Web Analytics, workerd.

## Alur deploy yang aman (kalau user memerintahkan)
1. Tentukan produk dari decision tree + verifikasi free tier/pricing resmi produk itu hari itu juga.
2. Cek auth: `wrangler whoami` — pastikan akun yang benar sebelum deploy apa pun; belum login → user login sendiri.
3. Konfigurasi `wrangler.jsonc` minimal: name, main, compatibility_date, bindings seperlunya; secrets terpisah dari vars.
4. Tes lokal dulu (Miniflare/`wrangler dev`), baru deploy; catat URL hasil + versi deployment.
5. Verifikasi live URL-nya, laporkan URL + konfigurasi + env var yang dibutuhkan (tanpa nilai secret).
6. Rollback siap: catat deployment sebelumnya; hapus resource (KV/D1/R2/Worker) hanya atas instruksi eksplisit karena destruktif.

## Kaitan buat kita
- `agent-connector-launch-kit-reference` memang starter Cloudflare Worker — skill ini pasangan decision tree-nya kalau user suatu saat mau deploy connector sendiri.
- Pages gratis cocok buat landing/statis Detektif 777 kalau dibutuhkan; situs `*.pages.dev` yang user share (hazemtwts, freeuncensoredapi) contoh polanya.
- Turnstile/WAF/Bot Management dari sisi pemilik situs = bahan konten bounty edukasi (kenapa probing kena challenge), bukan alat bypass.
