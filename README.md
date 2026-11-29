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
