## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# HANDS-ON LAB: KOMPLEKSITAS, ALGORITMA PENCARIAN, DAN PENGURUTAN

## Identitas Praktikum

| Komponen | Keterangan |
| ---- | ---- |
| Pertemuan | 13 |
| Topik | Time complexity, space complexity, Big O, algoritma pencarian dan pengurutan, perbandingan solusi, optimisasi performa |
| Bahasa | Python |
| Studi kasus | Pencarian dan pemeriksaan duplikasi data mahasiswa |
| Perkiraan waktu | 120 menit |

# Capaian Pembelajaran

Setelah menyelesaikan lab ini, mahasiswa diharapkan mampu:

1. Memperkirakan kompleksitas waktu dan ruang dari algoritma sederhana.
2. Mengimplementasikan dan membandingkan pencarian linear dengan pencarian biner.
3. Mengimplementasikan selection sort dan membandingkannya dengan pengurutan bawaan Python.
4. Membandingkan pemeriksaan duplikasi dengan perulangan bersarang dan `set`.
5. Mengukur jumlah operasi sebagai cara membandingkan pertumbuhan kerja algoritma.
6. Menjelaskan trade-off antara kecepatan, penggunaan memori, dan prasyarat data.

## Hubungan dengan Materi Sebelumnya

Pada pertemuan sebelumnya kita membuat program manajemen data mahasiswa yang terstruktur dan dapat diuji. Pada lab ini, kita menggunakan bentuk data yang sama untuk menjawab pertanyaan berikut:

> Jika jumlah data bertambah, apakah cara program mencari atau memeriksa data tetap efisien?

Kita tidak hanya mengukur waktu berjalan. Hasil pengukuran waktu dapat berubah karena perangkat dan kondisi komputer. Untuk melihat pertumbuhan algoritma secara lebih konsisten, kita akan menghitung **operasi kunci**, seperti jumlah perbandingan NIM.

# Persiapan

1. Pastikan Python sudah terpasang.
2. Buat berkas `lab_pencarian_pengurutan.py`.
3. Ketik atau salin kode starter pada setiap aktivitas ke dalam berkas tersebut.
4. Jalankan program dengan perintah:

```text
python lab_pencarian_pengurutan.py
```

5. Simpan tabel hasil dan jawaban analisis untuk dikumpulkan.

# 1. Dataset Praktikum

Tambahkan kode berikut di bagian awal berkas:

```python
def buat_data(jumlah):
    """Buat data dengan NIM berurutan, misalnya M00000, M00001, dan seterusnya."""
    return [
        {"nim": f"M{i:05d}", "nama": f"Mahasiswa {i}"}
        for i in range(jumlah)
    ]


data = buat_data(10)
print(data[:3])
```

Data dibuat berurutan berdasarkan NIM agar dapat digunakan untuk latihan pencarian linear maupun biner.

**Periksa sebelum lanjut:** output menampilkan tiga dictionary pertama dengan NIM `M00000`, `M00001`, dan `M00002`.

# 2. Aktivitas A — Pencarian Linear

Pencarian linear memeriksa data satu per satu sampai NIM ditemukan atau seluruh data habis diperiksa.

Lengkapi fungsi berikut. Fungsi mengembalikan pasangan `(data_ditemukan, jumlah_perbandingan)`. Jika NIM tidak ada, data yang dikembalikan adalah `None`.

```python
def cari_linear(daftar, nim_dicari):
    perbandingan = 0

    for mahasiswa in daftar:
        # TODO 1: tambahkan satu ke perbandingan setiap NIM diperiksa
        # TODO 2: jika NIM cocok, kembalikan mahasiswa dan perbandingan
        pass

    return None, perbandingan
```

Ganti bagian `TODO` dengan implementasi. Uji kasus berikut:

```python
data = buat_data(10)

assert cari_linear(data, "M00000") == (data[0], 1)
assert cari_linear(data, "M00009") == (data[9], 10)
assert cari_linear(data, "M99999") == (None, 10)
print("Pengujian pencarian linear berhasil.")
```

