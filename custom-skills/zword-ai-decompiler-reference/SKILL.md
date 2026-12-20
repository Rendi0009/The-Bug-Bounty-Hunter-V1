---
name: zword-ai-decompiler-reference
description: Zword — decompiler Rust gratis Apache-2.0 buat AI agent (CLI + MCP), alternatif Ghidra untuk bedah binary/APK in-scope; reference-only sampai divet & dibangun dari source
---

# Zword AI Decompiler — Reference

Sumber: post X @MAXdeg0 13 Des 2026 (status/2132165772814262594, isi terverifikasi via cermin EPTA), situs resmi zword.to, repo github.com/sai2fast/zword (dicek 2026-12-18). Kreator resmi @weezerOSINT; situs resmi menegaskan hanya satu site/repo/akun — nama sama di tempat lain = bukan resmi, rawan copycat.

## Ini apa
- Engine reverse engineering Rust, Apache-2.0, gratis/open source. Baca executable, library, firmware, app package; temukan fungsi, ikuti referensi, decompile machine code ke C bertipe. Klaim: tiap jawaban didukung byte asli.
- Dua binary tanpa runtime: `zword` (terminal/script) dan `zword-mcp` (MCP server yang bisa dishare banyak agent; `zword-mcp setup` mendaftarkan ke Claude Code/Desktop, Cursor, Pi, OpenCode, Antigravity).
- Format: ELF, PE, Mach-O, .NET, Android DEX/APK, Java, WebAssembly, IPA, IPSW/kernelcache/dyld, disk image, arsip, format konsol.
- Klaim kecepatan vendor: 12.000 fungsi <7 detik; 8 binary 61–78 detik vs Ghidra ~40 menit. Belum ada reproduksi independen penuh; skor benchmark 0.2.2 sempat dikoreksi turun 14 Des 2026. Perlakukan angka sebagai klaim, bukan fakta.
- GUI desktop baru (pseudocode + disassembly berdampingan, lompat fungsi via prompt) disebut di post MAX.

## Kenapa berguna buat bounty kita
- Bedah APK/binary target in-scope jauh lebih cepat dari jalur manual (mis. lanjutan Honest APK statis: DEX → fungsi → endpoint/logika auth), dan format MCP cocok buat agent: tanya fungsi/caller/string dalam satu panggilan.
- Melengkapi `malware-re-tools-index` (Ghidra/JADX) sebagai opsi decompiler agent-native, bukan pengganti verifikasi manual.

## Guardrail keras
- Proyek sangat muda (repo dibuat 7 Des 2026), ~730 ribu baris diimpor sekaligus, diduga berat AI-generated; rilis prebuilt tidak ditandatangani. JANGAN jalankan binary prebuilt / `zword-mcp setup` autostart tanpa vet terpisah. Kalau mau pakai: bangun dari source resmi (Rust ≥1.98, `cargo install --locked --path . --bin zword --bin zword-mcp`), cek checksum/commit, jalan di workspace terisolasi.
- Hanya binary/APK milik sendiri atau eksplisit in-scope program bounty. Sampel malware hidup tetap reference-only (lihat malware-re-tools-index): analisis statis saja, jangan eksekusi.
- Output decompiler = tebakan struktur/nama; severity hanya dari dampak backend terbukti, bukan string/fungsi terlihat. Verifikasi silang Ghidra/JADX untuk temuan yang mau dilaporkan.
- Jangan upload binary privat/berisi data user ke layanan publik; API key hanya Secure Vault; free-only — tidak ada tier berbayar yang perlu dibeli.
