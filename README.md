# BookLap

Proyek tugas akhir mata kuliah Pemrograman WEB, D3 Sistem Informasi Kelas C.

## Deskripsi

BookLap adalah aplikasi web reservasi lapangan olahraga yang dibuat untuk mengatasi pemesanan lapangan yang selama ini masih dilakukan lewat chat dan sering menyebabkan jadwal bentrok. Pengguna dapat melihat ketersediaan lapangan, memilih tanggal dan jam, lalu memesan secara online, sedangkan admin mengelola data lapangan, jadwal, dan pemesanan. Aplikasi ini dibangun dengan HTML5, CSS, JavaScript, PHP, dan MySQL.

## Anggota dan Pembagian Tugas

| No | Bagian | Nama | Username GitHub | Branch |
|----|--------|------|-----------------|--------|
| 1 | Project manager dan analisis proyek | Muhammad Luthfi Zuhayr | [isi] | `analisis` |
| 2 | UI/UX dan struktur HTML5 | Djulian Grosso Nurhalan | [isi] | `frontend-html` |
| 3 | CSS responsif | Muhammad Dzaky Abdadilah | [isi] | `frontend-css` |
| 4 | JavaScript client-side | Hafiz Abimanyu | [isi] | `frontend-js` |
| 5 | Desain database dan koneksi | Raja Ihsan Kamil | [isi] | `database` |
| 6 | Backend PHP (CRUD) | Deni Setiawan | [isi] | `backend-crud` |
| 7 | Integrasi, pengujian, dan dokumentasi | Rafi Syafiq Ramadhan| [isi] | `integrasi-docs` |

Rincian tugas dan output tiap bagian ada di [docs/pembagian-tugas.md](docs/pembagian-tugas.md).

## Teknologi

HTML5, CSS3, JavaScript, PHP, MySQL, XAMPP (Apache dan MySQL), Git dan GitHub.

## Fitur

- [Isi sesuai kebutuhan fungsional]
- Modul CRUD untuk [isi nama data, misalnya data produk]
- Validasi input di sisi klien (JavaScript) dan sisi server (PHP)
- Tampilan responsif untuk HP dan desktop

## Struktur Folder

```
proyek-web-pti/
├── assets/
│   ├── css/        # stylesheet
│   ├── js/         # JavaScript client-side
│   └── img/        # gambar
├── config/         # koneksi database
├── database/       # file .sql (struktur tabel dan data contoh)
├── docs/           # dokumentasi, laporan, diagram
├── .gitignore
└── README.md
```

Halaman PHP/HTML utama (misalnya `index.php`) diletakkan di root. Struktur ini boleh disesuaikan sesuai kesepakatan tim.

## Cara Menjalankan

1. Pasang XAMPP, lalu jalankan **Apache** dan **MySQL** dari XAMPP Control Panel.
2. Clone repository ke folder `htdocs` XAMPP:
   ```
   git clone [URL repository]
   ```
3. Buka `http://localhost/phpmyadmin`, buat database baru bernama `[nama_database]`.
4. Impor file SQL dari folder `database/` ke database tersebut.
5. Sesuaikan pengaturan koneksi (host, user, password, nama database) di `config/`.
6. Buka `http://localhost/[nama-folder-proyek]/` di browser.

Akun untuk demo: [isi username dan password contoh, jika aplikasi memakai login].

## Aturan Kerja Tim

- Setiap anggota bekerja di branch sendiri dan menggabungkan ke `main` lewat pull request.
- Format pesan commit: `[bagian] deskripsi singkat`, misalnya `[frontend-js] tambah validasi form login`.
- Penamaan (usulan, ubah sesuai kesepakatan): nama file dan folder huruf kecil, nama tabel dan kolom huruf kecil dengan garis bawah (contoh: `data_produk`, `nama_produk`).
- Setiap anggota commit dengan akun GitHub miliknya sendiri.

## Dokumentasi

- Pembagian tugas: `docs/pembagian-tugas.md`
- Laporan PDF dan diagram (use case, ERD): folder `docs/`

## Atribusi

Daftar library, template, atau kode dari sumber lain yang dipakai (beserta tautan sumbernya):

- [Isi, atau tulis "tidak ada" jika semua kode ditulis sendiri]