## Analisis A

Jawab berdasarkan implementasi dan hasil uji:

1. Berapa perbandingan untuk data pertama, data terakhir, dan data yang tidak ditemukan?
2. Jika ada `n` data, berapa perbandingan maksimum?
3. Apa kompleksitas waktu kasus terburuk dalam notasi Big O?
4. Apakah fungsi membuat list tambahan yang ukurannya bertambah seiring jumlah data?

Catat kompleksitas ruang tambahan fungsi, tanpa menghitung list masukan.

# 3. Aktivitas B — Pencarian Biner

Pencarian biner membagi rentang pencarian menjadi dua pada setiap langkah. **Syarat penting:** data harus sudah terurut berdasarkan NIM.

Lengkapi fungsi berikut dengan pendekatan indeks kiri dan kanan. Hitung satu perbandingan kunci setiap kali nilai tengah dibandingkan dengan NIM yang dicari.

```python
def cari_biner(daftar, nim_dicari):
    kiri = 0
    kanan = len(daftar) - 1
    perbandingan = 0

    while kiri <= kanan:
        tengah = (kiri + kanan) // 2
        nim_tengah = daftar[tengah]["nim"]

        # TODO 1: hitung perbandingan dengan NIM di posisi tengah
        # TODO 2: jika sama, kembalikan data dan jumlah perbandingan
        # TODO 3: jika NIM tengah lebih kecil, geser batas kiri
        # TODO 4: jika NIM tengah lebih besar, geser batas kanan
        pass

    return None, perbandingan
```

Uji fungsi dengan data yang sama:

```python
data = buat_data(10)

hasil_awal, jumlah_awal = cari_biner(data, "M00000")
hasil_akhir, jumlah_akhir = cari_biner(data, "M00009")
hasil_tidak_ada, jumlah_tidak_ada = cari_biner(data, "M99999")

assert hasil_awal == data[0]
assert hasil_akhir == data[9]
assert hasil_tidak_ada is None
assert jumlah_awal <= 4
assert jumlah_akhir <= 4
assert jumlah_tidak_ada <= 4
print("Pengujian pencarian biner berhasil.")
print(jumlah_awal, jumlah_akhir, jumlah_tidak_ada)
```

## Analisis B

1. Mengapa pencarian biner tidak dapat langsung digunakan pada daftar yang tidak terurut?
2. Ketika jumlah data kira-kira dua kali lipat, bagaimana perubahan maksimum langkah pencarian biner?
3. Berapa kompleksitas waktu pencarian biner dalam notasi Big O?
4. Berapa kompleksitas ruang tambahan fungsi iteratif ini?
5. Apakah pencarian biner selalu lebih baik untuk program manajemen data? Pertimbangkan biaya mengurutkan atau menjaga data tetap terurut.

# 4. Aktivitas C — Perbandingan Pencarian pada Skala Berbeda

Tambahkan fungsi berikut setelah kedua fungsi pencarian selesai:

```python
def bandingkan_pencarian():
    ukuran_data = [10, 100, 1_000, 10_000]

    print(f"{'Jumlah data':>12} {'Linear':>12} {'Biner':>12}")
    print("-" * 38)

    for jumlah in ukuran_data:
        daftar = buat_data(jumlah)
        nim_terakhir = daftar[-1]["nim"]

        _, operasi_linear = cari_linear(daftar, nim_terakhir)
        _, operasi_biner = cari_biner(daftar, nim_terakhir)

        print(f"{jumlah:>12} {operasi_linear:>12} {operasi_biner:>12}")


bandingkan_pencarian()
```

Jalankan program dan salin hasil tabel ke laporan. Hasil jumlah perbandingan dapat berbeda sedikit untuk pencarian biner karena bergantung pada posisi data, tetapi pencarian linear pada elemen terakhir memeriksa semua data.

