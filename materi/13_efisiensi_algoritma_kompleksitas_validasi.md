## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# MENGEVALUASI EFISIENSI ALGORITMA DAN KEBENARAN SOLUSI PROGRAM

# Capaian Pembelajaran

Setelah mempelajari materi ini, mahasiswa diharapkan mampu:

1. Membedakan program yang benar dan program yang efisien.
2. Menjelaskan time complexity dan space complexity dengan bahasa sederhana.
3. Membaca notasi Big O untuk membandingkan pertumbuhan jumlah langkah.
4. Membandingkan dua solusi untuk masalah yang sama.
5. Melakukan optimisasi sederhana tanpa mengubah hasil program.
6. Memvalidasi bahwa solusi yang lebih efisien tetap menghasilkan jawaban yang benar.

## Review Materi Sebelumnya

Kita sudah membuat program daftar tugas yang benar, terdokumentasi, dan teruji. Pertemuan ini naik satu langkah: **memeriksa apakah solusi tersebut juga efisien**.

Program yang hasilnya benar belum tentu nyaman dipakai saat datanya banyak. Sebaliknya, program yang cepat tetapi hasilnya salah tetap tidak berguna.

```mermaid
graph LR
    A[Solusi Program] --> B{Hasil benar?}
    B -- tidak --> C[Perbaiki logika]
    B -- ya --> D{Efisien untuk data besar?}
    D -- tidak --> E[Bandingkan dan optimalkan]
    D -- ya --> F[Solusi layak dipakai]
    E --> G[Validasi ulang hasil]
    G --> F
```

> Urutannya penting: **buat benar terlebih dahulu, baru buat lebih efisien**.

# 1. Benar dan Efisien itu Berbeda

Perhatikan dua pertanyaan berikut.

| Pertanyaan | Yang diperiksa |
| ---- | ---- |
| Apakah hasilnya benar? | Output sesuai aturan dan data uji |
| Apakah solusinya efisien? | Jumlah langkah dan memori masih masuk akal saat data bertambah |

Contoh:

```python
nilai = [70, 85, 60, 90]

jumlah = 0
for item in nilai:
    jumlah = jumlah + item

rata_rata = jumlah / len(nilai)
```

Program di atas benar dan cukup efisien untuk menghitung rata-rata. Ia hanya menelusuri data satu kali.

Bandingkan dengan solusi yang menghitung jumlah yang sama berkali-kali tanpa perlu:

```python
for i in range(len(nilai)):
    for j in range(len(nilai)):
        print(nilai[i] + nilai[j])
```

Kode kedua juga dapat berjalan, tetapi jumlah langkah tumbuh jauh lebih cepat karena ada perulangan di dalam perulangan.

# 2. Time Complexity

## 2.1 Apa itu Time Complexity?

Time complexity memperkirakan **bagaimana jumlah langkah bertambah ketika jumlah data bertambah**.

Kita tidak mengukur waktu jam dinding secara langsung, karena komputer yang berbeda dapat memiliki kecepatan berbeda. Yang dibandingkan adalah pola pertumbuhannya.

Contoh analogi:

> Memeriksa satu nama dalam daftar semakin lama jika daftarnya semakin panjang.

Jika ada `n` data, menelusuri seluruh data membutuhkan sekitar `n` langkah.

## 2.2 Menghitung Langkah secara Sederhana

Masalah: cari apakah angka `90` ada di dalam list.

```python
def cari_linear(data, target):
    """Mengembalikan True jika target ditemukan."""
    for item in data:
        if item == target:
            return True
    return False
```

| Jumlah data `n` | Perkiraan langkah maksimum |
| ---- | ---- |
| 4 | 4 |
| 10 | 10 |
| 100 | 100 |
| 1.000 | 1.000 |

Langkahnya bertambah sebanding dengan jumlah data. Ini disebut **linear**, ditulis `O(n)`.

> Kita biasanya melihat **kasus terburuk**: target berada di posisi terakhir atau tidak ada sama sekali, sehingga seluruh data diperiksa.

# 3. Space Complexity

## 3.1 Apa itu Space Complexity?

