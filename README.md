# Dusun Kita

Game tembak kasual untuk kanak-kanak dalam Bahasa Melayu. Jaga pokok durian di dusun daripada haiwan yang datang nak curi buah.

**Main sekarang:** https://firdauspeace.github.io/Dusun-Kita/

## Ciri

- 50 level. Setiap level ada gelombang haiwan, makin banyak dan makin susah.
- Haiwan dusun Malaysia: monyet, tupai, burung, beruk, kelawar, musang, landak, orang utan dan beruang madu. Setiap 5 level ada bos: babi hutan, kemudian gajah dari level 30.
- Pembantu Pak Abu menembak haiwan secara automatik. Kak Siti datang membantu mulai level 25.
- Senjata naik taraf setiap level (damage, kelajuan tembak, das peluru). Nama senjata bertukar setiap 5 level, dari Lastik Kayu sampai Meriam Emas Pahlawan.
- Kemajuan level disimpan dalam `localStorage` browser, jadi boleh sambung kemudian.

## Pasang sebagai app

- **Android (Chrome) / PC (Chrome, Edge):** buka pautan di atas, tekan butang **📲 PASANG APP** dalam menu, atau pilih "Add to Home screen" / "Install app" dalam menu browser.
- **iPhone / iPad (Safari):** tekan butang **Kongsi**, kemudian pilih **Add to Home Screen**.

Selepas dipasang, game dibuka skrin penuh dan boleh dimain tanpa internet.

## Kawalan

- **PC:** WASD / anak panah untuk gerak, mouse + klik / Space untuk tembak, Shift / klik kanan untuk Power Shot, P rehat, M bisu.
- **Fon / tablet:** seret jari di kiri untuk gerak (tembak automatik ke haiwan terdekat), seret di kanan untuk bidik, butang 💥 untuk Power Shot.

## Fail

- `index.html`: keseluruhan game (HTML, CSS, JavaScript). Boleh dibuka terus dalam browser.
- `manifest.webmanifest`, `icons/`: maklumat dan ikon app.
- `sw.js`: service worker untuk main offline. Naikkan `VERSION` dalam fail ini setiap kali game diubah, supaya app yang sudah dipasang dapat versi baru.

Bunyi dijana terus dengan Web Audio, jadi tiada fail audio.

© 2026 Firdauspeace · Hak cipta terpelihara.
