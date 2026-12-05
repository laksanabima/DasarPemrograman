## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# IMPLEMENTASI PROGRAM LENGKAP, INTEGRASI KONSEP, STUDI KASUS MANAJEMEN DATA SEDERHANA, DOKUMENTASI, DAN TESTING

# Capaian Pembelajaran

Setelah mempelajari materi ini, mahasiswa diharapkan mampu:

1. Mengintegrasikan sequence, selection, iteration, fungsi, list, dan string dalam satu program.
2. Menerjemahkan analisis input-output dan desain algoritma menjadi program Python yang lengkap.
3. Membuat program manajemen data sederhana dengan operasi tambah, tampil, cari, ubah, dan hapus.
4. Memvalidasi input dan menangani kesalahan yang mungkin terjadi saat program dijalankan.
5. Menulis dokumentasi singkat yang membantu pengguna dan pengembang memahami program.
6. Menyusun serta menjalankan pengujian untuk memverifikasi fungsi program.

## Review Materi Sebelumnya

Pada pertemuan sebelumnya kita berlatih berpikir algoritmik, memecah masalah menjadi sub-masalah, menganalisis input-output, lalu menyusun pseudocode dan flowchart. Sekarang rancangan itu akan diwujudkan menjadi **program lengkap**.

Program lengkap tidak hanya berisi algoritma utama. Program juga perlu memiliki fungsi-fungsi yang terorganisasi, validasi input, dokumentasi, dan pengujian.

```mermaid
graph LR
    A[Analisis Masalah] --> B[Desain Algoritma]
    B --> C[Implementasi Fungsi]
    C --> D[Integrasi Program]
    D --> E[Dokumentasi]
    D --> F[Testing]
    E --> G[Program Siap Digunakan]
    F --> G
```

> **Tujuan pertemuan ini:** menggabungkan konsep-konsep yang telah dipelajari untuk membuat satu program yang berguna, terstruktur, dan dapat diverifikasi.

# 1. Studi Kasus: Manajemen Data Mahasiswa

Kita akan membuat program sederhana untuk mengelola data mahasiswa. Setiap data berisi nomor induk mahasiswa (NIM), nama, dan nilai.

Fitur program:

1. Menambahkan data mahasiswa.
2. Menampilkan semua data.
3. Mencari data berdasarkan NIM.
4. Mengubah nilai mahasiswa.
5. Menghapus data mahasiswa.
6. Menghitung rata-rata nilai.

Data disimpan dalam `list` selama program berjalan. Program ini belum menyimpan data ke berkas atau basis data; saat program ditutup, data akan hilang.

## 1.1 Analisis Input-Output

| Bagian | Data atau proses | Tipe |
| ---- | ---- | ---- |
| Input | NIM | `str` |
| Input | Nama | `str` |
| Input | Nilai, dari 0 sampai 100 | `float` |
| Proses | Menambah, mencari, mengubah, dan menghapus data | `list` dan fungsi |
| Proses | Menghitung rata-rata nilai | `float` |
| Output | Data mahasiswa, pesan status, dan rata-rata | `str` dan `float` |

Setiap mahasiswa disimpan sebagai dictionary, sedangkan seluruh mahasiswa disimpan dalam list:

```python
mahasiswa = {"nim": "SI001", "nama": "Ayu", "nilai": 85.0}
daftar_mahasiswa = [mahasiswa]
```

NIM digunakan sebagai identitas unik. Karena itu, NIM kosong atau NIM yang sudah terdaftar tidak boleh ditambahkan.

## 1.2 Dekomposisi Program

Masalah dibagi menjadi beberapa fungsi dengan tanggung jawab berbeda:

| Fungsi | Tanggung jawab |
| ---- | ---- |
| `tambah_mahasiswa()` | Memvalidasi dan menambahkan data |
| `cari_mahasiswa()` | Mencari data berdasarkan NIM |
| `ubah_nilai()` | Memvalidasi dan mengubah nilai |
| `hapus_mahasiswa()` | Menghapus data berdasarkan NIM |
| `hitung_rata_rata()` | Menghitung rata-rata nilai |
| `tampilkan_daftar()` | Menampilkan semua data |
| `baca_nilai()` | Meminta nilai yang valid dari pengguna |
| `main()` | Mengatur menu dan alur program |

