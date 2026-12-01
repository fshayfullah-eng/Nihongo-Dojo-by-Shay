# Nihongo Dojo

Web untuk belajar bahasa Jepang dari nol sampai siap **JFT-Basic (A2)**. Bisa dipakai di HP maupun laptop.

## Fitur (Tahap 1)
- **Beranda**: tombol "Mulai Sesi Hari Ini", streak, target harian, titik lemah
- **Kana Trainer**: tabel hiragana & katakana bersuara, kuis 3 mode, drill 60 detik, latihan menulis
- **Kosakata SRS**: ±135 kata dasar dengan flashcard berulang berjarak (mirip Anki)
- **Rencana 24 minggu** dengan checklist, mengikuti buku Irodori (gratis)
- Ekspor/impor progres

Progres disimpan di browser (localStorage), jadi tidak perlu login.

## Cara upload ke GitHub Pages
1. Login github.com → **New repository** → beri nama `nihongo-dojo` → pilih **Public** → Create.
2. Klik **uploading an existing file** → masukkan `index.html` (dan `README.md`) → **Commit changes**.
3. Buka **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
4. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io/nihongo-dojo/`.

Untuk update: upload ulang `index.html` dengan nama yang sama.

## Menambah kosakata
Buka `index.html`, cari `VOCAB_RAW`, lalu tambahkan baris di bagian **bawah** daftar:
```
['Kategori','かな','漢字','romaji','Arti bahasa Indonesia'],
```
Kolom kanji boleh dikosongkan (`''`). Cek kebenaran kata baru dengan kamus (misalnya jisho.org) sebelum dipakai.

## Suara
Web memakai suara bawaan browser. Paling bagus di Chrome. Kalau tidak bersuara, pasang suara bahasa Jepang di pengaturan Text-to-Speech HP.
