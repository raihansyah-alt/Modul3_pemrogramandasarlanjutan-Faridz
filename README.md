# Praktikum Modul 3 - Pemrograman Dasar Lanjutan

Kumpulan program praktikum Python untuk mempelajari **pengelolaan file teks (file handling)**. Contoh-contohnya memperlihatkan cara membaca, menulis, menambahkan isi, mengganti nama, dan menghapus file.

Materi ditujukan untuk pemula. Setiap program berdiri sendiri dan dapat dijalankan secara terpisah.

## Tujuan pembelajaran

Setelah mencoba program-program di folder ini, mahasiswa diharapkan memahami:

- Cara menentukan lokasi file dengan `pathlib.Path`.
- Cara membuka file dengan `open()` dan menutupnya secara otomatis memakai `with`.
- Perbedaan mode membaca (`"r"`), menulis (`"w"`), dan menambahkan (`"a"`).
- Cara membaca isi file sekaligus atau baris demi baris.
- Cara menulis teks dan menggunakan karakter baris baru `\n`.
- Cara memeriksa keberadaan file, mengganti nama, dan menghapus file.

## Daftar program

| File | Materi dan perilaku |
|---|---|
| `BacaFile.py` | Membaca `data.txt` sekaligus dengan `.read()`, lalu membacanya lagi per baris dengan `for`. |
| `BacaFile2.py` | Contoh dasar membaca seluruh isi `Latihan1.txt`. |
| `BacaFile3.py` | Contoh dasar membaca seluruh isi `Latihan1.txt`; isinya serupa dengan `BacaFile2.py`. |
| `LoopFile.py` | Membaca `Latihan1.txt` baris demi baris dan mencetaknya. |
| `BacaTulisFile.py` | Menimpa isi `data.txt` dengan teks contoh, lalu membaca dan mencetak hasilnya. |
| `TulisFile.py` | Menulis dua baris ke `data_baru.txt`. |
| `AppendFile.py` | Menambahkan satu baris ke akhir `data_baru.txt` tanpa menghapus isi yang sudah ada. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut ada. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt` jika file sumber ada dan file tujuan belum ada. |
| `Latihan.py` | Membaca dan mencetak seluruh isi `Latihan1.txt`. |
| `Tugas.py` | Membuat `output.txt`, membaca isinya, mengganti nama menjadi `new_output.txt`, lalu menghapus file tersebut. |

## File data

- `data.txt` — file teks yang digunakan oleh `BacaFile.py` dan `BacaTulisFile.py`.
- `data_baru.txt` — file teks yang digunakan oleh `TulisFile.py`, `AppendFile.py`, dan `HapusFile.py`.
- `Latihan1.txt` — data teks untuk contoh pembacaan dan perulangan.
- `LatihanSaya.txt` — file tujuan pada contoh penggantian nama di `RenameFile.py`.

## Konsep penting

### Lokasi file

Sebagian besar program menggunakan pola berikut:

```python
from pathlib import Path

file_path = Path(__file__).parent / "data.txt"
```

`__file__` menunjuk ke file Python yang sedang dijalankan, `.parent` mengambil folder tempat file itu berada, dan `/ "data.txt"` menambahkan nama file. Dengan begitu, program mencari file data di folder project.

### Membuka dan menutup file

Contoh pola yang digunakan:

```python
with open(file_path, "r", encoding="utf-8") as file:
    isi = file.read()
```

`open()` membuka file, sedangkan `encoding="utf-8"` menetapkan pengkodean teks. Blok `with` menutup file secara otomatis setelah operasi selesai.

### Mode file

| Mode | Kegunaan | Catatan |
|---|---|---|
| `"r"` | Membaca file | File harus sudah ada. |
| `"w"` | Menulis isi baru | Membuat file jika belum ada; **menghapus isi sebelumnya** jika file sudah ada. |
| `"a"` | Menambahkan teks di akhir | Mempertahankan isi sebelumnya dan menambahkan teks baru. |

`file.read()` membaca seluruh isi file. Perulangan `for line in file` membaca baris demi baris. `.strip()` menghapus spasi atau karakter baris baru di awal dan akhir teks, sementara `\n` pada `write()` menandai baris baru.

## Menjalankan program

Pastikan Python 3 sudah terpasang, buka terminal di folder project, lalu jalankan contoh berikut:

```bash
python BacaFile.py
```

Ganti `BacaFile.py` dengan nama program lain untuk mencoba contoh yang berbeda. Program-program ini tidak memerlukan paket eksternal.

## Perhatian sebelum menjalankan

Beberapa program mengubah atau menghapus file:

- `BacaTulisFile.py` menimpa isi `data.txt`.
- `TulisFile.py` menimpa isi `data_baru.txt`.
- `AppendFile.py` menambahkan teks baru ke `data_baru.txt` setiap kali dijalankan.
- `HapusFile.py` menghapus `data_baru.txt`.
- `RenameFile.py` mengganti nama file latihan jika kondisi sumber dan tujuan memungkinkan.
- `Tugas.py` membuat, mengganti nama, lalu menghapus file output sementara.

Jika ingin mempertahankan isi file, buat salinan terlebih dahulu atau periksa mode operasi program sebelum menjalankannya.
