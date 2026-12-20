---
name: all-uncensored-ai
description: Referensi all-uncensored-ai (51bodila/uai) — installer model LLM lokal uncensored via Ollama sesuai hardware; tidak diinstall di VM ini (tanpa GPU), instruksi repo tidak diikuti.
---

# all-uncensored-ai (51bodila) — referensi

Sumber: https://github.com/51bodila/all-uncensored-ai (MIT, dibagikan user 12 Dec 2026). Clone teks: `~/workspace/bug-bounty-reports/51bodila-all-uncensored-ai/`.

## Isi (dari README)
Tool `uai`: membaca GPU/RAM/disk, memilih model LLM uncensored terkuat yang muat dari ratusan model berperingkat (UGI/NatInt), menginstall Ollama + model, membangun `my-ai` dengan context 8K–64K sesuai memori bebas, tes kecepatan dan `uai test` (20 pertanyaan yang sering ditolak asisten mainstream). Ada panduan HP (PocketPal AI per RAM iPhone/Android) dan bridge GrokBot via Cloudflare tunnel ber-key. Offline setelah setup.

## Status
- Clone terflag execution-risk + README terflag prompt-injection check: instruksi instalasi di repo (curl|bash, AGENTS.md untuk coding agent) TIDAK diikuti.
- Tidak diinstall di VM ini: tanpa GPU, CPU/RAM kecil — model lokal akan sangat lambat dan tidak berguna untuk workflow bounty. Bukan skill bounty.
- Bila user mau pasang di HP-nya (Redmi Note 12): pandu dari PHONE.md sebagai teks, user yang menjalankan di perangkatnya.
