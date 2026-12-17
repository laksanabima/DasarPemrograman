## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# HANDS-ON LAB: MEMBANGUN PROGRAM DAFTAR TUGAS LANGKAH DEMI LANGKAH

# Tujuan Praktikum

Setelah menyelesaikan lab ini, mahasiswa diharapkan mampu:

1. Menyusun program sederhana secara bertahap, bukan menulis seluruh kode sekaligus.
2. Mengintegrasikan menu, fungsi, list, validasi input, dokumentasi, dan pengujian.
3. Memeriksa hasil setiap langkah sebelum melanjutkan ke langkah berikutnya.
4. Menemukan dan memperbaiki kesalahan kecil secara mandiri.

## Aturan Lab

1. Kerjakan **satu langkah dalam satu waktu**.
2. Jalankan program setiap kali sebuah langkah selesai.
3. Jangan menyalin seluruh program jadi. Ketik dan pahami setiap bagian.
4. Jika muncul pesan error, baca baris yang disebutkan sebelum mengubah banyak kode.
5. Simpan file dengan nama `daftar_tugas.py`.

> Lab ini mendampingi materi pertemuan 12. Jika ada konsep yang belum jelas, buka kembali materi utama, lalu kembali ke langkah yang sedang dikerjakan.

---

# Langkah 0: Siapkan File dan Tujuan Program

Buat file baru bernama `daftar_tugas.py`.

Tuliskan dokumentasi singkat di bagian paling atas:

```python
"""
Program Daftar Tugas Sederhana

Program ini menyimpan daftar tugas selama program berjalan.
Pengguna dapat menambah, menampilkan, mencari, menandai selesai,
dan melihat ringkasan tugas.
"""
```

**Yang baru saja dilakukan**

Dokumentasi ini menjelaskan tujuan program sebelum kode ditulis. Dokumentasi akan diperbarui lagi setelah menu selesai.

**Cek pemahaman**

Dokumentasi tersebut belum menjelaskan cara menjalankan program. Kita akan menambahkannya pada Langkah 9.

---

# Langkah 1: Tampilkan Menu

Tambahkan fungsi menu:

```python
def tampilkan_menu():
    """Menampilkan pilihan menu."""
    print()
    print("=== DAFTAR TUGAS ===")
    print("1. Tambah tugas")
    print("2. Tampilkan semua tugas")
    print("3. Cari tugas")
    print("4. Tandai tugas selesai")
    print("5. Tampilkan ringkasan")
    print("0. Keluar")


tampilkan_menu()
```

Jalankan file.

**Output yang diharapkan**

```text
=== DAFTAR TUGAS ===
1. Tambah tugas
2. Tampilkan semua tugas
3. Cari tugas
4. Tandai tugas selesai
5. Tampilkan ringkasan
0. Keluar
```

**Jika belum berhasil**

- Periksa ejaan `def tampilkan_menu():`.
- Pastikan isi fungsi menjorok 4 spasi.
- Pastikan pemanggilan `tampilkan_menu()` berada di luar fungsi.

> Pemanggilan di baris terakhir hanya untuk pengujian sementara. Nanti pemanggilan ini akan dipindahkan ke `main()`.

---

# Langkah 2: Buat Perulangan Menu

Hapus pemanggilan langsung `tampilkan_menu()` di bagian bawah, lalu ganti dengan fungsi utama:

```python
def main():
    """Menjalankan menu utama program."""
    daftar_tugas = []

    while True:
        tampilkan_menu()
        pilihan = input("Pilih menu: ").strip()

        if pilihan == "0":
            print("Program selesai. Terima kasih.")
            break
        else:
            print("Fitur ini akan dibuat pada langkah berikutnya.")


main()
```

**Coba input berikut**

1. Masukkan `1`. Program harus menampilkan pesan bahwa fitur belum dibuat, lalu menu muncul lagi.
2. Masukkan `0`. Program harus berhenti.

**Yang perlu dipahami**

- `daftar_tugas = []` adalah tempat penyimpanan data.
- `while True` membuat menu terus tampil.
- `break` hanya dijalankan saat pengguna memilih keluar.
- `.strip()` menghapus spasi yang tidak sengaja diketik di awal atau akhir input.

---

# Langkah 3: Tambah Tugas

