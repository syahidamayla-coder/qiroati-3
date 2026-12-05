# قِرَاءَتِي — QIRA'ATI

Website latihan Maharah Qira'ah berbahasa Arab. Project ini menggunakan HTML, CSS, dan JavaScript murni sehingga dapat di-host langsung melalui Netlify.

## Isi project

- `index.html` — halaman dan struktur website.
- `styles.css` — desain pink, Times New Roman, ukuran tulisan besar, dan tata letak responsif.
- `app.js` — 20 teks bacaan (7 pemula, 7 menengah, 6 lanjutan), lima soal pilihan ganda per teks, kosakata, penilaian otomatis, dan riwayat Local Storage.
- `netlify.toml` — konfigurasi Netlify.

## Menjalankan di laptop

Buka folder project, lalu buka `index.html` di browser. Untuk pengembangan, folder ini juga dapat dibuka di VS Code dan dijalankan menggunakan Live Server.

## Upload/perbarui GitHub dengan benar

PENTING: jangan hanya meng-upload file ZIP atau `index.html` saja.

1. Ekstrak `QIRAATI-website.zip`.
2. Buka repository GitHub yang digunakan untuk QIRA'ATI.
3. Pilih **Add file → Upload files**.
4. Upload **semua isi folder `qiraati`**: `index.html`, `styles.css`, `app.js`, `netlify.toml`, dan `README.md`.
5. Jika GitHub menanyakan penggantian file yang sudah ada, pastikan file lama diganti dengan file baru.
6. Klik **Commit changes**.
7. Pastikan kelima file tersebut berada di root repository (sejajar, bukan berada di dalam folder bertingkat lain).

## Deploy Netlify

1. Hubungkan site Netlify ke repository GitHub tersebut.
2. Build command: kosongkan.
3. Publish directory: `.`
4. Jalankan **Deploy site** atau **Trigger deploy → Clear cache and deploy site**.
5. Setelah deploy selesai, buka URL website dan lakukan hard refresh: `Ctrl + Shift + R`.

## Catatan

Riwayat belajar disimpan di Local Storage browser/perangkat pengguna. Project ini tidak memerlukan database atau build command.
