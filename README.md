# Laporan Praktikum Pemrograman Web Dasar

## Identitas Mahasiswa

- **Nama:** Rafli Akbar Bahtiyar
- **NIM:** 2405101084
- **Kelas:** 5E
- **Program Studi:** Teknik Informatika
- **Mata Kuliah:** Pemrograman Web Dasar
- **Tahun Akademik:** 2026/2027

## Deskripsi

Repository ini berisi source code, dokumentasi, dan screenshot hasil praktikum Pemrograman Web Dasar selama satu semester.

## Daftar Praktikum

| Modul | Topik | Source Code |
|---|---|---|
| Modul 01 | Dasar-dasar HTML | [Folder](./modul1) |
| Modul 02 | Semantic HTML | [Folder](./modul2) |
| Modul 03 | Form HTML | [Folder](./modul3) |
| Modul 04 | CSS Dasar | [Folder](./Modul%2004) |
| Modul 05 | CSS Layout | [Folder](./Modul%2005) |
| Modul 06 | Dasar JavaScript | [Folder](./Modul%2006) |
| Modul 07 | Dasar PHP | [Folder](./Modul%2007) |
| Modul 08 | Koneksi PHP dan MySQL | [Folder](./Modul%2008) |
| Modul 09 | Input Data PHP dan MySQL | [Folder](./Modul%2009) |
| Modul 10 | CRUD PHP dan MySQL | [Folder](./Modul%2010) |

## Cara Menjalankan

### Modul 01–06

Buka file HTML langsung melalui browser atau gunakan ekstensi **Live Server** di Visual Studio Code.

### Modul 07–10

1. Jalankan **Apache** dan **MySQL** melalui Laragon.
2. Letakkan project di folder `C:\laragon\www\`.
3. Buka latihan PHP melalui browser. Contoh Latihan 5 Modul 07:

   `http://localhost/2405101084_5E/Modul%2007/Praktikum/Latihan5.php`

4. Untuk Modul 10, impor file [database.sql](./Modul%2010/Praktikum/database.sql) ke MySQL. File tersebut membuat database `akademik`, tabel `mahasiswa`, serta data awal.
5. Buka halaman CRUD Modul 10:

   `http://localhost/2405101084_5E/Modul%2010/Praktikum/`

> Konfigurasi koneksi database Modul 10 berada di [Modul 10/Praktikum/koneksi.php](./Modul%2010/Praktikum/koneksi.php). Konfigurasi default Laragon menggunakan host `localhost`, user `root`, dan password kosong.

## Struktur Repository

```text
modul1/ sampai modul3/     # Praktikum HTML
Modul 04/ sampai Modul 06/ # Praktikum CSS dan JavaScript
Modul 07/                  # Praktikum PHP
Modul 08/ sampai Modul 10/ # Praktikum PHP dan MySQL
```

## Referensi

- Modul praktikum dari dosen pengampu
- [Dokumentasi HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [Dokumentasi CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [Dokumentasi PHP](https://www.php.net/docs.php)
- [Dokumentasi MySQL](https://dev.mysql.com/doc/)
