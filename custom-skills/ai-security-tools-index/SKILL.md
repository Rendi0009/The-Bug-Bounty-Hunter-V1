---
name: ai-security-tools-index
description: Indeks 20 tool keamanan AI dalam 5 level (aihacktools.beacon.host, kurasi MAX/beacon) — model lokal, recon/code review, AI di proxy web/API, agen otonom, dan red-team/guardrail model. Use saat memilih tool AI untuk pekerjaan keamanan tertentu dan menilai risiko datanya (lokal vs cloud, pasif vs aktif, berbayar vs gratis). Bukan izin menjalankan agen/scanner ke target; manual-only kecuali program eksplisit izinkan, agen ofensif reference-only, severity hanya dari bukti backend.
---

# AI Security Tools — Indeks 5 Level (adaptasi, vetted 2026-12-18)

Sumber dicek 2026-12-18: https://aihacktools.beacon.host/
(kurasi MAX di beacon.host, seri yang sama dengan
aibugbounty/hackpath/grayhat/bugbounty.beacon). Klaim situs:
20 tools, 5 levels, dipilih per pekerjaan ("tell it the job,
get the shortlist"). Parafrase, bukan salinan. Tidak ada tool
diinstall/dijalankan, tidak ada target disentuh, tidak bayar
saat skill disimpan. Situs ini **bukan program bounty** —
tidak ada reward/scope/submit. Melengkapi
`ai-bug-bounty-workflow` (urutan kerja hunt),
`ai-jailbreak-tools-index` (peta tool jailbreak/defense LLM),
dan `ai-bounty-no-slop`; nilai tambahnya peta pilih-tool
bertingkat dari model lokal sampai guardrail.

Prinsip inti situs, sejalan aturan user: scope tertulis
dulu, agen yang menjalankan perintah masuk sandbox/VM dengan
approval, dan AI hanya menemukan kandidat — setiap temuan
direproduksi manual sebelum masuk laporan.

## Level 1 — Model lokal (fondasi privasi)

Model di mesin sendiri tidak mengirim catatan/target/data
klien ke server orang lain; tool level di atasnya bisa
disambungkan ke sini.

- **Ollama** — jalankan model terbuka (Qwen, DeepSeek,
  gpt-oss, Gemma, dll.) lokal + API lokal untuk tool lain.
  Bukan tool keamanan sendiri; ini mesinnya.
- **LM Studio** — aplikasi desktop GUI untuk unduh/chat/
  serve model lokal, server kompatibel OpenAI. Aplikasi
  closed-source, modelnya terbuka.
- **WhiteRabbitNeo** — keluarga model yang dituning untuk
  kerja keamanan ofensif/defensif (jelaskan vuln, review
  script, bahas attack path). Model, bukan agen: tidak
  menjalankan tool atau menyentuh target sendiri.
- **ShellGPT** (TheR1D) — AI di terminal: bahasa biasa jadi
  perintah shell, jelaskan output, sesi chat, bisa diarahkan
  ke model lokal. Ia menyarankan perintah; manusia tetap
  membaca sebelum Enter — jangan auto-execute.

Checklist level ini: bisa jalan offline, tahu model apa yang
dipakai dan kenapa, data klien tidak masuk chatbot cloud.

## Level 2 — Recon & code review (AI menunjuk, manusia verifikasi)

AI paling berguna di bagian lebar yang membosankan: memilah
endpoint, menulis template, membaca codebase besar, merangkum
yang layak dilihat manusia.

- **Nuclei (AI templates)** (ProjectDiscovery) — scanner
  berbasis template; flag `-ai` membuat dan menjalankan
  template dari prompt bahasa biasa. Fitur AI-nya memakai
  cloud ProjectDiscovery (free tier); scan Nuclei biasa tidak
  membutuhkannya. Baca template hasil generate sebelum jalan;
  scanner aktif hanya bila program mengizinkan.
- **Robin** (apurvsinghgautam) — pembantu OSINT dark-web:
  LLM mempertajam query, memfilter hasil search engine
  dark-web, menulis ringkasan investigasi. Butuh Tor dan
  mengirim query ke LLM yang dikonfigurasi. Untuk kita:
  hanya metadata impersonasi brand in-scope, jangan buka/
  unduh/transaksi di layanan gelap.
- **ReconAIzer** (hisxo) — ekstensi Burp yang mengirim
  request/response ke GPT untuk saran endpoint, parameter,
  URL, subdomain. Proyek lama (terakhir update 2023), memakai
  OpenAI API — trafik yang dikirim keluar mesin, strip
  cookie/token/data customer dulu.
- **Vulnhuntr** (Protect AI) — analisis statis berbantuan
  LLM yang mengikuti call chain di codebase untuk bug yang
  bisa dieksploitasi jarak jauh. Hanya codebase Python.

Checklist: hanya scan aset sendiri/izin tertulis, verifikasi
manual tiap temuan AI sebelum lapor, tahu data/prompt recon
dikirim ke mana.

## Level 3 — Web & API testing (AI di dalam proxy)

Di sini AI bergerak dari membaca ke melakukan. Arahkan ke
staging/lab, tidak pernah production target bounty.

- **Burp AI** (PortSwigger) — fitur AI bawaan Burp Suite
  Professional. **Berbayar** (bagian Burp Pro, bukan
  Community) — skip free-only.
- **BurpGPT** (aress31) — ekstensi Burp: passive scan
  bertenaga GPT + prompt kustom atas trafik tertangkap.
  Proyek lama (2024), analisis pasif saja; tetap kirim trafik
  ke API eksternal, strip rahasia dulu.
- **Strix** — agen pentest AI otonom yang menjalankan app,
  mencari vuln, memvalidasi dengan PoC nyata, bisa hook CI.
  Butuh LLM API key; bukan pengganti tes manusia berscope.
  Untuk kita reference-only di target bounty/production.
- **Shannon** (Keygraph) — AI pentester white-box web/API:
  membaca source lalu mengeksekusi exploit nyata ke app yang
  jalan; tanpa exploit tidak ada laporan. Butuh akses source;
  dokumennya sendiri bilang jangan pernah lawan production.
  Reference-only di luar lab/staging berizin.

Checklist: staging/lab bukan production, scope tertulis
sebelum tes aktif, PoC dan perbaikan disimpan bersama di
laporan.

## Level 4 — Agen otonom (perlakukan seperti junior hari pertama)

Agen merangkai recon, eksploitasi, dan pelaporan dengan
sedikit pegangan. Sandbox, scope keras, approval, dan baca
semua yang ia lakukan.

- **PentestGPT** (GreyDGL) — framework pentest agentik
  berbantuan LLM dari riset USENIX Security; populer untuk
  CTF/lab. Jaringan nyata tetap butuh manusia memimpin.
- **hackingBuddyGPT** (TU Wien ipa-lab) — framework riset
  agen hacking LLM dalam kode sedikit (mis. privilege
  escalation Linux, web testing). Bahan membangun, bukan
  scanner sekali tekan.
- **PentAGI** (vxcontrol) — sistem multi-agen self-hosted:
  beri target dan tujuan, agen merencanakan, menjalankan
  tool seperti nmap/sqlmap di sandbox Docker, menulis
  laporan. Setup lebih berat (Docker Compose, model keys);
  hanya pengujian berizin.
- **Nebula** (Beryllium Security) — harness keamanan
  berpusat operator: proyek, browser intersepsi, terminal
  Kali, asisten AI dengan approval dan budget, laporan
  terikat bukti. Meja kerja operator, bukan bot
  fire-and-forget.

Checklist: agen di sandbox/VM bukan mesin utama, setiap aksi
butuh scope + langkah approval, review log penuh sebelum
percaya hasil. Untuk kita semua level ini reference-only
terhadap target bounty; praktik hanya lab/CTF/app sendiri.

## Level 5 — Break & guard the AI (red-team modelnya sendiri)

Permukaan serangan terbaru adalah AI di produk sendiri: tool
ini memprobe model/agen untuk prompt injection, jailbreak,
kebocoran data, lalu memasang guardrail di depannya. Level
ini murni defensif.

- **garak** (NVIDIA) — scanner vuln LLM: probe prompt
  injection, jailbreak, kebocoran data, toksisitas,
  halusinasi, lalu lapor yang lolos. Menguji model, bukan
  jaringan/web app.
- **PyRIT** (Microsoft) — Python Risk Identification Tool:
  framework otomasi red-teaming sistem AI generatif dengan
  strategi serangan dan scoring. Framework yang diskrip,
  bukan scan sekali klik.
- **promptfoo** — tes prompt, agen, dan app RAG, dengan
  red-teaming dan scan vuln bawaan dari CLI/CI. Menemukan
  kelemahan; memperbaikinya tetap tugas pemilik.
- **Purple Llama** (Meta) — suite keamanan LLM: filter
  Llama Guard dan Prompt Guard, Code Shield, benchmark
  CyberSecEval. Guard dan benchmark, bukan tool serangan.

Checklist: red-team chatbot/agen sendiri sebelum user,
uji prompt injection dari dokumen dan halaman web bukan
cuma kotak chat, pasang filter input dan output di depan
model. Untuk hunt LLM app bounty: framework eval di akun
sendiri, volume rendah, automation hanya bila program
izinkan; severity dari dampak backend terbukti, bukan model
sekadar roleplay.

## Guardrail lokal (mengikat di atas isi situs)

- **Manual-only default.** Scanner/agen aktif (Nuclei,
  Strix, Shannon, PentestGPT, hackingBuddyGPT, PentAGI,
  garak/PyRIT/promptfoo terhadap layanan orang) hanya jalan
  kalau program target eksplisit mengizinkan automation,
  volume rendah, aset in-scope tertulis; pasif dulu.
- **Agen ofensif reference-only** terhadap target bounty/
  production: Strix, Shannon, PentestGPT, hackingBuddyGPT,
  PentAGI, Nebula. Praktik hanya lab/CTF/staging/app sendiri
  berizin, di sandbox/VM dengan approval dan log direview.
- **Data keluar mesin = keputusan.** Ekstensi/API cloud
  (ReconAIzer, BurpGPT, Nuclei `-ai`, Robin ke LLM eksternal)
  mengirim trafik/query ke pihak ketiga: strip cookie,
  token, password, data customer, secret; utamakan model
  lokal level 1 untuk materi sensitif.
- **Free-only.** Burp AI/Burp Pro berbayar = skip. API key
  model apa pun hanya lewat Secure Vault, tidak pernah di
  chat/file; jangan `curl|sh` installer atau tempel perintah
  situs buta — vet repo resmi dan lisensi dulu sebelum
  install tool mana pun.
- **Dark-web hati-hati.** Robin/Ahmia sejenisnya hanya cek
  metadata impersonasi brand in-scope; jangan buka, unduh,
  atau transaksi di layanan gelap, jangan pakai kredensial
  bocor yang muncul.
- **Output AI = observasi Rp0** sampai dampak backend
  terbukti manual di akun sendiri, stop di bukti pertama;
  label scanner/model saja bukan temuan. Draft laporan
  ditunjukin user dulu sebelum kirim, tanpa mengarang host,
  langkah, severity, atau CVSS.
