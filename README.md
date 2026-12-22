# Modul 5 - Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan Python untuk mempelajari tipe data, konversi tipe
(casting), input pengguna, koleksi data, dan penanganan error. Program-program
di dalam folder ini berdiri sendiri dan dapat dijalankan satu per satu.

## Tujuan pembelajaran

- Mengenali tipe data `int`, `float`, `str`, dan `bool`.
- Memahami perbedaan casting eksplisit dan konversi implisit.
- Mengubah input pengguna menjadi tipe data yang sesuai.
- Menggunakan list, tuple, set, dan dictionary.
- Menangani kesalahan konversi dengan `try` dan `except`.

## Daftar berkas

| Berkas | Materi |
| --- | --- |
| `TipeData.py` | Contoh nilai integer, float, string, dan boolean. |
| `CastingInput.py` | Mengubah input teks menjadi integer dan menampilkan hasil dengan f-string. |
| `CastingInt().py` | Mengubah string angka menjadi integer. |
| `CastingPloat().py` | Mengubah string desimal menjadi float. Nama berkas mengikuti ejaan yang ada di project. |
| `CastingStr().py` | Mengubah integer menjadi string. |
| `CastingBool().py` | Mengubah nilai menjadi boolean. |
| `CastingEksplisit.py` | Contoh konversi tipe yang diminta langsung dengan `int()`. |
| `CastingImplisit.py` | Contoh Python menyesuaikan tipe saat integer dijumlahkan dengan float. |
| `LatihanCasting.py` | Meminta panjang dan lebar, lalu menghitung luas persegi panjang. |
| `LatihanCasting2.py` | Meminta data pengguna dan menyimpannya dalam dictionary. |
| `KonversiList().py` | Mengubah string menjadi list karakter. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set untuk menghilangkan duplikasi. |
| `KonversiDict().py` | Membentuk dictionary dari pasangan kunci dan nilai. |
| `ErrorHandeling.py` | Menangani `ValueError` ketika teks yang tidak valid diubah menjadi integer. |

## Persiapan dan cara menjalankan

Pastikan Python 3 sudah terpasang. Tidak ada pustaka tambahan yang perlu
diinstal. Buka terminal di folder project, lalu jalankan satu berkas, misalnya:

```bash
python TipeData.py
```

Di Windows, perintah berikut juga dapat digunakan:

```powershell
py TipeData.py
```

Untuk nama berkas yang mengandung tanda kurung, gunakan tanda kutip:

```powershell
py "CastingInt().py"
```

Program latihan meminta input di terminal. Contohnya, `LatihanCasting.py`
meminta panjang dan lebar; masukkan angka yang dapat dibaca sebagai desimal,
misalnya `5` dan `3.2`.

## Konsep penting

- `input()` selalu memberikan hasil berupa string. Gunakan `int()` untuk
  bilangan bulat atau `float()` untuk bilangan desimal sebelum melakukan
  perhitungan.
- Casting eksplisit dilakukan dengan memanggil fungsi konversi, misalnya
  `int("123")`. Dalam operasi seperti `10 + 3.5`, Python dapat menyesuaikan
  tipe hasil secara otomatis; ini disebut konversi implisit.
- `str()` berguna saat angka perlu digabungkan dengan teks memakai `+`.
  Alternatifnya, gunakan f-string, seperti `f"Hasil: {angka}"`.
- `list` dapat diubah, `tuple` umumnya digunakan untuk kumpulan yang tidak
  perlu diubah, `set` menyimpan anggota unik tanpa menjamin urutan, dan
  `dict` menyimpan pasangan kunci dan nilai.
- Konversi yang tidak sesuai, misalnya `int("abc")`, dapat menimbulkan
  `ValueError`. Gunakan `try`/`except` untuk menangani kondisi yang memang
  diperkirakan dapat terjadi.

## Catatan

`LatihanCasting.py` dan `LatihanCasting2.py` saat ini berisi program yang sama.
Nama `CastingPloat().py` dan `ErrorHandeling.py` dipertahankan sesuai nama
berkas dalam materi project ini.
