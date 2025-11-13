📄 06: Pengujian Fungsional dengan WebTest
Pendahuluan
Langkah ini memperkenalkan pengujian fungsional (functional testing) sebagai pelengkap dari pengujian unit. Dalam pengembangan aplikasi web, penting untuk menguji seluruh mekanisme, termasuk templating dan konfigurasi full-stack. Kita akan menggunakan paket WebTest yang dirancang untuk mensimulasikan request HTTP penuh terhadap aplikasi WSGI tanpa perlu setup dan teardown HTTP server nyata, sehingga pengujian berjalan cepat.

Prosedur Instalasi dan Implementasi
Paket webtest ditambahkan ke dalam setup.py sebagai dependensi pengembangan (dev_requires):

Python

# Dalam setup.py
dev_requires = [
    # ... dependensi sebelumnya
    'webtest', 
]
# ...
Proyek kemudian diinstal ulang dengan spesifier [dev]: $VENV/bin/pip install -e ".[dev]".

Selanjutnya, sebuah class pengujian baru, TutorialFunctionalTests, ditambahkan ke tutorial/tests.py untuk menguji fungsionalitas end-to-end.

Python

class TutorialFunctionalTests(unittest.TestCase):
    def setUp(self):
        from tutorial import main
        # 1. Membuat WSGI Application secara mandiri menggunakan factory main
        app = main({}) 
        from webtest import TestApp
        # 2. Menginisialisasi WebTest dengan WSGI App
        self.testapp = TestApp(app)

    def test_hello_world(self):
        # 3. Mensimulasikan request GET ke URL '/'
        res = self.testapp.get('/', status=200) 
        # 4. Memastikan konten HTML tertentu terdapat dalam body respons
        self.assertIn(b'<h1>Hello World!</h1>', res.body) 
Pengujian dieksekusi menggunakan command pytest yang sama: $VENV/bin/pytest tutorial/tests.py -q.

Analisis Pengujian Fungsional
Pengujian fungsional ini mencapai end-to-end dengan langkah-langkah berikut:

Inisialisasi Aplikasi: Dalam metode setUp(), fungsi factory main() dari paket tutorial dipanggil untuk menghasilkan objek aplikasi WSGI secara mandiri (app = main({})).

Instansiasi TestApp: Objek WSGI aplikasi (app) diteruskan ke webtest.TestApp. Objek TestApp inilah yang bertindak sebagai klien simulasi, mampu melakukan request HTTP internal tanpa melalui network socket.

Simulasi Request: Metode self.testapp.get('/', status=200) mensimulasikan request GET ke root (/) dan secara implisit memverifikasi bahwa kode status yang dikembalikan adalah 200 (OK).

Verifikasi Konten: Assertion self.assertIn(b'<h1>Hello World!</h1>', res.body) memverifikasi bahwa body respons yang diterima dari simulasi full-stack benar-benar mengandung string HTML yang diharapkan.

Diskusi Tambahan (Extra Credit)
Mengapa menggunakan b'' dalam Pengujian Fungsional?

Dalam Python, penggunaan awalan b (misalnya, b'<h1>Hello World!</h1>') menunjukkan bahwa string tersebut adalah byte string.

Objek Response yang dikembalikan oleh aplikasi WSGI (termasuk yang disimulasikan oleh WebTest) sesuai dengan standar network protocol dan encoding HTTP, di mana body respons ditangani sebagai urutan byte, bukan string Unicode biasa.

Oleh karena itu, ketika membandingkan atau mencari konten dalam res.body, kita harus menggunakan format byte string agar assertion dapat dieksekusi dengan tepat dan benar.