Dengan pembagian ini, setiap fungsi dapat dipahami dan diuji secara terpisah.

# 2. Implementasi Program Lengkap

Simpan kode berikut dengan nama `manajemen_mahasiswa.py`. Program ini mengintegrasikan variabel, selection, iteration, fungsi, list, dictionary, string, input-output, dan penanganan kesalahan.

```python
def validasi_nilai(nilai):
    """Pastikan nilai berada pada rentang 0 sampai 100."""
    if not 0 <= nilai <= 100:
        raise ValueError("Nilai harus berada di antara 0 dan 100.")


def tambah_mahasiswa(daftar, nim, nama, nilai):
    """Validasi lalu tambahkan satu data mahasiswa."""
    nim = nim.strip()
    nama = nama.strip()

    if not nim:
        raise ValueError("NIM tidak boleh kosong.")
    if not nama:
        raise ValueError("Nama tidak boleh kosong.")
    if any(item["nim"] == nim for item in daftar):
        raise ValueError("NIM sudah terdaftar.")

    validasi_nilai(nilai)
    daftar.append({"nim": nim, "nama": nama, "nilai": nilai})


def cari_mahasiswa(daftar, nim):
    """Kembalikan data dengan NIM yang cocok, atau None jika tidak ditemukan."""
    for mahasiswa in daftar:
        if mahasiswa["nim"] == nim.strip():
            return mahasiswa
    return None


def ubah_nilai(daftar, nim, nilai_baru):
    """Ubah nilai mahasiswa yang NIM-nya cocok."""
    validasi_nilai(nilai_baru)
    mahasiswa = cari_mahasiswa(daftar, nim)

    if mahasiswa is None:
        raise ValueError("Data mahasiswa tidak ditemukan.")

    mahasiswa["nilai"] = nilai_baru


def hapus_mahasiswa(daftar, nim):
    """Hapus data berdasarkan NIM; kembalikan True jika ditemukan."""
    mahasiswa = cari_mahasiswa(daftar, nim)

    if mahasiswa is None:
        return False

    daftar.remove(mahasiswa)
    return True


def hitung_rata_rata(daftar):
    """Hitung rata-rata nilai; hasilnya 0 jika belum ada data."""
    if not daftar:
        return 0.0
    return sum(item["nilai"] for item in daftar) / len(daftar)


def tampilkan_daftar(daftar):
    """Tampilkan seluruh data mahasiswa dalam bentuk tabel sederhana."""
    if not daftar:
        print("Belum ada data mahasiswa.")
        return

    print(f"{'NIM':<12} {'Nama':<24} {'Nilai':>7}")
    print("-" * 45)
    for mahasiswa in daftar:
        print(
            f"{mahasiswa['nim']:<12} "
            f"{mahasiswa['nama']:<24} "
            f"{mahasiswa['nilai']:>7.2f}"
        )


def baca_nilai(prompt):
    """Minta input nilai sampai pengguna memasukkan angka yang valid."""
    while True:
        try:
            nilai = float(input(prompt))
            validasi_nilai(nilai)
            return nilai
        except ValueError as error:
            print(f"Input tidak valid: {error}")


def main():
    """Jalankan menu interaktif manajemen data mahasiswa."""
    daftar = []

    while True:
        print("\n=== Manajemen Data Mahasiswa ===")
        print("1. Tambah data")
        print("2. Tampilkan semua data")
        print("3. Cari data")
        print("4. Ubah nilai")
        print("5. Hapus data")
        print("6. Hitung rata-rata")
        print("0. Keluar")

        pilihan = input("Pilih menu: ").strip()

        if pilihan == "1":
            nim = input("NIM: ")
            nama = input("Nama: ")
            nilai = baca_nilai("Nilai (0-100): ")
            try:
                tambah_mahasiswa(daftar, nim, nama, nilai)
                print("Data berhasil ditambahkan.")
            except ValueError as error:
                print(f"Gagal menambahkan data: {error}")
        elif pilihan == "2":
            tampilkan_daftar(daftar)
        elif pilihan == "3":
            nim = input("NIM yang dicari: ")
            mahasiswa = cari_mahasiswa(daftar, nim)
            if mahasiswa is None:
                print("Data mahasiswa tidak ditemukan.")
            else:
                print(
                    f"NIM: {mahasiswa['nim']}, "
                    f"Nama: {mahasiswa['nama']}, "
                    f"Nilai: {mahasiswa['nilai']:.2f}"
                )
        elif pilihan == "4":
            nim = input("NIM yang akan diubah: ")
            nilai_baru = baca_nilai("Nilai baru (0-100): ")
            try:
                ubah_nilai(daftar, nim, nilai_baru)
                print("Nilai berhasil diubah.")
            except ValueError as error:
                print(f"Gagal mengubah nilai: {error}")
        elif pilihan == "5":
            nim = input("NIM yang akan dihapus: ")
            if hapus_mahasiswa(daftar, nim):
                print("Data berhasil dihapus.")
            else:
                print("Data mahasiswa tidak ditemukan.")
        elif pilihan == "6":
            print(f"Rata-rata nilai: {hitung_rata_rata(daftar):.2f}")
        elif pilihan == "0":
            print("Program selesai.")
            break
        else:
            print("Pilihan tidak tersedia. Silakan pilih menu yang ada.")


if __name__ == "__main__":
    main()
```