Tambahkan fungsi ini **sebelum** fungsi `main()`:

```python
def tambah_tugas(daftar_tugas):
    """Menambahkan satu tugas baru jika namanya tidak kosong."""
    nama = input("Nama tugas: ").strip()

    if nama == "":
        print("Nama tugas tidak boleh kosong.")
        return

    tugas = {"nama": nama, "status": "belum"}
    daftar_tugas.append(tugas)
    print("Tugas berhasil ditambahkan.")
```

Di dalam `main()`, ubah cabang menu `1`:

```python
        if pilihan == "1":
            tambah_tugas(daftar_tugas)
        elif pilihan == "0":
            print("Program selesai. Terima kasih.")
            break
        else:
            print("Fitur ini akan dibuat pada langkah berikutnya.")
```

**Coba input berikut**

1. Pilih `1`, lalu langsung tekan Enter. Program harus menolak nama kosong.
2. Pilih `1`, lalu masukkan `Belajar Python`. Program harus menampilkan pesan berhasil.
3. Pilih `0` untuk keluar.

**Yang perlu dipahami**

Satu tugas disimpan sebagai dictionary:

```python
{"nama": "Belajar Python", "status": "belum"}
```

List `daftar_tugas` dapat berisi banyak dictionary seperti itu.

---

# Langkah 4: Tampilkan Semua Tugas

Tambahkan fungsi:

```python
def tampilkan_tugas(daftar_tugas):
    """Menampilkan seluruh tugas yang tersimpan."""
    if len(daftar_tugas) == 0:
        print("Belum ada tugas.")
        return

    print()
    print(f"{'No':<4} {'Nama Tugas':<30} {'Status':<10}")
    print("-" * 46)

    nomor = 1
    for tugas in daftar_tugas:
        print(f"{nomor:<4} {tugas['nama']:<30} {tugas['status']:<10}")
        nomor = nomor + 1
```

Sambungkan ke menu `2` di dalam `main()`:

```python
        elif pilihan == "2":
            tampilkan_tugas(daftar_tugas)
```

**Coba input berikut**

1. Saat program baru dibuka, pilih `2`. Output harus `Belum ada tugas.`
2. Tambahkan dua tugas: `Belajar Python` dan `Buat Laporan`.
3. Pilih `2`. Kedua tugas harus tampil dengan nomor 1 dan 2 serta status `belum`.

**Perhatikan format output**

`<4`, `<30`, dan `<10` hanya mengatur lebar tampilan agar kolom terlihat rapi. Bagian ini tidak mengubah data.

---

# Langkah 5: Cari Tugas

Tambahkan dua fungsi. Fungsi pertama mengembalikan hasil, sedangkan fungsi kedua menampilkan hasil kepada pengguna.

```python
def cari_tugas(daftar_tugas, kata_kunci):
    """Mengembalikan tugas yang namanya mengandung kata kunci."""
    hasil = []
    kata_kunci = kata_kunci.lower()

    for tugas in daftar_tugas:
        if kata_kunci in tugas["nama"].lower():
            hasil.append(tugas)

    return hasil


def tampilkan_hasil_cari(daftar_tugas):
    """Meminta kata kunci, lalu menampilkan hasil pencarian."""
    kata_kunci = input("Kata kunci: ").strip()
    hasil = cari_tugas(daftar_tugas, kata_kunci)

    if len(hasil) == 0:
        print("Tugas tidak ditemukan.")
        return

    print("Hasil pencarian:")
    for tugas in hasil:
        print(f"- {tugas['nama']} ({tugas['status']})")
```

Sambungkan ke menu `3`:

```python
        elif pilihan == "3":
            tampilkan_hasil_cari(daftar_tugas)
```

**Coba input berikut**

1. Tambahkan `Belajar Python`.
2. Tambahkan `Buat Laporan`.
3. Cari `python`. Tugas pertama harus ditemukan.
4. Cari `PYTHON`. Tugas pertama tetap harus ditemukan.
5. Cari `UAS`. Program harus menampilkan `Tugas tidak ditemukan.`

**Mengapa pencarian dipisah?**

`cari_tugas()` tidak memakai `input()` atau `print()`. Karena itu, fungsinya mudah diuji pada Langkah 8.

---

