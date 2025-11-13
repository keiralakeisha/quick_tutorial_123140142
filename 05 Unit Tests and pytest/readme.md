📄 05: Uji Unit dan pytest
Pendahuluan
Langkah ini berfokus pada pentingnya pengujian kode dalam pengembangan Python modern. Kita akan memperkenalkan pengujian unit (unit testing) untuk memastikan fungsionalitas kode Pyramid tetap konsisten dan benar seiring waktu. Untuk tujuan ini, kita akan menggunakan test runner pytest, yang populer di kalangan pengembang Python dan Pyramid karena kemudahan penggunaan dan fungsionalitasnya yang luas.

Prosedur Instalasi dan Penulisan Tes
Seperti langkah sebelumnya, pytest ditambahkan ke dalam list dependensi pengembangan (dev_requires) pada setup.py sebagai Setuptools Extra.

Python

# Dalam setup.py
dev_requires = [
    'pyramid_debugtoolbar',
    'pytest',
]
# ...
Proyek kemudian diinstal ulang dengan spesifier [dev] untuk menyertakan pytest: $VENV/bin/pip install -e ".[dev]".

Selanjutnya, sebuah unit test sederhana ditulis dalam unit_testing/tutorial/tests.py. Tes ini menggunakan framework unittest standar Python, diperkaya dengan helper dari pyramid.testing.

Python

import unittest
from pyramid import testing

class TutorialViewTests(unittest.TestCase):
    def setUp(self):
        # Setup untuk konfigurasi Pyramid
        self.config = testing.setUp()

    def tearDown(self):
        # Cleanup konfigurasi
        testing.tearDown()

    def test_hello_world(self):
        # Mengimpor view di dalam fungsi tes (lihat analisis)
        from tutorial import hello_world 

        # Membuat objek request tiruan (DummyRequest)
        request = testing.DummyRequest()
        # Memanggil view function
        response = hello_world(request)
        # Assertion: Memastikan kode status HTTP yang dikembalikan adalah 200 (OK)
        self.assertEqual(response.status_code, 200)
Tes dieksekusi menggunakan command pytest: $VENV/bin/pytest tutorial/tests.py -q.

Analisis Pengujian
Tes ini menguji fungsi view secara terisolasi. pyramid.testing.setUp() dan pyramid.testing.tearDown() (walaupun tidak mutlak diperlukan pada contoh sederhana ini) digunakan untuk menginisialisasi dan membersihkan registry Pyramid, memastikan lingkungan tes yang bersih. Tes ini membuat objek testing.DummyRequest—sebuah objek simulasi request web—dan memanggil hello_world() dengan request tiruan tersebut. Pengujian utama adalah self.assertEqual(response.status_code, 200), yang memvalidasi bahwa view memenuhi kontraknya untuk mengembalikan respons sukses.

Diskusi Tambahan (Extra Credit)
Menguji Body Respons (HTML): Untuk menguji konten HTML dari respons, dilakukan Assertion terhadap atribut response.body. Objek Response Pyramid menyimpan body sebagai byte string. Oleh karena itu, assertion dapat ditulis sebagai:

Python

self.assertIn(b'<h1>Hello World!</h1>', response.body) 
Penggunaan b'...' menunjukkan byte string untuk perbandingan yang akurat.

Impor dalam Metode Tes: Fungsi view hello_world diimpor di dalam metode test_hello_world (from tutorial import hello_world) daripada di tingkat modul. Praktik ini bertujuan untuk menjaga isolasi unit tes. Dengan mengimpor di dalam, kita memastikan bahwa setiap tes berfungsi sebagai unit independen dan meminimalkan efek samping (side effects) yang mungkin ditimbulkan oleh proses import di tingkat modul terhadap tes lain.