Space complexity memperkirakan **berapa banyak memori tambahan yang dibutuhkan ketika jumlah data bertambah**.

Ada dua hal yang perlu dibedakan:

1. memori untuk menyimpan data asli,
2. memori tambahan yang dibuat oleh algoritma.

## 3.2 Contoh Memori Tambahan

Menghitung jumlah tidak memerlukan list baru:

```python
def hitung_jumlah(data):
    """Mengembalikan jumlah seluruh elemen."""
    total = 0
    for item in data:
        total = total + item
    return total
```

Fungsi ini hanya menambah variabel `total`. Memori tambahannya tetap, atau `O(1)`.

Sebaliknya, menyalin seluruh data membutuhkan memori baru sebanyak data asli:

```python
def salin_data(data):
    """Mengembalikan salinan list."""
    salinan = []
    for item in data:
        salinan.append(item)
    return salinan
```

Memori tambahan fungsi ini tumbuh sebanding dengan jumlah data, atau `O(n)`.

> Menyimpan salinan kadang memang diperlukan. Yang penting, kita tahu konsekuensinya.

# 4. Notasi Big O

## 4.1 Mengapa Perlu Big O?

Big O adalah cara singkat menuliskan **pola pertumbuhan langkah atau memori**.

Notasi ini tidak menghitung waktu dalam detik. Ia menjawab pertanyaan:

> Jika datanya menjadi 10 kali lebih banyak, pekerjaannya bertambah seperti apa?

## 4.2 Notasi yang Perlu Dikenali

| Notasi | Nama sederhana | Contoh |
| ---- | ---- | ---- |
| `O(1)` | Tetap | Mengambil elemen pada indeks tertentu |
| `O(n)` | Linear | Menelusuri list satu kali |
| `O(n²)` | Kuadrat | Perulangan di dalam perulangan untuk semua pasangan |
| `O(log n)` | Logaritmik | Membagi daerah pencarian menjadi dua pada setiap langkah |

Contoh `O(1)`:

```python
nilai = [70, 85, 60, 90]
pertama = nilai[0]
```

Mengambil indeks `0` tidak perlu menelusuri seluruh list.

Contoh `O(n²)`:

```python
def tampilkan_pasangan(data):
    """Menampilkan setiap pasangan elemen."""
    for kiri in data:
        for kanan in data:
            print(kiri, kanan)
```

Jika ada 4 data, pasangan yang ditampilkan adalah `4 × 4 = 16`. Jika ada 100 data, pasangan menjadi 10.000.

```mermaid
graph TD
    A["O(1): tetap"] --> B["O(log n): tumbuh lambat"]
    B --> C["O(n): sebanding dengan data"]
    C --> D["O(n²): tumbuh jauh lebih cepat"]
```

> Untuk materi ini, urutan tersebut cukup dipakai sebagai perbandingan kasar. Angka konstanta kecil dan optimisasi tingkat lanjut belum menjadi fokus.

## 4.3 Membaca Big O dengan Tabel

| Jumlah data | `O(1)` | `O(n)` | `O(n²)` |
| ---- | ---- | ---- | ---- |
| 10 | 1 | 10 | 100 |
| 100 | 1 | 100 | 10.000 |
| 1.000 | 1 | 1.000 | 1.000.000 |

Tabel ini bukan waktu dalam detik, melainkan gambaran jumlah pekerjaan. Dari tabel tersebut terlihat mengapa perulangan bersarang perlu diwaspadai.

# 5. Studi Kasus: Mencari Nilai Tertinggi

Sebuah kelas memiliki daftar nilai. Program harus mengembalikan nilai tertinggi.

## 5.1 Analisis Input-Output

| Bagian | Keterangan |
| ---- | ---- |
| Input | `nilai`, yaitu list bilangan |
| Output | Satu bilangan, yaitu nilai tertinggi |
| Kasus khusus | List tidak boleh kosong pada contoh ini |
| Kebutuhan | Hasil harus benar dan tetap layak untuk data yang panjang |

## 5.2 Solusi A: Bandingkan Semua Pasangan

