03: Konfigurasi Aplikasi Menggunakan Berkas .ini

📄Pendahuluan

Langkah ini memperkenalkan konsep pemisahan konfigurasi aplikasi dari kode melalui penggunaan berkas konfigurasi .ini. Ini adalah praktik unggulan dalam Pyramid yang memungkinkan pengelolaan setting aplikasi dan server secara terpisah. Kita akan memanfaatkan command pserve milik Pyramid untuk menjalankan aplikasi, yang akan membaca dan mem-bootstrap aplikasi berdasarkan berkas .ini.

Konsep entry point dari Setuptools (pada setup.py) digunakan untuk memberitahu Pyramid di mana menemukan pabrik aplikasi WSGI.

🎯 Tujuan Pembelajaran
1. Memodifikasi setup.py untuk mendefinisikan entry point ke aplikasi WSGI.
2. Membuat berkas konfigurasi .ini untuk mengatur aplikasi dan server.
3. Menjalankan aplikasi menggunakan perintah pserve.
4. Memindahkan kode bootstrap aplikasi ke __init__.py paket.

🛠️ Prosedur Implementasi
1. Persiapan Direktori
Salin hasil dari langkah sebelumnya dan masuk ke direktori baru
2. Modifikasi setup.py (Menambahkan Entry Point)
Tambahkan bagian entry_points ke dalam fungsi setup() pada berkas ini/setup.py. Entry point ini mendefinisikan lokasi fungsi factory aplikasi WSGI kita (tutorial:main).
3. Instalasi Ulang Proyek
Instalasi ulang diperlukan untuk mendaftarkan entry point yang baru ditambahkan
4. Pembuatan Berkas Konfigurasi (development.ini)
Buat berkas ini/development.ini yang berfungsi untuk bootstrapping aplikasi dan konfigurasi server
5. Refaktorisasi Kode ke __init__.py
Pindahkan logika startup aplikasi dari app.py ke fungsi main di ini/tutorial/__init__.py. Fungsi main ini akan menjadi factory aplikasi yang dipanggil oleh pserve.
6. Pembersihan dan Eksekusi
Hapus berkas app.py yang tidak lagi digunakan dan jalankan aplikasi menggunakan pserve

🧐 Analisis Proses Bootstrap
Perintah pserve membaca development.ini dan memprosesnya:

1. Pengambilan Aplikasi: pserve mencari section [app:main] dan menemukan use = egg:tutorial.
2. Pencarian Entry Point: Berdasarkan setup.py, entry point main = tutorial:main memberitahu pserve untuk mencari fungsi main di dalam paket tutorial.
3. Inisialisasi Aplikasi: Fungsi main di tutorial/__init__.py dipanggil. Argumen **settings (nilai dari [app:main]) diteruskan ke Configurator. Fungsi ini kemudian mengembalikan objek aplikasi WSGI.
4. Konfigurasi Server: Section [server:main] mengonfigurasi server WSGI (Waitress) dan port (listen = localhost:6543).

Penggunaan flag --reload pada pserve sangat berguna dalam pengembangan karena secara otomatis mendeteksi perubahan pada berkas kode atau konfigurasi dan me-restart aplikasi.

💡 Diskusi Tambahan (Extra Credit)
1. Mengganti Konfigurasi .ini dengan Kode Python
Ya, dimungkinkan untuk melakukan bootstrap aplikasi Pyramid sepenuhnya menggunakan kode Python tanpa berkas .ini. Pendekatan ini disebut imperatif atau mandiri (standalone). Dalam kasus tersebut, pserve tidak digunakan, dan server WSGI (misalnya Waitress) harus dipanggil dan dikonfigurasi secara eksplisit dalam script Python, mirip dengan Langkah 01.

2. Penggunaan Berkas Konfigurasi .ini Berganda
Ya, proyek umumnya memiliki beberapa berkas konfigurasi .ini, misalnya:

development.ini (untuk lingkungan testing lokal, mengaktifkan debugger).

production.ini (untuk deployment publik, menonaktifkan debugger dan menggunakan server yang lebih kuat). Ini dilakukan untuk memisahkan setting lingkungan yang berbeda (misalnya database URL, logging level, caching behavior) tanpa mengubah kode aplikasi inti.

3. Resolusi Entry Point tutorial:main
Entry point pada setup.py (tutorial:main) tidak perlu menyebutkan __init__.py karena Python secara implisit mencari berkas __init__.py ketika merujuk ke paket (tutorial). Sintaks paket:objek dalam entry point Setuptools berarti "cari objek bernama objek di dalam modul utama paket (__init__.py) atau modul lain yang disebut secara eksplisit."

4. Tujuan dari **settings dalam main(global_config, **settings)
** (Bintang Ganda): Merupakan operator unpacking Python yang mengumpulkan semua argumen kata kunci yang tersisa (keyword arguments) dan menyajikannya sebagai sebuah kamus (dictionary).

settings: Variabel ini menampung kamus dari semua key-value pair yang ada di bawah section [app:main] dalam berkas .ini (selain key use).

Tujuan: Memungkinkan Pyramid (Configurator) untuk dikonfigurasi dengan setting yang dibaca dari berkas .ini. Misalnya, jika kita menambahkan debug = true di bawah [app:main], key 'debug' dengan value 'true' akan tersedia dalam kamus settings.