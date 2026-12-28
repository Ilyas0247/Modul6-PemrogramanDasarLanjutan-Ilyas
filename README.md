# Modul 6 - Pemrograman Dasar Lanjutan

Kumpulan program Python untuk mempelajari beberapa cara menyusun program: prosedural, menggunakan fungsi, dan berorientasi objek (OOP). Contohnya menghitung luas segitiga serta menghitung total gaji karyawan berdasarkan performa.

## Daftar program

| File | Materi | Gambaran |
| --- | --- | --- |
| `Prosedural.py` | Pemrograman prosedural | Meminta alas dan tinggi, menghitung luas segitiga, lalu menampilkan hasil. Fungsi dipanggil dua kali sehingga program meminta masukan dua kali. |
| `Fungsional.py` | Fungsi dan nilai kembalian | Memisahkan fungsi untuk meminta masukan dari fungsi untuk menghitung luas. Hasil perhitungan dikembalikan menggunakan `return`. |
| `OOP.py` | Pemrograman berorientasi objek | Membuat kelas `Segitiga` yang menyimpan alas dan tinggi serta memiliki metode untuk menghitung luas. |
| `ProgramManajemenKaryawan.py` | Kelas, objek, atribut, dan metode | Membuat objek karyawan dan menghitung total gaji. Karyawan dengan performa baik mendapat bonus tahunan. |

## Konsep yang dipelajari

- **Variabel** menyimpan nilai, misalnya `alas`, `tinggi`, dan `gaji`.
- **Fungsi** mengelompokkan instruksi agar tugas tertentu dapat dilakukan atau digunakan kembali.
- **Parameter** adalah nilai yang diberikan kepada fungsi, misalnya alas dan tinggi pada fungsi perhitungan luas.
- **`return`** mengirim hasil fungsi agar dapat digunakan oleh bagian program lain. Berbeda dengan `print()`, yang hanya menampilkan informasi ke layar.
- **Tipe data dan konversi input:** `input()` menghasilkan teks. Gunakan `float()` untuk mengubahnya menjadi angka desimal atau `int()` untuk bilangan bulat.
- **Percabangan `if` dan `else`** memilih tindakan berdasarkan kondisi, seperti pemberian bonus.
- **Kelas** adalah cetak biru untuk membuat objek. Objek menyimpan data dan dapat memiliki metode (fungsi milik kelas).
- **Atribut kelas** dapat digunakan bersama oleh objek-objek dari kelas tersebut, sedangkan **atribut objek/instance** menyimpan data milik masing-masing objek.

## Cara menjalankan

Pastikan Python 3 sudah terpasang. Buka terminal di folder project, lalu jalankan salah satu file:

```bash
python Prosedural.py
python Fungsional.py
python OOP.py
python ProgramManajemenKaryawan.py
```

Pada Windows, perintah `py` juga dapat digunakan, misalnya `py OOP.py`.

Jalankan satu file setiap kali. Beberapa program meminta masukan melalui terminal:

- Program luas segitiga meminta nilai alas dan tinggi.
- Program karyawan meminta nama, jabatan, gaji, serta jawaban `yes` atau `no` untuk performa.
- Masukkan angka ketika program meminta ukuran atau gaji. Pada program karyawan, jawaban selain `yes` dianggap sebagai performa yang tidak baik.

## Rumus luas segitiga

Program-program luas segitiga menggunakan rumus:

```text
luas = 0.5 × alas × tinggi
```

Contohnya, segitiga dengan alas `5` dan tinggi `10` memiliki luas `25`.

## Catatan belajar

Pada `Fungsional.py`, fungsi perhitungan mengembalikan hasil menggunakan `return`, sehingga hasilnya bisa dicetak, disimpan, atau diproses lagi. Program ini tetap menggunakan `input()` dan `print()` untuk berinteraksi dengan pengguna; contoh tersebut berfokus pada pemisahan fungsi, bukan pemrograman fungsional murni.

Program-program ini merupakan contoh dasar untuk latihan. Validasi masukan, seperti menolak nilai negatif atau menangani teks ketika diharapkan angka, belum diterapkan.

## Repository

[Modul6-PemrogramanDasarLanjutan-Ilyas](https://github.com/Ilyas0247/Modul6-PemrogramanDasarLanjutan-Ilyas)