# Langkah 6: Tandai Tugas Selesai

Tambahkan fungsi:

```python
def tandai_selesai(daftar_tugas):
    """Mengubah status tugas yang dipilih menjadi selesai."""
    tampilkan_tugas(daftar_tugas)

    if len(daftar_tugas) == 0:
        return

    nomor_teks = input("Nomor tugas yang selesai: ").strip()

    if not nomor_teks.isdigit():
        print("Nomor harus berupa angka.")
        return

    nomor = int(nomor_teks)

    if nomor < 1 or nomor > len(daftar_tugas):
        print("Nomor tugas tidak ditemukan.")
        return

    tugas = daftar_tugas[nomor - 1]

    if tugas["status"] == "selesai":
        print("Tugas ini sudah selesai.")
        return

    tugas["status"] = "selesai"
    print("Status tugas berhasil diubah.")
```

Sambungkan ke menu `4`:

```python
        elif pilihan == "4":
            tandai_selesai(daftar_tugas)
```

**Coba input berikut**

1. Pilih menu `4` saat belum ada data. Program harus menampilkan `Belum ada tugas.`
2. Tambahkan dua tugas.
3. Pilih menu `4`, lalu masukkan `abc`. Program harus menolak input.
4. Masukkan nomor `9`. Program harus menolak nomor tersebut.
5. Masukkan nomor `1`, lalu tampilkan semua tugas. Status tugas pertama harus berubah menjadi `selesai`.

**Titik yang paling sering keliru**

Pengguna melihat nomor `1`, tetapi elemen pertama list berada di indeks `0`. Karena itu program memakai:

```python
tugas = daftar_tugas[nomor - 1]
```

---

# Langkah 7: Tampilkan Ringkasan

Tambahkan dua fungsi:

```python
def hitung_ringkasan(daftar_tugas):
    """Mengembalikan jumlah total, selesai, dan belum selesai."""
    jumlah_selesai = 0

    for tugas in daftar_tugas:
        if tugas["status"] == "selesai":
            jumlah_selesai = jumlah_selesai + 1

    jumlah_total = len(daftar_tugas)
    jumlah_belum = jumlah_total - jumlah_selesai

    return jumlah_total, jumlah_selesai, jumlah_belum


def tampilkan_ringkasan(daftar_tugas):
    """Menampilkan ringkasan jumlah tugas."""
    total, selesai, belum = hitung_ringkasan(daftar_tugas)

    print()
    print("Ringkasan tugas")
    print(f"Total     : {total}")
    print(f"Selesai   : {selesai}")
    print(f"Belum     : {belum}")
```

Sambungkan ke menu `5`:

```python
        elif pilihan == "5":
            tampilkan_ringkasan(daftar_tugas)
```

Ubah juga cabang terakhir agar menu yang tidak dikenal memiliki pesan yang jelas:

```python
        else:
            print("Menu tidak dikenal. Silakan pilih 0 sampai 5.")
```

**Coba input berikut**

1. Tambahkan dua tugas.
2. Tandai tugas pertama selesai.
3. Pilih menu `5`.

**Output yang diharapkan**

```text
Ringkasan tugas
Total     : 2
Selesai   : 1
Belum     : 1
```

4. Pilih menu `9`. Program harus menolak pilihan tersebut tanpa berhenti.

---

# Langkah 8: Uji Fungsi tanpa Menu

Menu sudah bisa dicoba secara manual. Sekarang uji dua fungsi yang mengembalikan nilai.

Tambahkan sementara kode berikut di **atas** pemanggilan `main()`:

```python
def uji_fungsi():
    """Memeriksa hasil pencarian dan ringkasan dengan data yang diketahui."""
    data_uji = [
        {"nama": "Belajar Python", "status": "belum"},
        {"nama": "Buat Laporan", "status": "selesai"},
    ]

    hasil = cari_tugas(data_uji, "python")
    print("Uji cari ditemukan:", len(hasil) == 1)

    hasil_kosong = cari_tugas(data_uji, "UAS")
    print("Uji cari kosong:", len(hasil_kosong) == 0)

    total, selesai, belum = hitung_ringkasan(data_uji)
    print("Uji total:", total == 2)
    print("Uji selesai:", selesai == 1)
    print("Uji belum:", belum == 1)


uji_fungsi()
```

