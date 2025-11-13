02: Pengemasan Python untuk Aplikasi Pyramid (Python Packages for Pyramid Applications)

📄Pendahuluan
Langkah ini mentransformasi aplikasi Hello World sebelumnya menjadi paket Python (Python Package) minimal di dalam sebuah proyek Python (Python Project) minimal. Pendekatan ini adalah praktik standar dalam pengembangan Python modern, memungkinkan modularitas, manajemen dependensi, dan kemudahan instalasi.

Sebuah paket Python adalah kumpulan modul yang diletakkan dalam direktori yang mengandung berkas khusus bernama __init__.py. Paket ini kemudian dapat dibundel dan dipasang melalui rantai peralatan (toolchain) yang berpusat pada berkas setup.py.

🎯 Tujuan Pembelajaran
1. Menciptakan direktori "paket" Python dengan berkas __init__.py.
2. Menyiapkan "proyek" Python minimum dengan membuat berkas setup.py.
3. Memasang proyek ini dalam mode pengembangan (development mode).

🛠️ Prosedur Implementasi
1. Pembentukan Direktori Proyek
Pindah ke direktori utama tutorial dan buat direktori
2. Konfigurasi Proyek (setup.py)
Buat berkas package/setup.py dan masukkan definisi berikut. Berkas ini berfungsi untuk mendefinisikan metadata proyek dan dependensi yang diperlukan.
3. Instalasi Proyek dan Pembentukan Paket
Pasang proyek dalam mode pengembangan (editable mode yang ditandai dengan -e) dan buat direktori untuk paket Python inti
4. Inisialisasi Paket (tutorial/__init__.py)
Buat direktori tutorial menjadi paket Python dengan menambahkan berkas inisialisasi kosong
5. Pembuatan Berkas Aplikasi (tutorial/app.py)
Salin logika aplikasi view dari langkah sebelumnya ke dalam berkas package/tutorial/app.py
6. Eksekusi dan Verifikasi
Jalankan aplikasi WSGI menggunakan script dari dalam paket

🧐 Analisis
Perubahan utama dalam langkah ini adalah strukturisasi proyek:

1. Proyek: Direktori package kini menjadi proyek yang dikelola oleh setup.py. Berkas setup.py mendefinisikan dependensi (pyramid, waitress) yang diperlukan.
2. Instalasi Pengembangan: Perintah pip install -e . memasang proyek dalam mode pengembangan lokal (local editable mode). Ini memungkinkan perubahan kode dalam direktori tutorial langsung terdeteksi tanpa perlu instalasi ulang.
3. Paket: Direktori tutorial kini diakui sebagai paket Python berkat keberadaan __init__.py.

Meskipun logika aplikasi inti (app.py) tetap sama, pengemasan ini menyediakan unit pengembangan yang terorganisasi dan skalabel, yang merupakan praktik umum dalam ekosistem Python modern.