| Jumlah data | Perbandingan linear | Perbandingan biner |
| ----: | ----: | ----: |
| 10 |  |  |
| 100 |  |  |
| 1.000 |  |  |
| 10.000 |  |  |

**Catatan:** jangan menyimpulkan kompleksitas hanya dari waktu satu kali menjalankan program. Jumlah operasi membantu menunjukkan pola pertumbuhan; Big O menjelaskan laju pertumbuhan saat ukuran input membesar.

# 5. Aktivitas D — Algoritma Pengurutan

Pengurutan menyusun data menurut suatu kunci. Pada studi kasus ini, kita mengurutkan daftar mahasiswa berdasarkan NIM. Data terurut juga menjadi prasyarat untuk pencarian biner.

## 5.1 Selection Sort

Selection sort memilih elemen terkecil dari bagian yang belum terurut, lalu menukarnya ke posisi berikutnya. Lengkapi penghitung perbandingan pada fungsi ini:

```python
def selection_sort(daftar):
    hasil = daftar.copy()
    perbandingan = 0

    for i in range(len(hasil) - 1):
        indeks_minimum = i
        for j in range(i + 1, len(hasil)):
            # TODO 1: hitung perbandingan NIM
            # TODO 2: jika NIM di j lebih kecil, simpan indeks j
            pass

        hasil[i], hasil[indeks_minimum] = hasil[indeks_minimum], hasil[i]

    return hasil, perbandingan
```

Uji hasil pengurutan, termasuk daftar kosong dan daftar satu elemen:

```python
data = buat_data(10)
data_acak = [data[4], data[1], data[8], data[0]]
hasil_urut, jumlah_perbandingan = selection_sort(data_acak)

assert [item["nim"] for item in hasil_urut] == [
    "M00000", "M00001", "M00004", "M00008"
]
assert [item["nim"] for item in data_acak] == [
    "M00004", "M00001", "M00008", "M00000"
]
assert selection_sort([]) == ([], 0)
assert selection_sort([data[0]]) == ([data[0]], 0)
print("Pengujian selection sort berhasil.")
print(f"Jumlah perbandingan: {jumlah_perbandingan}")
```

Fungsi membuat salinan daftar, sehingga daftar semula tidak berubah. Jumlah perbandingan selection sort adalah `n(n - 1) / 2`, baik data awal terurut maupun tidak. Kompleksitas waktunya O(n²); salinan yang dibuat menggunakan ruang tambahan O(n). Jika algoritma diterapkan langsung pada daftar tanpa menyalinnya, ruang tambahannya O(1).

## 5.2 Membandingkan dengan Pengurutan Bawaan Python

Python menyediakan `sorted()` untuk menghasilkan daftar baru yang terurut:

```python
hasil_bawaan = sorted(data_acak, key=lambda item: item["nim"])
hasil_selection, _ = selection_sort(data_acak)

assert hasil_selection == hasil_bawaan
print([item["nim"] for item in hasil_bawaan])
```

Pengurutan bawaan Python menggunakan algoritma Timsort. Kompleksitas waktunya O(n log n) pada kasus terburuk dan dapat mendekati O(n) pada data yang sudah atau hampir terurut. `sorted()` menghasilkan daftar baru; `list.sort()` mengurutkan daftar langsung. Keduanya menggunakan ruang tambahan untuk proses pengurutan.

| Metode | Mengubah daftar asal? | Kompleksitas waktu | Ruang tambahan |
| ---- | ---- | ---- | ---- |
| Selection sort pada praktikum | Tidak, karena membuat salinan | O(n²) | O(n) untuk salinan |
| `sorted()` | Tidak, menghasilkan daftar baru | O(n log n) terburuk; O(n) pada data terurut/hampir terurut | O(n) |
| `list.sort()` | Ya | O(n log n) terburuk; O(n) pada data terurut/hampir terurut | O(n) untuk proses pengurutan |

### Analisis D

