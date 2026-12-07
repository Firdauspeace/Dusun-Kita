# Dusun Kita

Game tembak kasual untuk kanak-kanak dalam Bahasa Melayu. Jaga pokok durian di dusun daripada haiwan yang datang nak curi buah.

**Main sekarang:** https://firdauspeace.github.io/Dusun-Kita/

## Ciri

- 100 level. Setiap level ada gelombang haiwan, makin banyak dan makin susah.
- Level 1-50: haiwan dusun Malaysia (monyet, tupai, burung, beruk, kelawar, musang, landak, orang utan, beruang madu). Setiap 5 level ada bos: babi hutan, kemudian gajah dari level 30.
- Level 51-100: zaman dinosaur. Dino Kecil, Raptor, Brontosaurus dan T-Rex. Bos: T-Rex Raja, kemudian Bronto Gergasi dari level 75.
- 3 pembantu menembak secara automatik (satu peluru setiap tembakan, makin laju setiap level): Pak Abu dari level 1, Kak Siti dari level 10, Abang Ali dari level 20.
- Shield: pokok dan setiap pembantu ada 2 shield setiap level. Shield pokok menghalang 2 kali curi durian. Bila shield pembantu habis, pembantu pengsan 3 saat.
- Kuasa khas (10 saat) yang jatuh dari haiwan: ⚡ Elektrik (kilat melompat ke musuh lain), 💧 Air (musuh jadi perlahan), 💣 Bazooka (peluru meletup), 🚀 Roket (roket kejar musuh sendiri).
- Senjata naik taraf setiap level (damage, kelajuan tembak, das peluru). Nama senjata bertukar setiap 5 level, dari Lastik Kayu sampai Meriam Bintang Sakti.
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
- `sw.js`: service worker untuk main offline. Ia ambil versi terbaru dari internet dulu, dan guna salinan simpanan bila offline.

Bunyi dijana terus dengan Web Audio, jadi tiada fail audio.

© 2026 Firdauspeace · Hak cipta terpelihara.