```python
def maksimum_pasangan(nilai):
    """Mengembalikan nilai tertinggi dengan membandingkan semua pasangan."""
    maksimum = nilai[0]

    for kiri in nilai:
        for kanan in nilai:
            if kiri >= kanan and kiri > maksimum:
                maksimum = kiri

    return maksimum
```

Solusi ini dapat memberikan hasil benar, tetapi perulangan di dalamnya melakukan pekerjaan berlebih. Kompleksitas waktunya `O(n²)`.

## 5.3 Solusi B: Telusuri Data Satu Kali

```python
def maksimum_linear(nilai):
    """Mengembalikan nilai tertinggi dengan satu kali penelusuran."""
    maksimum = nilai[0]

    for item in nilai:
        if item > maksimum:
            maksimum = item

    return maksimum
```

Solusi B hanya menyimpan satu variabel tambahan dan memeriksa setiap elemen satu kali. Kompleksitas waktunya `O(n)`, sedangkan memori tambahannya `O(1)`.

## 5.4 Pseudocode Solusi yang Dipilih

```
PROGRAM CariNilaiTertinggi

KAMUS
    nilai : list
    maksimum, item : integer

START
    INPUT(nilai)
    maksimum ← nilai[0]

    FOR item IN nilai
        IF item > maksimum THEN
            maksimum ← item
        END IF
    END FOR

    OUTPUT(maksimum)
END
```

> Solusi yang dipilih bukan hanya yang paling pendek, tetapi yang langkahnya jelas dan tumbuh lebih lambat.

# 6. Perbandingan Solusi

## 6.1 Tabel Perbandingan

| Kriteria | Solusi A | Solusi B |
| ---- | ---- | ---- |
| Hasil | Benar untuk data contoh | Benar untuk data contoh |
| Time complexity | `O(n²)` | `O(n)` |
| Space complexity tambahan | `O(1)` | `O(1)` |
| Mudah dibaca | Agak membingungkan | Lebih langsung |
| Pilihan | Tidak dipilih | Dipilih |

## 6.2 Mengapa Solusi B Lebih Baik?

1. Setiap nilai hanya diperiksa sekali.
2. Tidak ada perulangan yang tidak perlu.
3. Jumlah langkah tumbuh lebih lambat.
4. Kode lebih mudah dijelaskan dan diuji.

Namun, Solusi B belum boleh langsung dipercaya hanya karena terlihat lebih cepat. Hasilnya harus divalidasi.

# 7. Optimisasi Performa yang Sederhana

Optimisasi berarti mengurangi pekerjaan yang tidak perlu **tanpa mengubah hasil**.

Beberapa bentuk optimisasi yang sesuai untuk pertemuan ini:

1. Hindari perulangan bersarang jika satu penelusuran sudah cukup.
2. Hentikan pencarian ketika target sudah ditemukan.
3. Jangan menghitung nilai yang sama berulang kali.
4. Jangan membuat salinan list jika data asli tidak perlu diubah.
5. Gunakan solusi bawaan Python jika memang lebih jelas, misalnya `max(nilai)`.

Contoh penghentian lebih awal:

```python
def cari_nama(nama_mahasiswa, target):
    """Mengembalikan True segera setelah target ditemukan."""
    for nama in nama_mahasiswa:
        if nama.lower() == target.lower():
            return True
    return False
```

Jika target ada di posisi pertama, fungsi langsung selesai. Ia tidak memaksa program memeriksa sisa data.

> Optimisasi tidak boleh membuat kode menjadi sulit dipahami. Untuk data yang kecil, kode yang jelas sering lebih penting daripada penghematan yang sangat kecil.

# 8. Validasi Hasil

Solusi yang lebih efisien wajib diuji dengan data yang hasilnya sudah diketahui.

## 8.1 Kasus Uji Nilai Tertinggi

| Data | Harapan | Alasan |
| ---- | ---- | ---- |
| `[70, 85, 60]` | `85` | Nilai tertinggi di tengah |
| `[90, 80, 70]` | `90` | Nilai tertinggi di awal |
| `[60, 75, 100]` | `100` | Nilai tertinggi di akhir |
| `[88]` | `88` | Hanya satu data |
| `[75, 75, 60]` | `75` | Ada nilai tertinggi yang sama |