1. Mengapa jumlah perbandingan selection sort tidak bergantung pada apakah data awal sudah terurut?
2. Berapa jumlah perbandingan selection sort untuk 10 data? Cocokkan hasil program dengan rumus `n(n - 1) / 2`.
3. Mengapa `sorted()` lebih sesuai untuk pengurutan data nyata yang jumlahnya besar?
4. Apa perbedaan dampak `sorted()` dan `list.sort()` terhadap daftar asal?
5. Setelah mengurutkan daftar berdasarkan NIM, bagaimana hasil tersebut dapat digunakan oleh `cari_biner()`?

# 6. Aktivitas E — Pemeriksaan NIM Duplikat

Bayangkan program harus memastikan tidak ada dua mahasiswa dengan NIM yang sama. Berikut dua pendekatan.

## 5.1 Pendekatan Perulangan Bersarang

Lengkapi fungsi berikut untuk mengembalikan `True` jika ada NIM duplikat. Setiap perbandingan antara dua NIM dihitung satu kali. Jangan membandingkan sebuah elemen dengan dirinya sendiri.

```python
def ada_duplikat_bersarang(daftar):
    perbandingan = 0

    for i in range(len(daftar)):
        for j in range(i + 1, len(daftar)):
            # TODO 1: hitung perbandingan NIM
            # TODO 2: jika NIM sama, kembalikan True dan jumlah perbandingan
            pass

    return False, perbandingan
```

## 5.2 Pendekatan Menggunakan `set`

Lengkapi fungsi berikut untuk menyimpan NIM yang telah dilihat. Jika NIM sudah ada di dalam `set`, berarti ditemukan duplikat.

```python
def ada_duplikat_set(daftar):
    nim_terlihat = set()
    pemeriksaan = 0

    for mahasiswa in daftar:
        # TODO 1: hitung satu pemeriksaan untuk setiap data
        # TODO 2: jika NIM sudah ada, kembalikan True dan jumlah pemeriksaan
        # TODO 3: jika belum ada, tambahkan NIM ke nim_terlihat
        pass

    return False, pemeriksaan
```

Jalankan pengujian:

```python
data_unik = buat_data(5)
data_duplikat = buat_data(5) + [{"nim": "M00002", "nama": "Salinan"}]

assert ada_duplikat_bersarang(data_unik)[0] is False
assert ada_duplikat_set(data_unik)[0] is False
assert ada_duplikat_bersarang(data_duplikat)[0] is True
assert ada_duplikat_set(data_duplikat)[0] is True
print("Pengujian duplikasi berhasil.")
```

## Analisis C

1. Mengapa pendekatan bersarang dapat melakukan banyak perbandingan ketika semua NIM unik?
2. Apa kompleksitas waktu kasus terburuk pendekatan bersarang?
3. Mengapa `set` dapat mengurangi jumlah pemeriksaan menjadi sebanding dengan jumlah data?
4. Apa konsekuensi penggunaan `set` terhadap kompleksitas ruang?
5. Apakah operasi `in` pada `set` selalu dijamin O(1)? Jelaskan dengan menyebutkan bahwa O(1) merupakan kompleksitas rata-rata dan terdapat kemungkinan kasus terburuk yang lebih tinggi.

# 7. Aktivitas F — Eksperimen Duplikasi

Tambahkan fungsi untuk membandingkan jumlah operasi pada data tanpa duplikat:

```python
def bandingkan_duplikasi():
    ukuran_data = [10, 100, 500, 1_000]

    print(f"{'Jumlah data':>12} {'Bersarang':>12} {'Set':>12}")
    print("-" * 38)

    for jumlah in ukuran_data:
        daftar = buat_data(jumlah)
        _, operasi_bersarang = ada_duplikat_bersarang(daftar)
        _, operasi_set = ada_duplikat_set(daftar)

        print(
            f"{jumlah:>12} "
            f"{operasi_bersarang:>12} "
            f"{operasi_set:>12}"
        )


bandingkan_duplikasi()
```

