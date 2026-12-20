---
name: video-contoh-user-playbook
description: Amati video contoh user (reel/post X), perdalam tekniknya, petakan skill, lalu bikin versi original yang lebih bagus — bukan copy. Pakai saat user kasih link/video contoh dan minta dibikin kayak gitu / diamati / diperdalam.
---

# Video Contoh User — Playbook

Pelajaran dari 16 Des 2026: reel cicak vs kecoak (@ohanabraddah), Naruto vs Kakashi 3D, cicak 3D, dan belasan post X animasi/UI. User menilai blak-blakan ("jelek bgt", "lucuu karena jelek") — jangan klaim bagus sebelum lihat frame sendiri.

## 1. Amati dulu, jangan langsung render
- Baca post/reel: siapa, isi, durasi, gaya, hook 1 detik pertama, punchline, caption/hashtag, views/likes.
- Ekstrak contact sheet video lokal/contoh: `ffmpeg -vf fps=1,scale=270:480,tile=5x2`. Lihat sendiri tiap detik: komposisi, ukuran karakter di frame, teks, warna, kamera.
- Catat yang bikin contoh itu jalan: biasanya (a) karakter BESAR memenuhi frame, (b) satu gag/jurus per 1–2 detik, (c) close-up dramatis sebelum aksi, (d) twist/punchline di akhir, (e) teks onomatopoeia besar (ZING!/PLAK!), (f) pose akhir hadap kamera.
- Kesalahan kita yang sudah terbukti: karakter kekecilan di frame vertikal, background kosong mendominasi (Naruto: langit+pohon 60% frame), model low-poly datar disebut "3D", cicak kepotong tepi frame. Cek semua ini di contact sheet SEBELUM kirim.

## 2. Bedah teknik per gaya
- **Anime komedi 2D** (reel cicak): flat color + outline tebal, speed-line, close-up mata + pantulan lawan, freeze-frame dramatis, SFX kartun. Tools: canvas-2d-animation-libs (Konva/Two.js), animejs-motion, gsap-video-motion, anidoodle-code-drawn, lottie-web-vector-animation.
- **3D glossy kayak Upin**: mesh halus (bukan kotak low-poly), material glossy, ACES tone mapping, key/fill/rim light, soft shadow asli, kamera dekat. Tools: threejs-video-effects, threejs-game-skills, finn-blender-3d-upin-rotation, voxa3d-upin-rotation, cartoon-3d-animated-shorts, mcp-for-blender / escapement-blender-film (Blender), TRELLIS image-to-GLB untuk model dari gambar referensi.
- **Action/jurus**: anticipation → dash (motion blur/ghosting) → impact frame (flash + garis radial) → knockback + debu → jurus khas tiap karakter (clone poof, Rasengan vs Chidori, Sharingan menyala) → tabrakan flash besar → pose akhir. Efek harus sesuai kemampuan karakter, kata user. Tools: threejs + partikel, theatrejs-motion-design, motion-lab-video, rossark-motion, astra-edits.
- **UI/motion-graphic explainer** (post X: Craftwork, Damini, Aymen, Ethan, niko, MissCat, Isk): spring physics bukan easing generik, anti-slop (hindari glow ungu + transisi template), panel kaca melayang, teks besar terbaca. Tools: hallmark-unslop-anti-slop, ui-libraries-anti-slop, uxdamini-ui-animation, 60fps-ui-motion, aceternity/magicui/21st-dev video effects, ui-inspiration-sites-20261216, inspora-design-inspiration.
- **Pipeline**: excalidraw-storyboard (rencana scene) → rembg-background-removal (potong karakter) → hyperframes-html-video / remotion-agent-skills (render deterministik per frame) → ffmpeg-pro / openscreen-ffmpeg-taste (encode, SFX) → real-esrgan-upscale-reference (tajamkan, reference saja).
- **Reference-only, jangan jalan sembarangan**: comfyui-workflow-reference (GPU/berat), open-design-studio-reference, papercraft-mg-styles-reference, voice-clone-tts-reference (cuma suara berizin), awesome-muse-skills-reference (katalog, vet satu-satu).

## 3. Aturan produksi (selera user, terbukti)
- Native 1080x1920 dari awal, bukan upscale 720 — X kompres ulang, pencarian lebih buram dari profil; bitrate tinggi, audio AAC-LC 48kHz stereo.
- Karakter besar, hadap audiens di awal/akhir, tangan/anggota lengkap menyatu, tidak muter di explainer (spin cuma buat hero), bibir sinkron narasi.
- Satu video = satu gag jelas + punchline; teks minimal tapi besar; watermark @ItemUpin25 untuk X.
- Original: terinspirasi gaya/teknik, jangan copy aset/karakter persis; karakter terkenal dibuat chibi original.
- Verifikasi visual contact sheet + 1 frame full-res sebelum kirim; laporkan cacat jujur, perbaiki yang user sebut saja pada versi yang dia suka.
- Jangan upload tanpa perintah; caption + hashtag sesuai topik disiapkan sekalian.

## 4. Urutan kerja
1. Amati contoh (post + contact sheet) → 2. Tulis bedah singkat: hook, beat per detik, teknik, skill yang dipakai → 3. Storyboard 5–8 beat → 4. Render draft → 5. Contact sheet, cek: karakter besar? kepotong? teks terbaca? efek kebaca? → 6. Perbaiki → 7. Kirim + tawarkan posting dengan caption siap.
