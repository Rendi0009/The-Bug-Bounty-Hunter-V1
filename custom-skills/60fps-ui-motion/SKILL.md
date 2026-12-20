---
name: 60fps-ui-motion
description: Pola animasi & micro-interaction UI dari 60fps.design — koleksi rekaman interaksi aplikasi iOS terbaik (onboarding, bottom sheet, card morph, pull-to-refresh, success state, paywall). Gunakan saat bikin UI aplikasi/web yang mau terasa premium dan hidup, atau saat menentukan gerak tombol, kartu, sheet, tab, loading. Berisi taksonomi gesture/pattern/effect/element + pola orisinal.
---

# 60fps UI Motion

Sumber inspirasi: https://60fps.design/ — "UI animations from the best iOS
apps", ribuan klip interaksi nyata, filter 100+ (Watch/3D/AI/Apple/Assistant
dll), glossary di https://60fps.design/glossary. Dicek 15 Des 2026; contoh
terbaru: mascot 3D onboarding, snow globe 3D spin, badge water drop,
custom reactions, button color error, referral code input, bottom sheet
logo flip, intro 3D, feature intro swipe, lock card, map intro, dish
carousel, sticker drop, icon stack/tilt, card tier switch/stack reveal,
balance count-up, coin carousel, PIN entry, bell ring.
Skill ini menyimpan TAKSONOMI + POLA geraknya (parafrase orisinal).
Jangan bulk-download/mirror klipnya; referensi persis buka sumbernya.
PRO/MCP berbayar tidak diambil.

## Taksonomi 4 keluarga filter

- **Gestures:** drag, flick, swipe, long press, pinch, scrub, tilt/gyroscope.
- **Patterns:** onboarding/intro, empty state, streak/reward, paywall/pricing,
  get started, permission ask (notifikasi/Face ID), success moment.
- **Effects:** morph, blur, spring physics, stagger, confetti, count-up,
  flip, shuffle, drop, ring/shake (error), reveal.
- **Elements:** bottom sheet, card, button, tab bar, toast, picker,
  calendar, badge, quick actions, assistant/AI, 3D mascot.

## Metode 4 ketukan (pakai sebelum menulis animasi apa pun)

Tulis dulu: **trigger → keadaan awal → gerakan → settle** (+ durasi/easing).
Contoh pola orisinal:
- **Reveal yang menjaga tempat:** tap kartu → kartu mengembang di tempat
  (spring, konten baru fade+rise), konteks sekitar tetap terlihat; tap lagi
  menyusut. Untuk detail, pricing, sort options, cart overlay, map pin.
- **Bottom sheet:** naik dari bawah dengan spring lembut, latar meredup/
  blur, drag handle jelas, bisa di-flick tutup, tidak menutupi seluruh layar.
- **Onboarding mascot/3D:** karakter/objek 3D bereaksi (melambai, berputar,
  menoleh) per langkah, teks pendek, progres terlihat, skip selalu ada.
- **Error yang jelas:** tombol berubah warna + shake kecil + pesan di dekat
  field; bukan cuma toast jauh.
- **Success/reward:** count-up angka, badge pop dengan overshoot, confetti
  seperlunya, haptic (di app) — rayakan sekali, jangan berisik.
- **Card stack/tier:** kartu bertumpuk bergeser/berputar saat ganti tier,
  yang aktif maju ke depan dengan skala+shadow.
- **Icon stack/shuffle/tilt:** ikon layanan bertumpuk lalu menyebar,
  atau miring mengikuti sentuhan — untuk connect/permission screens.
- **Permission ask:** ikon fitur beranimasi (lonceng berdering, Face ID
  tilt) sebelum dialog sistem, jelaskan manfaatnya dulu.
- **Input spesial:** referral/PIN code kotak-kotak yang terisi berurutan,
  carousel koin untuk nominal, picker roda yang snap.

## Parameter gerak yang terasa premium

- Spring > linear: sedikit overshoot lalu settle; durasi UI kecil
  150–350ms, transisi layar 350–600ms.
- Stagger 30–60ms antar item; fade selalu dipasangkan gerak (rise/scale).
- Morph/shared element: elemen yang sama berubah bentuk/posisi, bukan
  hilang-lalu-muncul.
- Blur hanya sebagai aksen kedalaman (sheet/modal), jangan di semua tempat.
- Satu momen delight per layar; sisanya tenang dan cepat.

## Aturan pakai

- Hormati Reduce Motion / prefers-reduced-motion: ganti spring/morph
  dengan fade sederhana.
- Gerak tidak boleh menghalangi tugas: bisa diinterupsi, tidak mengunci
  input, loading state jujur.
- Web: terjemahkan timing/spring ke CSS/WAAPI/Motion; jangan klaim
  "persis iOS" tanpa verifikasi visual.
- Jangan menyalin aset/branding/teks aplikasi aslinya; ambil pola geraknya.
- Pasangan: awwwards-design-patterns (web), recent-design-inspiration
  (arah visual), scrolltide-free-templates (hero scroll).