Lengkapi tabel berdasarkan output program:

| Jumlah data | Perbandingan bersarang | Pemeriksaan set |
| ----: | ----: | ----: |
| 10 |  |  |
| 100 |  |  |
| 500 |  |  |
| 1.000 |  |  |

Untuk data unik, perulangan bersarang membandingkan setiap pasangan elemen. Jumlah perbandingan untuk `n` data adalah `n(n - 1) / 2`, sedangkan pendekatan `set` memeriksa setiap data satu kali.

# 8. Ringkasan Kompleksitas

Lengkapi kolom kosong sebelum melihat kembali aktivitas:

| Algoritma | Prasyarat | Time complexity | Space complexity tambahan |
| ---- | ---- | ---- | ---- |
| Pencarian linear | Tidak perlu terurut |  |  |
| Pencarian biner iteratif | Data terurut |  |  |
| Selection sort pada praktikum | Tidak perlu terurut |  |  |
| Pengurutan bawaan Python | Tidak perlu terurut |  |  |
| Duplikasi dengan perulangan bersarang | Tidak perlu terurut |  |  |
| Duplikasi dengan `set` | Tidak perlu terurut |  |  |

Big O menyatakan bagaimana kebutuhan kerja algoritma tumbuh terhadap ukuran input, bukan waktu pasti dalam detik. Abaikan konstanta dan suku yang pertumbuhannya lebih kecil ketika menyederhanakan, misalnya `3n + 5` menjadi O(n).

# 9. Refleksi dan Tantangan

Jawab dengan merujuk hasil eksperimen:

1. Pada ukuran data berapa perbedaan jumlah operasi mulai mudah terlihat?
2. Untuk mencari satu NIM pada daftar yang hanya berisi 10 data, apakah optimisasi pencarian biner selalu sepadan dengan kompleksitas implementasinya? Mengapa?
3. Jika data sering berubah, apa biaya tambahan yang perlu dipertimbangkan saat menjaga urutan data?
4. Jika pencarian berdasarkan NIM sangat sering dilakukan, struktur data apa yang dapat digunakan agar pencarian rata-rata cepat? Apa konsekuensi penyimpanan tambahannya?
5. Untuk data berukuran besar, kapan lebih tepat memakai `sorted()` daripada selection sort? Pertimbangkan efisiensi waktu dan memori.

**Tantangan pilihan:** urutkan daftar menggunakan `sorted()`, lalu lakukan beberapa pencarian dengan `cari_biner()`. Bandingkan biaya pengurutan satu kali dengan pencarian berulang. Tuliskan asumsi jumlah pencarian yang membuat pengurutan layak dilakukan.

# 10. Pengumpulan

Kumpulkan berkas `lab_pencarian_pengurutan.py` dan laporan singkat yang memuat:

1. Implementasi fungsi `cari_linear`, `cari_biner`, `selection_sort`, `ada_duplikat_bersarang`, dan `ada_duplikat_set`.
2. Bukti seluruh pengujian berhasil dijalankan.
3. Tabel hasil eksperimen pencarian dan duplikasi yang telah diisi.
4. Tabel ringkasan kompleksitas.
5. Jawaban analisis dan refleksi dengan alasan yang merujuk pada hasil, bukan hanya menyalin definisi.

## Kriteria Keberhasilan

- Fungsi memberikan hasil yang benar untuk data ditemukan, tidak ditemukan, data kosong, dan data duplikat.
- Jumlah operasi dihitung konsisten sesuai definisi setiap aktivitas.
- Pencarian biner hanya digunakan pada data yang terurut.
- Hasil selection sort sesuai dengan hasil `sorted()` dan tidak mengubah daftar asal.
- Analisis membedakan kompleksitas waktu dengan kompleksitas ruang.
- Kesimpulan menjelaskan trade-off, termasuk prasyarat dan kebutuhan memori.