## 2.1 Alur Program

1. `main()` membuat list kosong untuk menyimpan data.
2. Program menampilkan menu berulang kali menggunakan `while`.
3. Kondisi `if`/`elif` memilih operasi berdasarkan input menu.
4. Fungsi yang sesuai memproses data.
5. Program kembali ke menu sampai pengguna memilih `0`.

Operasi pengelolaan data tersebut dikenal sebagai **CRUD**: *Create* (tambah), *Read* (tampilkan/cari), *Update* (ubah), dan *Delete* (hapus).

## 2.2 Validasi dan Penanganan Kesalahan

Fungsi `validasi_nilai()` menolak nilai di luar rentang 0–100 dengan `ValueError`. Pada menu, `try`/`except` menangani kesalahan yang dapat dipahami pengguna, seperti NIM duplikat atau data yang tidak ditemukan.

Pada fungsi `baca_nilai()`, perulangan meminta input kembali jika input bukan angka atau berada di luar rentang. Kesalahan tidak disembunyikan: program memberi pesan agar pengguna tahu apa yang perlu diperbaiki.

# 3. Menjalankan dan Menggunakan Program

Jalankan program dari terminal pada folder tempat berkas disimpan:

```text
python manajemen_mahasiswa.py
```

Contoh penggunaan:

```text
=== Manajemen Data Mahasiswa ===
1. Tambah data
2. Tampilkan semua data
3. Cari data
4. Ubah nilai
5. Hapus data
6. Hitung rata-rata
0. Keluar
Pilih menu: 1
NIM: SI001
Nama: Ayu
Nilai (0-100): 85
Data berhasil ditambahkan.
```

Tambahkan mahasiswa lain, lalu pilih menu **2** untuk melihat daftar. Pilih menu **6** untuk menghitung rata-rata, menu **4** untuk mengubah nilai, dan menu **5** untuk menghapus data.

# 4. Dokumentasi Program

Dokumentasi membantu pengguna memahami cara menjalankan program dan membantu pengembang memahami tujuan bagian-bagian kode.

Contoh dokumentasi singkat yang dapat disimpan sebagai `README.txt` atau diletakkan di awal berkas program:

```text
Nama program: Manajemen Data Mahasiswa
Tujuan: Mengelola data NIM, nama, dan nilai mahasiswa di memori.
Cara menjalankan: python manajemen_mahasiswa.py
Rentang nilai: 0 sampai 100
Catatan: Data hanya tersimpan selama program berjalan.
```

Program juga menggunakan **docstring**, yaitu keterangan singkat di dalam fungsi yang menjelaskan tanggung jawabnya. Nama fungsi dan variabel dibuat deskriptif agar kode mudah dibaca.

> Dokumentasi harus sesuai dengan perilaku program. Jangan menyatakan data tersimpan permanen jika program hanya menyimpan data di dalam memori.

# 5. Testing dan Verifikasi

Testing dilakukan untuk memeriksa apakah fungsi menghasilkan perilaku yang diharapkan. Selain mencoba menu secara manual, kita dapat menguji fungsi secara otomatis menggunakan modul `unittest` bawaan Python.

Simpan kode berikut sebagai `test_manajemen_mahasiswa.py` pada folder yang sama:

