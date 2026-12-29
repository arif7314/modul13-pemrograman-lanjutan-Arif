# Modul 13: Variabel Statis dan Variabel Instance

Folder ini berisi contoh program Python untuk mempelajari variabel yang dimiliki bersama oleh sebuah class dan variabel yang dimiliki oleh masing-masing objek. Penjelasan ini dibuat sebagai panduan awal untuk memahami kode di setiap file.

## Tujuan Pembelajaran

Setelah mempelajari contoh-contoh di folder ini, kamu diharapkan dapat:

- membedakan variabel class (sering disebut variabel statis) dan variabel instance;
- memahami cara membuat objek dari sebuah class;
- mengetahui kapan menggunakan `@classmethod` dan `@staticmethod`; dan
- melihat penerapan konsep tersebut dalam program sederhana.

## Konsep Dasar

Dalam Python, **class** adalah cetak biru untuk membuat objek. Misalnya, class `Mobil` bisa digunakan untuk membuat objek `mobil1` dan `mobil2`.

### Variabel instance

Variabel instance adalah data yang berbeda untuk setiap objek. Variabel ini biasanya dibuat dengan `self` di dalam `__init__`:

```python
class Mobil:
    def __init__(self, merek):
        self.merek = merek
```

Setiap mobil dapat memiliki `merek` yang berbeda.

### Variabel class

Variabel class ditulis di dalam class, tetapi di luar method. Variabel ini dapat digunakan bersama oleh semua objek dari class tersebut:

```python
class Mobil:
    jumlah_roda = 4
```

Pada contoh ini, `jumlah_roda` berlaku untuk class `Mobil`. Untuk mengubah nilai bersama, akses melalui nama class, misalnya `Mobil.jumlah_roda`.

### Method class dan method statis

- Method dengan `@classmethod` menerima class sebagai parameter pertama, biasanya bernama `cls`. Method ini cocok untuk membaca atau memperbarui data bersama.
- Method dengan `@staticmethod` tidak menerima `self` atau `cls` secara otomatis. Method ini cocok untuk fungsi yang berhubungan dengan class, tetapi tidak memerlukan data objek.

## Isi Folder

| File | Yang dipelajari |
| --- | --- |
| `VariabelStatis.py` | Variabel class `jumlah_roda` dan variabel instance `merek`. |
| `VariabelInstance.py` | Atribut instance, termasuk atribut `warna` yang diberikan kepada setiap objek. |
| `AksesStaticVariable_InstanceVariable.py` | Contoh jumlah objek mahasiswa dan nama yang berbeda untuk setiap mahasiswa. |
| `StudiKasus.py` | Perubahan variabel class dan perbedaan ketika atribut dibuat pada satu objek saja. |
| `Latihan.py` | Variabel class dan `@staticmethod` untuk menghitung luas serta keliling lingkaran. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Menu interaktif untuk menghitung jumlah dan rata-rata harga buku. |
| `Tugas.py` | Menu interaktif untuk mengelola karyawan, jumlah karyawan, dan total gaji perusahaan. |

## Cara Menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```bash
python VariabelStatis.py
```

Ganti `VariabelStatis.py` dengan nama file lain yang ingin dicoba. Di Windows, jika perintah `python` tidak dikenali, coba:

```bash
py VariabelStatis.py
```

File `Tugas.py` dan `ImplementasiStaticVariabledanPenggunaannya.py` menampilkan menu. Ikuti pertanyaan di terminal dan masukkan pilihan yang tersedia. File-file lainnya dapat langsung dijalankan untuk melihat contoh dan hasilnya.

## Cara Belajar yang Disarankan

1. Mulai dari `VariabelStatis.py` dan `VariabelInstance.py`.
2. Perhatikan perbedaan nilai yang disimpan pada class dan pada tiap objek.
3. Lanjutkan ke `StudiKasus.py` untuk melihat efek mengubah atribut melalui class atau objek.
4. Pelajari `Latihan.py`, lalu coba menu buku dan karyawan.
5. Ubah nilai atau tambahkan objek, kemudian jalankan kembali program untuk mengamati hasilnya.

> Catatan: Pada program menu, masukkan angka sesuai pilihan yang ditampilkan. Program-program ini merupakan contoh pembelajaran dan menggunakan data sementara selama program berjalan.