```python
def validasi_maksimum():
    """Membandingkan dua solusi dengan beberapa kasus uji."""
    kasus_uji = [
        ([70, 85, 60], 85),
        ([90, 80, 70], 90),
        ([60, 75, 100], 100),
        ([88], 88),
        ([75, 75, 60], 75),
    ]

    for data, harapan in kasus_uji:
        hasil_a = maksimum_pasangan(data)
        hasil_b = maksimum_linear(data)
        print(data, hasil_a == harapan and hasil_b == harapan)


validasi_maksimum()
```

Semua baris harus menampilkan `True`.

## 8.2 Validasi Pencarian

| Data | Target | Harapan |
| ---- | ---- | ---- |
| `["Ani", "Bima", "Citra"]` | `"bima"` | `True` |
| `["Ani", "Bima", "Citra"]` | `"Dina"` | `False` |
| `[]` | `"Ani"` | `False` |

Kasus list kosong penting karena sering memunculkan kesalahan saat program langsung mengambil indeks `0`.

```python
def cari_nama(nama_mahasiswa, target):
    """Mengembalikan True jika target ada, tanpa membedakan kapitalisasi."""
    for nama in nama_mahasiswa:
        if nama.lower() == target.lower():
            return True
    return False


def validasi_pencarian():
    """Memeriksa hasil pencarian pada kasus biasa dan kasus kosong."""
    print(cari_nama(["Ani", "Bima", "Citra"], "bima") == True)
    print(cari_nama(["Ani", "Bima", "Citra"], "Dina") == False)
    print(cari_nama([], "Ani") == False)


validasi_pencarian()
```

> Efisiensi tidak menggantikan validasi. Setelah optimisasi, hasil harus dibandingkan lagi dengan jawaban yang diharapkan.

# 9. Kesalahan yang Sering Terjadi

1. Menganggap program yang berjalan pasti sudah efisien.
2. Mengukur efisiensi hanya dari waktu satu kali percobaan pada data yang sangat kecil.
3. Menambah perulangan bersarang tanpa memeriksa apakah itu diperlukan.
4. Melupakan kasus list kosong atau target di posisi terakhir.
5. Mengoptimalkan kode sebelum hasilnya dipastikan benar.
6. Membuat banyak salinan data hanya untuk menampilkan hasil.
7. Menulis solusi yang sedikit lebih cepat tetapi sulit dibaca, tanpa kebutuhan yang jelas.

# 10. Kuis Singkat

1. Mengapa program yang benar masih perlu diperiksa efisiensi algoritmanya?
2. Apa perbedaan utama antara time complexity dan space complexity?
3. Mengapa pencarian satu kali berlabel `O(n)`, sedangkan pemeriksaan semua pasangan berlabel `O(n²)`?
4. Apa yang harus dilakukan setelah sebuah solusi dioptimalkan?

# 11. Latihan

Diberikan daftar harga belanja:

```python
harga = [12000, 8000, 15000, 8000]
```

Buat dua fungsi untuk menentukan **harga terendah**:

1. fungsi pertama boleh menggunakan cara yang kurang efisien,
2. fungsi kedua harus menelusuri data hanya satu kali.

Ketentuan:

1. Kedua fungsi harus mengembalikan nilai, bukan langsung mencetak hasil.
2. Tuliskan perkiraan time complexity dan space complexity masing-masing.
3. Buat minimal empat kasus uji:
   - harga terendah di awal,
   - harga terendah di akhir,
   - hanya satu data,
   - ada dua harga terendah yang sama.
4. Validasi bahwa kedua fungsi menghasilkan jawaban yang sama dan sesuai harapan.
5. Pilih salah satu solusi, lalu jelaskan alasannya dalam dua atau tiga kalimat.

> Jangan lupa menguji list kosong secara terpisah. Fungsi boleh menampilkan pesan yang jelas atau mengembalikan nilai khusus, asalkan perlakuannya konsisten dan dijelaskan.