```python
import unittest

from manajemen_mahasiswa import (
    tambah_mahasiswa,
    cari_mahasiswa,
    ubah_nilai,
    hapus_mahasiswa,
    hitung_rata_rata,
)


class TestManajemenMahasiswa(unittest.TestCase):
    def setUp(self):
        self.daftar = []
        tambah_mahasiswa(self.daftar, "SI001", "Ayu", 80)

    def test_tambah_data(self):
        tambah_mahasiswa(self.daftar, "SI002", "Budi", 90)
        self.assertEqual(len(self.daftar), 2)

    def test_nim_duplikat_ditolak(self):
        with self.assertRaises(ValueError):
            tambah_mahasiswa(self.daftar, "SI001", "Nama lain", 70)

    def test_nilai_di_luar_rentang_ditolak(self):
        with self.assertRaises(ValueError):
            tambah_mahasiswa(self.daftar, "SI002", "Budi", 101)

    def test_cari_data(self):
        hasil = cari_mahasiswa(self.daftar, "SI001")
        self.assertEqual(hasil["nama"], "Ayu")
        self.assertIsNone(cari_mahasiswa(self.daftar, "SI999"))

    def test_ubah_nilai(self):
        ubah_nilai(self.daftar, "SI001", 95)
        self.assertEqual(cari_mahasiswa(self.daftar, "SI001")["nilai"], 95)

    def test_hapus_data(self):
        self.assertTrue(hapus_mahasiswa(self.daftar, "SI001"))
        self.assertEqual(len(self.daftar), 0)
        self.assertFalse(hapus_mahasiswa(self.daftar, "SI999"))

    def test_rata_rata(self):
        tambah_mahasiswa(self.daftar, "SI002", "Budi", 100)
        self.assertEqual(hitung_rata_rata(self.daftar), 90)
        self.assertEqual(hitung_rata_rata([]), 0.0)


if __name__ == "__main__":
    unittest.main()
```

Jalankan pengujian dari terminal:

```text
python -m unittest -v
```

`setUp()` menyiapkan data awal sebelum setiap pengujian. `assertEqual()` membandingkan hasil aktual dengan hasil yang diharapkan, sedangkan `assertRaises()` memastikan input tidak valid menghasilkan kesalahan yang tepat.

## 5.1 Contoh Kasus Uji

| Kasus | Input atau kondisi | Hasil yang diharapkan |
| ---- | ---- | ---- |
| Tambah data valid | NIM baru, nama terisi, nilai 80 | Data bertambah satu |
| NIM duplikat | NIM yang sudah terdaftar | `ValueError` |
| Nilai tidak valid | Nilai 101 | `ValueError` |
| Cari data yang ada | NIM `SI001` | Data Ayu ditemukan |
| Cari data yang tidak ada | NIM `SI999` | Hasil `None` |
| Hitung data kosong | List kosong | Rata-rata `0.0`, tanpa pembagian dengan nol |

Jika hasil pengujian tidak sesuai, periksa fungsi yang diuji, pesan kesalahan, dan data yang digunakan. Setelah memperbaiki kode, jalankan kembali seluruh pengujian untuk memastikan perubahan tidak merusak fungsi lain.

# 6. Ringkasan

Pada pertemuan ini kita telah:

1. Mengubah rancangan algoritma menjadi program Python yang dapat dijalankan.
2. Mengintegrasikan fungsi, kondisi, perulangan, list, dictionary, dan input-output.
3. Membuat operasi CRUD untuk studi kasus manajemen data mahasiswa.
4. Memvalidasi data dan menampilkan pesan kesalahan yang jelas.
5. Menulis dokumentasi serta menguji fungsi secara manual dan otomatis.

> Program yang baik bukan hanya dapat berjalan. Program juga perlu menyelesaikan masalah yang tepat, menangani input dengan benar, mudah dipahami, dan memiliki hasil yang sudah diuji.

## Latihan

1. Tambahkan fitur untuk menampilkan mahasiswa dengan nilai tertinggi.
2. Tambahkan validasi agar NIM tidak boleh berisi spasi.
3. Buat fitur pencarian berdasarkan nama.
4. Tuliskan kasus uji untuk mengubah nilai yang tidak valid dan mengubah NIM yang tidak ditemukan.
5. Jelaskan perbedaan pengujian manual dengan pengujian otomatis pada program ini.