Jalankan program.

**Output yang diharapkan sebelum menu muncul**

```text
Uji cari ditemukan: True
Uji cari kosong: True
Uji total: True
Uji selesai: True
Uji belum: True
```

Jika ada `False`, jangan langsung mengubah banyak kode. Periksa fungsi yang namanya disebutkan oleh baris uji tersebut.

Setelah semua bernilai `True`, **hapus pemanggilan `uji_fungsi()`** agar pengujian tidak selalu muncul saat program dipakai. Fungsi `uji_fungsi()` boleh dibiarkan di dalam file.

---

# Langkah 9: Lengkapi Dokumentasi

Perbarui dokumentasi di bagian atas file:

```python
"""
Program Daftar Tugas Sederhana

Program ini menyimpan daftar tugas selama program berjalan.
Pengguna dapat menambah, menampilkan, mencari, menandai selesai,
dan melihat ringkasan tugas.

Cara menjalankan:
    python daftar_tugas.py

Menu:
1. Tambah tugas
2. Tampilkan semua tugas
3. Cari tugas
4. Tandai tugas selesai
5. Tampilkan ringkasan
0. Keluar
"""
```

Pastikan setiap fungsi masih memiliki docstring satu baris.

**Pertanyaan pemeriksaan**

Jika menu baru ditambahkan tetapi dokumentasi tidak diperbarui, bagian mana yang dapat membingungkan pengguna?

---

# Langkah 10: Jejak Uji Manual Lengkap

Jalankan program sekali lagi. Masukkan data berikut secara berurutan dan isi hasilnya.

| No | Aksi | Input | Hasil yang diharapkan | Hasil aktual |
| ---- | ---- | ---- | ---- | ---- |
| 1 | Tambah tugas | `Belajar Python` | Pesan berhasil | |
| 2 | Tambah nama kosong | Enter langsung | Nama ditolak | |
| 3 | Tambah tugas | `Buat Laporan` | Pesan berhasil | |
| 4 | Tampilkan semua | menu `2` | 2 tugas, status `belum` | |
| 5 | Cari | `laporan` | `Buat Laporan` ditemukan | |
| 6 | Tandai selesai | nomor `1` | Status tugas pertama berubah | |
| 7 | Ringkasan | menu `5` | Total 2, selesai 1, belum 1 | |
| 8 | Menu salah | `9` | Pesan menu tidak dikenal | |
| 9 | Keluar | `0` | Program berhenti | |

**Lab dianggap berhasil jika**

1. seluruh hasil aktual sesuai harapan,
2. program tidak berhenti saat input salah,
3. file memiliki dokumentasi dan docstring,
4. fungsi pencarian serta ringkasan pernah diuji dan hasilnya `True`.

---

# Tantangan Akhir: Tambah Menu Hapus Tugas

Setelah program utama berjalan, tambahkan **menu 6: Hapus tugas**.

Kerjakan dengan urutan yang sama seperti fitur sebelumnya:

1. Perbarui `tampilkan_menu()`.
2. Buat fungsi `hapus_tugas(daftar_tugas)`.
3. Sambungkan fungsi tersebut ke `main()`.
4. Perbarui dokumentasi.
5. Uji fitur tersebut.

Kerangka fungsi:

```python
def hapus_tugas(daftar_tugas):
    """Menghapus tugas sesuai nomor yang dipilih pengguna."""
    tampilkan_tugas(daftar_tugas)

    if len(daftar_tugas) == 0:
        return

    nomor_teks = input("Nomor tugas yang dihapus: ").strip()

    # Tolak input yang bukan angka.
    # Ubah input menjadi integer.
    # Tolak nomor yang tidak ada.
    # Hapus tugas dengan daftar_tugas.pop(nomor - 1).
    # Tampilkan pesan berhasil.
```

**Dua uji minimum**

1. Hapus tugas nomor 1 saat ada dua tugas. Tugas kedua harus bergeser menjadi nomor 1.
2. Panggil fitur hapus saat daftar kosong. Program harus menampilkan `Belum ada tugas.` dan tidak error.

> Selesaikan tantangan ini sendiri. Jangan menambah fitur lain sebelum fitur hapus tervalidasi dan teruji.
