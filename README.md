# Lab9Web
Analisis Hasil Praktikum 9 – PHP Modular
1. Bagian mana yang digunakan bersama oleh semua halaman?

Bagian yang digunakan bersama oleh semua halaman adalah header.php dan footer.php. File header.php berisi bagian awal HTML, judul aplikasi, dan navigasi, sedangkan footer.php berisi bagian penutup halaman dan informasi hak cipta.

2. Apa yang terjadi jika teks navigasi diubah pada header.php?

Jika teks navigasi diubah pada header.php, maka perubahan tersebut akan otomatis tampil pada semua halaman yang menggunakan file header.php, seperti Home, Tentang, dan Kontak. Jadi, kita tidak perlu mengubah navigasi satu per satu.

3. Mengapa konten halaman tidak diletakkan seluruhnya di header.php?

Karena setiap halaman memiliki isi atau konten yang berbeda. Dengan memisahkan konten ke dalam file masing-masing, seperti home.php, about.php, dan kontak.php, aplikasi menjadi lebih terstruktur, mudah dikelola, dan tidak terjadi pengulangan konten.

4. Apa manfaat menggunakan require_once dibanding menyalin kode header ke setiap halaman?

require_once bermanfaat untuk memanggil file yang dibutuhkan tanpa harus menyalin kode yang sama ke setiap halaman. Selain itu, file hanya akan dimuat satu kali sehingga menghindari pemanggilan berulang. Kode menjadi lebih singkat, rapi, mudah diperbaiki, dan efisien.

INTEGRASI APLIKASI DATABASE DENGAN MODULARISASI PHP
A. Tujuan Praktikum
Memahami konsep modularisasi pada aplikasi PHP.
Memisahkan kode program berdasarkan fungsi dan kegunaannya.
Menggunakan router untuk mengatur navigasi halaman.
Membuat tampilan aplikasi yang konsisten.
Mengintegrasikan kembali fitur CRUD dengan struktur folder yang lebih terorganisir.
B. Dasar Teori
Modularisasi merupakan teknik pemrograman dengan membagi aplikasi menjadi beberapa bagian atau modul berdasarkan fungsinya. Dalam PHP, modularisasi dapat dilakukan dengan memisahkan konfigurasi database, tampilan, fungsi umum, dan halaman CRUD ke dalam folder yang berbeda.

Router adalah sistem yang digunakan untuk mengatur perpindahan halaman melalui satu file utama, yaitu index.php. Dengan modularisasi, kode program menjadi lebih rapi, mudah dipahami, dan mudah dikembangkan.

C. Alat dan Bahan
Laptop atau komputer.
XAMPP.
Visual Studio Code.
Browser.
Database MySQL.
Project CRUD dari praktikum sebelumnya.
D. Langkah-Langkah Praktikum
Menyalin project CRUD dari praktikum sebelumnya menjadi project baru tanpa mengubah project asli.
Membuat folder config, views, helpers, modules, dan assets di dalam project baru.
Memindahkan konfigurasi koneksi database ke file config/database.php.
Memindahkan bagian header dan navigasi ke views/header.php, serta bagian footer ke views/footer.php.
Membuat file helpers/functions.php untuk menyimpan fungsi umum seperti validasi input, pengamanan output, dan format tanggal.
Memindahkan seluruh halaman CRUD pengguna ke dalam folder modules/user/.
Membuat file index.php sebagai router untuk mengatur halaman yang dapat diakses.
Mengubah seluruh tautan navigasi dan tombol aksi menggunakan format index.php?page=....
Menjalankan aplikasi melalui XAMPP dan menguji seluruh fitur CRUD untuk memastikan aplikasi berjalan dengan baik.
E. Hasil Praktikum
Setelah proses modularisasi selesai, aplikasi CRUD memiliki struktur folder yang lebih terorganisir. Konfigurasi database berada di folder config, tampilan berada di folder views, fungsi umum berada di folder helpers, dan halaman CRUD berada di folder modules/user.

Navigasi halaman sudah menggunakan router melalui index.php, sehingga seluruh halaman dapat diakses melalui satu file utama. Tampilan aplikasi juga menggunakan header, navigasi, dan footer yang sama.

F. Kesimpulan
Berdasarkan praktikum yang telah dilakukan, dapat disimpulkan bahwa modularisasi membantu membuat struktur aplikasi PHP menjadi lebih rapi dan terorganisir. Pemisahan konfigurasi database, tampilan, fungsi umum, dan halaman CRUD memudahkan proses pengelolaan program.

Penggunaan router juga mempermudah navigasi antarhalaman karena seluruh halaman diatur melalui satu file utama, yaitu index.php. Dengan demikian, aplikasi CRUD menjadi lebih mudah dipelihara dan dikembangkan.

G. Dokumentasi
Lampirkan screenshot hasil praktikum berikut:

Struktur folder project modular.
File config/database.php.
File views/header.php dan views/footer.php.
File helpers/functions.php.
File router index.php.
Tampilan halaman data pengguna.
Tampilan form tambah dan edit pengguna.
Bukti proses tambah, edit, dan hapus data berhasil.
<img width="729" height="478" alt="Screenshot 2026-11-29 162810" src="https://github.com/user-attachments/assets/71a49441-52e4-48aa-a314-713c3b3aac5c" />
<img width="384" height="114" alt="Screenshot 2026-11-29 162640" src="https://github.com/user-attachments/assets/23bdc9dc-0cb4-483b-81a5-fd8d3d7da383" />
<img width="300" height="154" alt="Screenshot 2026-11-29 163852" src="https://github.com/user-attachments/assets/14efdd95-f6c9-4b83-b0a6-42e592d23ed3" />
<img width="300" height="154" alt="Screenshot 2026-11-29 163852" src="https://github.com/user-attachments/assets/43d6ccc2-9ed1-4477-936a-da8fd3459d4b" />
<img width="479" height="238" alt="Screenshot 2026-11-29 201811" src="https://github.com/user-attachments/assets/376391ed-7800-41bd-8046-b592bbdfab2a" />
<img width="480" height="206" alt="Screenshot 2026-11-29 201825" src="https://github.com/user-attachments/assets/dc2d704b-6a1f-4ab4-85b7-62679b6fad1c" />
<img width="428" height="191" alt="Screenshot 2026-11-29 201841" src="https://github.com/user-attachments/assets/ed8f1f19-3849-4bde-8ab1-4ca80d843cb6" />
<img width="482" height="182" alt="Screenshot 2026-11-29 201853" src="https://github.com/user-attachments/assets/f25aae95-b715-4f3c-983d-d402ac5555e1" />
<img width="1600" height="523" alt="image" src="https://github.com/user-attachments/assets/ed66fe96-f551-44a0-a0da-15dab1813a77" />
<img width="1600" height="652" alt="image" src="https://github.com/user-attachments/assets/9aa08311-aa20-4ae9-b440-4025a9fc6269" />
<img width="660" height="971" alt="image" src="https://github.com/user-attachments/assets/676eae8e-8995-4137-bff6-5456af80d117" />
<img width="1600" height="577" alt="image" src="https://github.com/user-attachments/assets/b63fdde5-6a4a-439d-834f-623f8a9b192d" />
