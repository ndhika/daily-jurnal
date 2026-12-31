# My Daily Journal — Tugas 13 (Git & GitHub + Web Hosting InfinityFree)

Aplikasi web **My Daily Journal** berbasis PHP & MySQL (lanjutan dari Tugas 12 dengan CRUD Artikel, autentikasi admin, dan pencarian data *real-time* menggunakan jQuery lokal `jquery-4.1.0.min.js`) yang disiapkan untuk **Set Up Git & GitHub** serta **Web Hosting di InfinityFree**.

**Identitas:**
- **Nama:** Andhika Hisyam M Rafi
- **NIM:** A11.2025.16251
- **Mata Kuliah:** Pemrograman Berbasis Web

---

## Struktur File

```text
tugas13/
├── img/                   # Aset gambar & folder target upload artikel
├── admin.php              # Layout & routing halaman admin (?page=dashboard / ?page=article)
├── article.php            # Halaman CRUD artikel, search box, modal tambah, & script AJAX
├── article_search.php     # Endpoint AJAX pencarian artikel & highlight keyword
├── dashboard.php          # Ringkasan jumlah data admin
├── index.php              # Halaman utama publik
├── jquery-4.1.0.min.js    # Library jQuery v4.1.0 lokal
├── koneksi.php            # Konfigurasi koneksi MySQL (default localhost; sesuaikan di hosting)
├── login.php              # Halaman & proses login admin ("Welcome to My Daily Journal")
├── logout.php             # Proses logout & hapus session
├── upload_foto.php        # Fungsi validasi & upload gambar artikel
└── webdailyjournal.sql    # Skema tabel & seed data (siap import di localhost & InfinityFree)
```

---

## 1. Set Up dengan Git & GitHub

Repository lokal pada folder `tugas13/` sudah diinisialisasi di branch `main` dengan riwayat commit sesuai modul:
1. `first commit`
2. `ubah judul form login` (mengubah teks judul card pada `login.php` menjadi `Welcome to My Daily Journal`)

Untuk menghubungkan dan mengunggah ke repository GitHub baru:
1. Buat repository baru yang bersifat **Public** di GitHub (misalnya `dailyjournal`).
2. Jalankan perintah berikut di dalam folder `tugas13/`:
   ```powershell
   git remote add origin https://github.com/USERNAME/dailyjournal.git
   git push -u origin main
   ```

---

## 2. Web Hosting di InfinityFree (`www.infinityfree.com`)

1. Daftar / login ke [infinityfree.com](https://www.infinityfree.com), verifikasi email, lalu buat akun hosting gratis (*Free*) dan pilih subdomain.
2. Buka **File Manager** → masuk ke folder `htdocs/`:
   - Upload seluruh file `.php`, `jquery-4.1.0.min.js`, dan file lainnya secara bertahap (hindari memilih semua file sekaligus agar upload tidak gagal).
   - Buat folder baru bernama `img`, lalu masuk ke `htdocs/img/` dan upload seluruh file gambar dari folder `img/`.
3. Buka **Control Panel** → **MySQL Databases**:
   - Buat database baru (misalnya `if0_xxxxxxxx_webdailyjournal`).
   - Catat **MySQL DB Name**, **MySQL User Name**, **MySQL Host Name**, dan **MySQL Password** (password vPanel pada halaman Accounts).
   - Klik tombol **Admin** (phpMyAdmin) → tab **Import** → pilih `webdailyjournal.sql` → klik **Go**. *(File `webdailyjournal.sql` sudah disesuaikan tanpa `CREATE DATABASE`/`USE` agar tidak terkena error akses di InfinityFree.)*
4. Kembali ke **File Manager** → edit file `htdocs/koneksi.php` dengan detail database InfinityFree (pastikan tidak ada spasi berlebih di dalam nilai variabel), lalu klik **Save**:
   ```php
   $servername = "sqlXXX.infinityfree.com";
   $username = "if0_xxxxxxxx";
   $password = "PASSWORD_VPANEL_ANDA";
   $db = "if0_xxxxxxxx_webdailyjournal";
   ```
   *(Jangan commit password hosting ke repository GitHub publik.)*
5. Buka URL domain Anda untuk menguji halaman utama, login (`admin` / `123456`), CRUD artikel, dan live search AJAX.
