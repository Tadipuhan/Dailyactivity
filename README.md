# Tadicoba · Daily Activity

Tadicoba adalah aplikasi web untuk mencatat aktivitas harian dan belajar bahasa Jepang serta Inggris. Edisi ini dikemas sebagai satu file `index.html` yang dapat dibuka langsung di browser.

[Situs Tadicoba](https://tadipuhan.github.io/Dailyactivity/)

## Mulai menggunakan

1. Simpan file HTML dengan nama `index.html`.
2. Buka file tersebut di browser.
3. Pilih pelajaran **Bahasa Jepang** atau **Bahasa Inggris**. Gunakan menu aplikasi untuk mengubah pelajaran.

## Fitur

| Bagian | Isi |
|---|---|
| Aktivitas harian | Agenda, progres, rekap bulanan, dan absensi latihan. |
| Bahasa Jepang | Dasar kana, materi 45 hari, kanji dan kosakata N5–N1, kartu belajar, cerita, dan latihan JLPT. |
| Menyimak Jepang | 34 paket N5/N4 dengan total 170 soal. Pilih paket berdasarkan level, kesulitan, atau ragam bahasa yang tertera. Skor, pembahasan, dan transkrip tersedia setelah latihan. |
| Bahasa Inggris | Materi dan latihan A1, A2, dan B1, alfabet, kata kerja, kosakata, dan cerita. |
| Tampilan | Layout responsif, pilihan tema, serta pengaturan furigana pada fitur yang mendukungnya. |

## Publikasi ke GitHub Pages

1. Letakkan `index.html` di folder yang diterbitkan oleh repositori. Gunakan root jika **Settings → Pages** mengarah ke `/ (root)`, atau folder `docs` jika mengarah ke `/docs`.
2. Commit dan push file. Untuk file HTML Tadicoba yang berukuran sekitar 70 MB, gunakan Git atau GitHub Desktop.
3. Setelah publikasi selesai, buka alamat GitHub Pages repositori.

## Data belajar dan audio

- Pengaturan dan progres disimpan di browser. File lokal dan situs yang dipublikasikan dapat punya data terpisah. Gunakan ekspor atau cadangan pada fitur yang menyediakannya sebelum berpindah perangkat atau membersihkan data situs.
- Audio Jepang dan Inggris menggunakan fasilitas pembacaan suara browser. Suara yang tersedia bergantung pada browser dan perangkat.
- Aset utama ditanam di dalam HTML. Beberapa pustaka eksternal dapat memerlukan koneksi internet.

## Mengedit file

Buka `index.html` di VS Code dan simpan salinan sebelum mengedit. File ini memuat HTML, CSS, JavaScript, dan data latihan. Untuk mencari paket Menyimak, gunakan pencarian `const listeningPacks`. Simpan perubahan, lalu muat ulang halaman di browser.
