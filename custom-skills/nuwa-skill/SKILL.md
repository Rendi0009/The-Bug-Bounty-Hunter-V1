---
name: nuwa-skill
description: "Distilasi cara berpikir ahli/tokoh publik jadi skill perspektif: riset multi-jalur sumber publik, ekstrak mental model/heuristik/anti-pattern dengan verifikasi, tulis SKILL.md + batas jujur, validasi blind test. Pakai saat user minta 'distilasi X', 'skill cara berpikir X', atau penasihat berpikir ala tokoh tertentu."
---

# Nuwa — distilasi cara berpikir jadi skill

## Sumber & status vetting (12 Des 2026; re-vet 14 Des 2026)
- Repo persis: https://github.com/alchaincyf/nuwa-skill — commit ter-clone `f6bd92f972c79cf40b967551170be16c8b2b0e51`, MIT, versi skill upstream 2.0.2. Re-vet 14 Des 2026: commit upstream masih sama, jadi adaptasi ini tetap current dan tidak ada duplikat baru yang dibuat.
- Clone teks: `~/workspace/bug-bounty-reports/nuwa-skill/repo/` (205 file, mayoritas markdown: SKILL.md, references/ 8 playbook, examples/ 15 perspektif siap pakai + data riset).
- Vetting: tidak ditemukan exfiltrasi/telemetri/instruksi tersembunyi/curl|bash di skill inti. Yang ada & **TIDAK diinstall/dijalankan**: `scripts/` (merge_research.py & quality_check.py = olah teks lokal; srt_to_transcript.py = bersihkan subtitle; download_subtitles.sh = panggil yt-dlp ke URL yang diberikan), script contoh MrBeast, `.github/` CI (community_check.py pakai GITHUB_TOKEN standar CI untuk cek PR — bukan untuk dijalankan lokal), `cordis.patch.yml` (plugin DeepSeek Harness, ada JS inline — tidak dipakai), `package.json` tanpa dependency. Install upstream via `npx skills add` TIDAK dijalankan; metodologinya diadaptasi di file ini.
- Contoh perspektif bawaan (Munger, Feynman, Naval, Musk, Jobs, Karpathy, Paul Graham, dll) ada di clone sebagai referensi teks; tidak diinstall satu-satu — baca dari clone bila user minta perspektif itu, atau distilasi ulang.

## Inti metode (adaptasi)
Tujuan bukan role-play/kutipan, tapi "sistem operasi kognitif": cara bicara (expression DNA), cara berpikir (mental model), cara menilai (heuristik keputusan), yang tidak akan dilakukan (anti-pattern/batas nilai), dan batas jujur skill. Nilai skill = bagian yang model tidak bisa jawab bagus tanpa skill: yang membantah kesan umum, memperdalam dengan kasus/kondisi/sumber, atau benar-benar baru.

Alur:
1. **Tentukan target & biaya dulu.** Siapa/tema apa, fokus, buat apa. Distilasi penuh itu tugas panjang multi-search dan bisa mahal token — tawarkan tier cepat (3 jalur riset) / standar (6 jalur) / dalam, default standar bila user tidak memilih.
2. **Snapshot prior.** Tulis dulu pengetahuan model tentang tokoh itu TANPA riset; riset kemudian berburu yang membantah, memperdalam, dan yang hilang dari snapshot. Sisihkan sebagian keputusan/jawaban asli tokoh sebagai soal ujian tersegel untuk validasi akhir.
3. **Riset 6 jalur** dari sumber publik: tulisan panjang, percakapan/podcast/wawancara, pola ekspresi, pandangan kritikus/orang luar, catatan keputusan nyata, linimasa karier. Arsipkan tiap jalur terpisah dengan sumber/URL; tandai primer vs sekunder.
4. **Ekstraksi terverifikasi.** Kandidat mental model hanya lolos bila: muncul di ≥2 domain, bisa memprediksi posisi tokoh di pertanyaan baru, dan bukan hal yang semua orang pintar akan pikirkan. Hasil: 3–7 mental model, 5–10 heuristik, expression DNA, nilai/anti-pattern, ≥2 salah kaprah umum, ketegangan/kontradiksi, batas jujur.
5. **Tulis skill.** SKILL.md ramping (target ≤350 baris) + bila perlu references/casebook (kasus bersumber) dan voice (bank kutipan asli). Pisahkan tegas kutipan asli vs ekstrapolasi; ketiadaan di materi ≠ tokoh tidak pernah mengatakannya.
6. **Validasi.** Blind test: pertanyaan sama dijawab dengan vs tanpa skill, dinilai tanpa tahu mana yang mana; plus soal tersegel & pertanyaan batas. Catat hasil apa adanya, termasuk yang kalah.

Playbook rinci upstream ada di clone `references/` (research-playbook, extraction-framework, skill-template, validation-playbook, fidelity-scorecard, special-cases, diagnose-playbook) — baca teksnya saat menjalankan distilasi beneran.

## Guardrail
- Hanya tokoh publik / materi publik, atau materi yang user berikan sendiri. Untuk orang non-publik (kolega, kenalan): hanya dengan persetujuan orangnya, jangan kumpulkan data pribadi, dan jangan buat alat impersonasi — label jelas "perspektif ala X", bukan X itu sendiri, dan jangan pakai untuk mengaku sebagai orangnya ke pihak lain.
- Pernyataan publik ≠ keyakinan sebenarnya; skill adalah snapshot sampai cutoff riset, tidak menangkap intuisi/perubahan. Tulis batas itu di skill hasil.
- Jangan jalankan script repo (termasuk yt-dlp downloader) atau `npx skills add` tanpa vetting ulang + persetujuan user per kasus. Riset cukup pakai browser.search/browser.open dan subagent riset.
- Skill hasil distilasi disimpan seperti skill lain: `~/workspace/custom-skills/<tokoh>-perspective/SKILL.md` dengan frontmatter name+description, lalu verifikasi muse.skill_search. Jangan sentuh MEMORY.md untuk ini.
- Kutip seperlunya dengan atribusi; jangan reproduksi karya berhak cipta panjang-panjang.
