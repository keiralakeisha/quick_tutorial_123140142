📄 07: Penanganan Web Dasar dengan Views
Pendahuluan
Langkah ini berfokus pada organisasi kode dengan memisahkan fungsi View ke dalam modul khusus, yang merupakan praktik standar dalam pengembangan Pyramid. Selain itu, kita beralih dari konfigurasi view secara imperatif (config.add_view) ke konfigurasi deklaratif menggunakan Python Decorators (@view_config), serta menambahkan view dan route baru.

Prosedur Implementasi
1. Pembagian Kode
Pembuatan Modul views.py: Fungsi view dipindahkan ke views/tutorial/views.py. Setiap fungsi view (misalnya home dan hello) kini didekorasi dengan @view_config.

Penggunaan Decorator: pyramid.view.view_config digunakan untuk menghubungkan fungsi view ke route yang telah didefinisikan (misalnya, @view_config(route_name='home')).

Python

# views/tutorial/views.py
from pyramid.response import Response
from pyramid.view import view_config

@view_config(route_name='home')
def home(request):
    return Response('<body>Visit <a href="/howdy">hello</a></body>')

@view_config(route_name='hello')
def hello(request):
    return Response('<body>Go back <a href="/">home</a></body>')
2. Konfigurasi __init__.py
Logika startup di tutorial/__init__.py disederhanakan dan menggunakan metode config.scan() untuk secara otomatis menemukan dan mendaftarkan semua fungsi view yang didekorasi di dalam modul target.

Python

# tutorial/__init__.py
from pyramid.config import Configurator

def main(global_config, **settings):
    config = Configurator(settings=settings)
    # 1. Menambahkan dua Route
    config.add_route('home', '/')
    config.add_route('hello', '/howdy')
    # 2. Scanning: Otomatis mendaftarkan views dari views.py
    config.scan('.views')
    return config.make_wsgi_app()
3. Pengujian
Berkas tests.py diperbarui dengan dua unit test dan dua functional test baru untuk memvalidasi fungsionalitas view home (URL /) dan hello (URL /howdy), memastikan bahwa keduanya mengembalikan respons sukses (status 200) dan mengandung body HTML yang relevan.

Aplikasi dijalankan dengan pserve setelah instalasi ulang untuk memastikan scan berhasil mendeteksi views baru.

Analisis Konfigurasi
Konfigurasi Deklaratif vs. Imperatif:

Imperatif (Sebelumnya): Menggunakan config.add_view(fungsi_view, route_name='nama_route') di dalam main().

Deklaratif (Sekarang): Menggunakan @view_config(route_name='nama_route') tepat di atas definisi fungsi.

Kedua pendekatan menghasilkan konfigurasi akhir yang identik, sehingga pemilihan adalah masalah preferensi gaya. Konfigurasi deklaratif dianggap lebih ringkas dan logis karena view dan registrasinya berada di tempat yang sama.

Diskusi Tambahan (Extra Credit)
Makna Tanda Titik (.) dalam .views:

Tanda titik (.) dalam config.scan('.views') menandakan impor relatif. Dalam konteks paket Python (tutorial), .views merujuk pada modul views.py yang berada di dalam paket yang sama (tutorial). Ini adalah praktik yang direkomendasikan untuk memastikan kode tetap portabel dan independen dari lokasi instalasi paket.

Keunggulan assertIn dibandingkan assertEqual dalam Pengujian Respons:

assertEqual(a, b): Mengharuskan a dan b sama persis.

assertIn(needle, haystack): Hanya mengharuskan needle (jarum) ada di dalam haystack (tumpukan jerami).

Dalam pengujian body respons HTTP:

Body respons seringkali mengandung whitespace atau elemen lain yang mungkin tidak terduga atau tidak relevan (misalnya header atau script injeksi dari debugtoolbar).

Menggunakan assertIn jauh lebih baik karena kita hanya perlu memvalidasi keberadaan kontrak kunci (misalnya, tag <h1> yang berisi teks spesifik) tanpa harus memvalidasi setiap karakter pada keseluruhan body HTML.