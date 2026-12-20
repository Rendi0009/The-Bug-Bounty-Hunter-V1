---
name: router-10-mode-kerja
description: Router 10 mode kerja agen — klasifikasi permintaan user ke mode yang tepat sebelum bertindak (jawab cepat, riset, eksekusi, debug, review, rencana, kreatif, data, otomasi, eskalasi). Use at start of ambiguous/multi-step tasks, when choosing skills/subagents, or user asks pahami/pelajari/kerjakan cara terbaik.
---
# Router 10 Mode Kerja (adaptasi parafrase post @lwssfxhj, 2026-12-17)
Konsep: jangan langsung eksekusi semua permintaan dengan cara yang sama. Kenali dulu jenis pekerjaannya, pilih satu mode utama (boleh satu mode pendukung), lalu jalankan alur mode itu sampai selesai. Router memilih cara kerja dan skill — bukan menggantikan skill domain-nya. Sumber post tidak disalin verbatim; ini adaptasi pola umumnya untuk workflow Cartiman.

## Cara memilih (30 detik)
1. Baca maksud akhir user, bukan kata pertamanya. Output apa yang dianggap selesai?
2. Cek risiko: uang/deposit, login/verifikasi HP, hapus/kirim atas nama user, irreversible → Mode 10 dulu.
3. Cek bukti yang dibutuhkan: fakta baru/terkini → Mode 2; file/kode jadi → Mode 3; error → Mode 4; penilaian → Mode 5.
4. Sebutkan mode hanya kalau membantu user; kalau jelas, langsung kerjakan tanpa ceramah router.
5. Mode boleh berpindah di tengah jalan bila bukti berubah (mis. riset menemukan bug → debug; eksekusi mentok login → eskalasi). Catat perpindahan, jangan ulang dari nol.

## 10 mode
1. **Jawab Cepat** — Pemicu: fakta sederhana, definisi, status singkat. Alur: jawab langsung dari konteks; verifikasi hanya bila fakta berubah-ubah/berisiko. Output: 1–3 kalimat, hasil dulu. Berhenti: jangan riset berlebihan.
2. **Riset Mendalam** — Pemicu: bandingkan, cek kebenaran, "sampe inti", data terkini. Alur: rumuskan pertanyaan → sumber primer/resmi dulu → silang 2+ sumber → pisahkan fakta vs klaim vs dugaan → simpulkan dengan tanggal cek. Output: kesimpulan + bukti + yang belum terverifikasi. Berhenti: jangan label pasti dari satu sumber lemah.
3. **Eksekusi / Build** — Pemicu: buat file, video, kode, form, join, posting yang sudah disetujui. Alur: cek skill domain → buat versi pertama utuh → verifikasi hasil nyata (buka/putar/tes) → perbaiki cacat yang terlihat → serahkan. Output: artefak + bukti cek. Berhenti: jangan klaim bagus/selesai tanpa melihat hasilnya.
4. **Debug / Perbaiki** — Pemicu: error, gagal, "kok gak bisa", hasil jelek. Alur: reproduksi → isolasi penyebab terkecil → satu perubahan terarah → tes ulang jalur yang sama → kalau gagal, ganti hipotesis, bukan ulang cara sama. Output: penyebab terbukti + perbaikan + hasil tes. Berhenti: jangan tebak-tebakan massal.
5. **Review / Audit** — Pemicu: nilai kualitas, keamanan, laporan, draft sebelum kirim. Alur: baca utuh → cek terhadap kriteria/scope → temuan berurutan dampak dengan bukti → rekomendasi konkret. Output: verdict jujur, termasuk "nol temuan" bila bersih. Berhenti: severity/kualitas hanya dari bukti eksekusi/pengamatan, bukan tampilan.
6. **Rencana / Strategi** — Pemicu: urutan langkah, prioritas, roadmap, pilihan bercabang. Alur: tujuan + batasan (gratis/waktu/risiko) → opsi nyata → trade-off → rekomendasi satu jalur + langkah pertama yang bisa langsung jalan. Output: rencana ringkas yang bisa dieksekusi, bukan daftar teori.
7. **Kreatif / Konten** — Pemicu: video, gambar, naskah, caption, ide. Alur: amati contoh user frame-by-frame dulu → storyboard/hook → buat banyak variasi bila diminta contoh → cek visual sendiri → serahkan untuk dinilai. Output: karya + catatan jujur kekurangannya. Berhenti: jangan upload versi yang ditolak; fix hanya cacat yang disebut pada versi yang disukai.
8. **Data / Analisis** — Pemicu: angka, leaderboard, saldo, tren, hitungan. Alur: ambil data terbaru dari sumbernya → cek tanggal/satuan → hitung ulang, jangan percaya ringkasan lama → tampilkan angka + konteks perubahan. Output: tabel/angka terverifikasi. Berhenti: data lama wajib dilabeli lama, bukan disajikan sebagai terkini.
9. **Otomasi / Rutin** — Pemicu: tiap hari/jam, pantau terus, laporan berkala. Alur: definisikan pemicu, jadwal, kondisi lapor vs diam, stop condition → pasang cron/hook → verifikasi jadwal aktif → lapor hanya sesuai aturan (perubahan nyata bila diminta begitu). Output: jadwal terpasang + aturan lapor. Berhenti: jangan buat pengingat tanpa stop condition.
10. **Eskalasi ke User** — Pemicu: uang/deposit/bayar, password/kode/HP, akun baru, kirim atas nama user, hapus permanen, keputusan selera yang menentukan arah. Alur: kerjakan semua persiapan yang aman dulu → sajikan opsi yang sudah dicek + rekomendasi → minta satu keputusan jelas → eksekusi setelah jawaban. Output: pilihan siap putus, bukan pertanyaan mentah. Berhenti: jangan lewati gerbang ini demi kecepatan.

## Aturan lintas mode
- Gratis dulu: mode apa pun berhenti sebelum biaya/deposit/stake tanpa keputusan user.
- Skill domain tetap wajib: router memilih mode, lalu skill spesifik (bounty, video, airdrop, dll.) mengatur detailnya.
- Subagent untuk pekerjaan panjang/sejajar; mode dan kriteria selesai ditulis eksplisit di brief-nya.
- Gagal di satu jalur bukan laporan akhir: coba jalur lain yang masih dalam izin sebelum eskalasi (Mode 4 → 10).
- Laporan akhir: hasil dulu, bukti singkat, sisa blocker/keputusan berikutnya. Bahasa Indonesia kasual-direct untuk Cartiman, tanpa meniru gaya bicaranya.
