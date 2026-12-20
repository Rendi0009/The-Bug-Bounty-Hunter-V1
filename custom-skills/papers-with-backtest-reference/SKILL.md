# Papers With Backtest — systematic trading research (reference adaptation)

Source: https://github.com/paperswithbacktest (link user kepotong "paperswithback"; org aslinya paperswithbacktest). Vetted text-only 14 Dec 2026: awesome-systematic-trading (commit 1178398, 11 Dec 2026, ~16,5k stars, no license) + quant-skills (commit a15a7c5, 13 Dec 2026, Apache-2.0). Upstream code not copied/run/installed; this is a summary adaptation with our guardrails.

## What it is
- Org di balik paperswithbacktest.com: katalog ~4.843 paper strategi trading akademik yang direplikasi/dibacktest satu harness, dengan angka in-sample vs out-of-sample dan verdict replikasi (klaim vendor: median Sharpe replikasi 0,37, 48% lolos t-stat 1,96 — angka dari penjual akses, perlakukan sebagai vendor-adjacent, bukan fakta independen).
- awesome-systematic-trading: daftar kurasi 136 library/package (yang mati/dorman ditandai), strategi dari paper + kode Python, 55 buku, video/blog/course. README-nya funnel ke situs berbayar: akun gratis = 1 unlock strategi + 1 clone + $1 kredit agen sekali per akun; tier Backtester berbayar (100 unlock/bulan, dataset, MCP). Free-only: jangan top-up/subscribe tanpa keputusan eksplisit user.
- quant-skills: 4 agent skill Apache-2.0 — pwb-find-ideas, pwb-backtest, pwb-stress-test, pwb-improve — plus plugin/MCP (https://paperswithbacktest.com/api/mcp, sign-in akun PWB; search katalog gratis, sebagian tool subscription/credit). Contoh Python butuh `pip install paperswithbacktest tradewind` + `PWB_API_KEY` dari MCP issue_data_key. Jangan connect MCP/buat akun/issue key tanpa instruksi eksplisit; jangan pernah print API key.
- Repo lain org: pwb-toolbox (Apache-2.0), tradewind (engine backtest kompatibel backtrader API, Apache-2.0), pwb-alphaevolve (tanpa lisensi), fork vnpy/mlfinlab lama.

## Methodology worth keeping (inti nilainya)
1. Prior-art dulu sebelum invent: kebanyakan ide sudah dicoba; pertanyaan berguna = apa yang belum dites atau gagal karena alasan yang bisa diperbaiki. Tulis satu hipotesis falsifiable.
2. Backtest jujur: data & universe point-in-time (anti survivorship), biaya per-nama terukur, fill next-open (bukan close yang sama), gross dan net dari satu book yang sama, margin/funding dicek.
3. Stress-test sebelum percaya: cari look-ahead, survivorship, biaya, borrow, kalender, funding, tuning tak terdeklarasi. Defect serius wajib angka terukur (count langsung atau rerun dengan/tanpa fix); tanpa itu labelnya "to verify" severity rendah. "No material defect found" adalah verdict valid — jangan promosikan hal minor. Lalu uji subperiod, biaya ×2-3, delay, placebo, deflated Sharpe, PBO.
4. Improve tanpa menipu diri: freeze reference, seal holdout 20-30% terakhir, deklarasikan sumbu perubahan + budget trial + metrik paired + gain minimum sebelum varian apa pun; semua varian dihitung ke total trial; reference menang kecuali varian terbukti lebih baik di data yang tidak dipakai tuning.
- Pola ini sejajar prinsip kita: severity/kesimpulan hanya dari bukti eksekusi terukur, honest zero, no-slop. Berlaku juga di luar trading (klaim performa apa pun: pisahkan in-sample vs out-of-sample, hitung semua trial, waspadai selection bias).

## Guardrails
- Research aid, bukan saran investasi. Jangan arahkan ke trading uang asli/deposit berdasarkan katalog ini; free-only tetap berlaku (akun gratis sekali unlock boleh hanya atas instruksi user, tanpa kartu).
- Angka Sharpe/return di katalog = hasil backtest vendor dengan pilihan implementasi mereka; strategi yang "held up" di paper sering decay setelah publikasi/biaya. Jangan ulang sebagai janji hasil.
- Kode strategi dari repo/situs = kode tak tepercaya: baca dulu, jalankan hanya lokal/sandbox atas instruksi eksplisit, jangan sambungkan ke akun exchange/wallet user.
- MCP hosted = prompt/argumen keluar ke server mereka + butuh sign-in; jangan kirim data sensitif/strategi proprietary.
- awesome list tanpa lisensi: baca/adaptasi ide saja, jangan republish; tiap library di daftar harus divet terpisah sebelum dipakai (indeks ≠ endorsement).

## Fit for our work
- Referensi metodologi buat menilai klaim strategi (Acepyr pattern-copying, Supertake, skenario trading): tanya biaya, out-of-sample, berapa trial yang dicoba sebelum "menemukan" pola.
- Bahan konten Detektif 777: "kenapa backtest bagus bisa bohong" (look-ahead, survivorship, overfitting) dengan kerangka stress-test di atas.
