01: Aplikasi Web Berkas Tunggal (Single-File Web Applications)

📄Pendahuluan
Langkah ini bertujuan untuk memperkenalkan cara termudah memulai pengembangan dengan framework Pyramid, yaitu melalui modul berkas tunggal (single-file module). Pendekatan ini menghilangkan kebutuhan akan struktur paket Python dan machinery setup lainnya, menekankan kapabilitas Pyramid sebagai microframework sekaligus full-stack framework.

Pyramid dirancang untuk beroperasi sebagai modul tunggal yang dapat dieksekusi langsung, sambil tetap mematuhi standar WSGI (Web Server Gateway Interface)—standar Python yang mendefinisikan interaksi antara aplikasi web dan server.

🎯 Tujuan Pembelajaran
1. Mendapatkan aplikasi web Pyramid yang berjalan dengan konfigurasi minimum.
2. Membangun basis pengetahuan yang kuat untuk menambahkan kompleksitas secara bertahap.
3. Memahami konsep dasar WSGI apps, Request, View, dan Response.

🛠️ Prosedur Implementasi

1. Pembentukan Direktori
Buatlah direktori untuk langkah ini di lingkungan kerja Anda (~/projects/quick_tutorial)
2. Pembuatan Berkas Aplikasi (app.py)
Salin kode ke dalam berkas app.py
3. Eksekusi Aplikasi
Jalankan berkas aplikasi dari virtual environment Anda
4. Verifikasi
Akses aplikasi pada peramban web

Konsep Application Configuration yang diatur oleh Configurator adalah ide fundamental dalam Pyramid untuk membangun aplikasi dari bagian-bagian yang terkopel secara longgar (loosely-coupled parts).

💡 Diskusi Tambahan
1. Perbedaan Sintaks print
Penggunaan print('Incoming request') menunjukkan bahwa kode ini ditujukan untuk Python 3, di mana print berfungsi sebagai function yang memerlukan tanda kurung. Sintaks print 'Incoming request' adalah sintaks statement yang digunakan pada Python 2.

2. Pengembalian Nilai dari Fungsi View
Fungsi View harus mengembalikan objek pyramid.response.Response atau nilai yang dapat diubah secara otomatis menjadi Response melalui mekanisme renderer. Mengembalikan string HTML atau tipe data primitif lainnya secara langsung (tanpa renderer) akan menyebabkan kesalahan eksekusi.

3. Dasar dari WSGI
Singkatan GI dalam WSGI (Web Server Gateway Interface) adalah Gateway Interface. Standar ini dimodelkan setelah standar web sebelumnya, yaitu CGI (Common Gateway Interface).