# Modul 13: Variabel Statis dan Variabel Instance

Project ini berisi contoh dan latihan Python tentang **variabel instance** dan **variabel statis** (juga disebut *class variable*). Penjelasan ini dibuat untuk membantu pemula memahami perbedaan keduanya dan cara menggunakannya dalam pemrograman berorientasi objek (OOP).

## Tujuan pembelajaran

Setelah mempelajari project ini, kamu diharapkan dapat:

- memahami hubungan antara kelas (*class*) dan objek (*instance*);
- membedakan data milik satu objek dengan data yang dipakai bersama;
- menggunakan `self` di dalam method instance;
- menggunakan variabel statis untuk menyimpan data bersama atau statistik;
- mengenali `@staticmethod` dan `@classmethod`.

## Konsep singkat

Kelas dapat dibayangkan sebagai cetakan, sedangkan objek adalah benda yang dibuat dari cetakan tersebut.

- **Variabel instance** menyimpan data khusus untuk satu objek. Contohnya, nama dan gaji setiap karyawan. Biasanya ditulis dengan `self`, seperti `self.nama`.
- **Variabel statis** (variabel kelas) menyimpan data yang berada pada kelas dan dapat digunakan bersama oleh objek-objeknya. Contohnya, jumlah mahasiswa atau nama perusahaan. Biasanya ditulis langsung di dalam kelas, seperti `jumlah_mahasiswa = 0`, dan diakses dengan `NamaKelas.jumlah_mahasiswa`.

Contoh sederhana:

```python
class Mahasiswa:
    jumlah_mahasiswa = 0

    def __init__(self, nama):
        self.nama = nama
        Mahasiswa.jumlah_mahasiswa += 1
```

Setiap mahasiswa memiliki `nama` sendiri, tetapi semua objek berbagi hitungan `jumlah_mahasiswa`.

> Jika sebuah atribut kelas diubah lewat objek, misalnya `objek.nama_atribut = nilai`, Python dapat membuat atribut khusus pada objek tersebut. Untuk mengubah nilai bersama di kelas, gunakan `NamaKelas.nama_atribut = nilai`.

## Isi project

| File | Materi |
|---|---|
| `VariabelStatis.py` | Contoh variabel statis `jumlah_roda` pada kelas `Mobil`. |
| `VariabelInstance.py` | Contoh data khusus objek, seperti merek dan warna mobil. |
| `AksesStaticVariable_InstanceVariable.py` | Contoh penghitung jumlah mahasiswa dan nama masing-masing mahasiswa. |
| `StudiKasus.py` | Contoh variabel bersama dan variabel instance pada data pegawai. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Contoh variabel statis `pi` serta method statis untuk menghitung lingkaran. |
| `Latihan.py` | Program menu untuk menambah buku dan menampilkan statistik harga buku. |
| `Tugas.py` | Program menu sederhana untuk mengelola karyawan dan informasi perusahaan. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder project, lalu jalankan file yang ingin dipelajari. Contoh di Windows:

```powershell
python VariabelStatis.py
```

Untuk file lain, ganti nama berkasnya, misalnya:

```powershell
python AksesStaticVariable_InstanceVariable.py
```

Pada beberapa komputer, perintah yang digunakan adalah `py`:

```powershell
py VariabelStatis.py
```

File `Latihan.py` dan `Tugas.py` menampilkan menu dan meminta input. Jalankan file tersebut di terminal, masukkan nomor pilihan, lalu ikuti petunjuk yang tampil. Pilih opsi keluar untuk mengakhiri program.

## Urutan belajar yang disarankan

1. Baca `VariabelStatis.py` dan `VariabelInstance.py` untuk melihat perbedaan dasar.
2. Lanjutkan ke `AksesStaticVariable_InstanceVariable.py` untuk melihat bagaimana jumlah objek dihitung.
3. Pelajari `StudiKasus.py` dan perhatikan perbedaan mengubah atribut melalui kelas dan melalui objek.
4. Baca `ImplementasiStaticVariabledanPenggunaannya.py` untuk mengenal `@staticmethod`.
5. Jalankan `Latihan.py` dan `Tugas.py` untuk mencoba contoh yang menerima input.

## Catatan

Project ini merupakan bahan belajar. Contoh program dibuat sederhana agar konsep OOP lebih mudah dipahami; validasi input dan penanganan kesalahan belum menjadi fokus utama.
