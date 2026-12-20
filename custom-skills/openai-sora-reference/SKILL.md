---
name: openai-sora-reference
description: "Sora video generation (adaptasi openai/skills curated sora, reference-only): prompt augmentation terstruktur, create/edit/extend/character/batch via Video API sora-2/sora-2-pro. API BERBAYAR + butuh OPENAI_API_KEY dan akun organization-verified = di luar free-only, jangan jalankan tanpa instruksi eksplisit user. Skill upstream sudah DIHAPUS dari openai/skills 29 Apr 2026 (PR #378) — verifikasi ketersediaan API resmi dulu sebelum pakai."
---

# Sora (adaptasi openai/skills, reference-only)

## Sumber & status upstream
- Repo: https://github.com/openai/skills — path `skills/.curated/sora`
- **Sudah dihapus dari main** 29 Apr 2026 lewat PR #378 "Remove curated Sora skill" (commit `fb7b56d`); URL tree-nya sekarang 404. Yang divet 14 Des 2026 adalah versi terakhir sebelum dihapus, commit `dc48aff` ("Update Sora Skill #273"), lisensi Apache-2.0.
- Isi versi terakhir: `SKILL.md` (178 baris), `scripts/sora.py` (1.274 baris CLI), 8 file `references/` (cli, video-api, prompting, sample-prompts, cinematic-shots, social-ads, troubleshooting, codex-network), `agents/openai.yaml`, aset logo.
- Penghapusan upstream = sinyal wajib cek ulang: sebelum mengandalkan skill ini, verifikasi di dokumentasi resmi OpenAI apakah Video API/Sora masih tersedia, model dan harga terkininya. Jangan kutip parameter di bawah sebagai fakta terkini.

## Hasil vet (text-only, tidak ada yang dijalankan/diinstall)
- Bersih dari red flag berat: tidak ada exfiltrasi, telemetri, curl|bash, hardcoded API key, `subprocess`/`os.system`/`eval`/`exec`.
- `scripts/sora.py` hanya stdlib Python + import lazy SDK resmi `openai` (OpenAI/AsyncOpenAI) saat live call; satu-satunya env yang dibaca `OPENAI_API_KEY` dan hanya dicek keberadaannya (nilai tidak dicetak). Satu-satunya URL hardcoded: halaman platform.openai.com/api-keys di teks bantuan.
- Ada mode `--dry-run` yang mencetak preview request tanpa API call — pola bagus kalau suatu saat dipakai.
- Script upstream TIDAK disalin ke skill ini dan TIDAK dijalankan. Kalau mau dipakai: ambil dari commit `dc48aff`, baca ulang, persetujuan eksplisit user dulu.

## Guardrail kita (mengoverride upstream)
- **Berbayar = reference-only.** Sora Video API ditagih per generasi dan butuh akun organization-verified; di luar free-only. Tidak ada API call, pembuatan akun/key, atau top-up tanpa instruksi eksplisit user yang menyebut biayanya. Jalur video kita tetap render lokal code-drawn (reel-skills/DSRX) + narator gratis.
- API key tidak pernah ditempel di chat/file/log; lewat Secure Vault saja. Upstream sendiri melarang minta key di chat — pertahankan.
- `references/codex-network.md` upstream menyarankan `approval_policy = "never"` + network sandbox dibuka buat mengurangi prompt persetujuan — **ditolak eksplisit**, jangan diikuti. Persetujuan tetap jalan.
- Konten: hanya yang layak penonton di bawah 18, tanpa karakter/musik berhak cipta, tanpa orang asli/public figure, gambar input berwajah manusia ditolak API, character reference hanya subjek non-manusia. Sejalan aturan kita: jangan impersonasi, jangan pakai wajah orang.
- Prompt/teks yang dikirim ke API keluar ke server OpenAI — jangan kirim data pribadi/bounty rahasia.

## Inti metodologi yang disimpan (kepakai buat prompt video apa pun)
Decision tree: klip referensi non-manusia mau dipakai ulang → create-character; video selesai mau lanjut beat berikutnya → extend; mau ubah terarah sambil mempertahankan shot → edit; punya video id → status/poll/download; banyak render sekarang → local queue; banyak render offline → Batch API resmi; selain itu → create (create-and-poll kalau butuh aset jadi sekali jalan).

Prompt augmentation terstruktur (isi hanya baris yang relevan, jangan karang kebutuhan kreatif baru):
```
Use case / Primary request / Scene-background / Subject / Action (satu aksi jelas)
Camera (shot, angle, motion) / Lighting-mood / Color palette (3-5 jangkar warna)
Style-format / Timing-beats / Audio / Text (verbatim) / Dialogue (baris pendek)
Constraints (must keep/must avoid) / Avoid (negative constraints)
```
Aturan: satu aksi utama + satu gerakan kamera per shot; timing pakai hitungan/beat; teks di layar pendek + kamera locked-off; edit = sebutkan invariant eksplisit ("same shot, change only X"); character disebut namanya verbatim di prompt (ID saja tidak cukup); iterasi satu perubahan terarah per putaran; prompt pendek = lebih kreatif, panjang = lebih terkontrol. Template ini nyambung dengan muse-video-prompt-skill dan bisa dipakai buat naskah/shot list Detektif 777 walau render-nya lokal.

## Parameter API versi terakhir (historis, verifikasi ulang sebelum pakai)
- Model `sora-2` (default, iterasi cepat) dan `sora-2-pro` (fidelity tinggi, wajib buat 1920x1080/1080x1920).
- Size: sora-2 hanya 1280x720/720x1280; pro tambah 1024x1792/1792x1024/1080x1920/1920x1080. Default 1280x720 — buat Shorts vertikal pakai 720x1280.
- Durasi via parameter `seconds`: "4"/"8"/"12"/"16"/"20", default "4". Size/durasi harus lewat parameter API, prosa prompt tidak mengubahnya.
- Generasi async: poll sampai terminal sebelum download; URL download kedaluwarsa ~1 jam, segera simpan lokal; hasil Batch API bisa diunduh sampai 24 jam setelah batch selesai.
- Input reference jpg/png/webp, sebaiknya sama dengan size target. Character: MP4 non-manusia 2-4 detik 16:9/9:16 720p-1080p, maks 2 character per generasi.
- Extend: tambah maks 20 detik per kali, maks 6 kali, total maks 120 detik; extend tidak mendukung character/image reference. Edit via `POST /v1/videos/edits`; remix lama deprecated.
- `create-batch` di CLI upstream adalah antrean lokal concurrent (maks 200 job), bukan Batch API resmi; Batch API hanya `POST /v1/videos` JSON tanpa multipart.
- Audio bisa digenerate: kalau minta voiceover, tulis eksplisit di baris Audio/Dialogue dan jaga tetap pendek.
