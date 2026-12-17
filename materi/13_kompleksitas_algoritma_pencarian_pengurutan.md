## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# TIME COMPLEXITY, SPACE COMPLEXITY, BIG O, ALGORITMA PENCARIAN DAN PENGURUTAN, PERBANDINGAN SOLUSI, DAN OPTIMISASI PERFORMA

# Capaian Pembelajaran

Setelah mempelajari materi ini, mahasiswa diharapkan mampu:

1. Menjelaskan kompleksitas waktu dan ruang serta notasi Big O.
2. Memperkirakan pertumbuhan kerja algoritma terhadap ukuran input.
3. Menganalisis dan membandingkan pencarian linear dan pencarian biner.
4. Menjelaskan cara kerja selection sort dan pengurutan bawaan Python.
5. Membandingkan solusi dengan mempertimbangkan waktu, memori, dan prasyarat data.
6. Menentukan langkah optimisasi sederhana berdasarkan kebutuhan dan pengukuran.

## Review Materi Sebelumnya

Pada pertemuan 12 kita mengintegrasikan sequence, selection, iteration, fungsi, list, dan pengujian ke dalam program manajemen data mahasiswa. Program tersebut dapat mencari data berdasarkan NIM. Pada pertemuan ini kita meninjau bagaimana beban kerja pencarian dan pengurutan berubah ketika jumlah data meningkat.

```mermaid
graph LR
    A[Ukuran Input] --> B[Analisis Operasi]
    B --> C[Time Complexity]
    B --> D[Space Complexity]
    C --> E[Perbandingan Algoritma]
    D --> E
    E --> F[Optimisasi yang Tepat]
```

> Kompleksitas algoritma membantu memperkirakan pola pertumbuhan kebutuhan waktu dan memori; bukan menjanjikan waktu pasti dalam detik.

# 1. Ukuran Input dan Pertumbuhan Kerja

Ukuran input biasanya dinyatakan dengan `n`. Untuk program manajemen data, `n` dapat berarti jumlah mahasiswa di dalam list.

Misalnya, pencarian linear pada 10 data dapat memeriksa sampai 10 NIM. Jika jumlah data menjadi 1.000, pencarian dapat memeriksa sampai 1.000 NIM. Fokus analisis bukan pada berapa detik satu proses berjalan di satu komputer, tetapi pada bagaimana jumlah operasi tumbuh ketika `n` bertambah.

## 1.1 Menghitung Operasi Sederhana

Satu langkah tanpa perulangan biasanya membutuhkan jumlah operasi tetap:

```python
nilai_pertama = daftar_nilai[0]
```

Jika daftar berisi `n` data dan program memeriksa seluruh elemen satu kali, jumlah operasi sebanding dengan `n`:

```python
for mahasiswa in daftar_mahasiswa:
    print(mahasiswa["nim"])
```

Perulangan bersarang yang masing-masing membandingkan banyak pasangan data dapat menghasilkan pertumbuhan kuadratik:

```python
for i in range(len(daftar)):
    for j in range(i + 1, len(daftar)):
        periksa_pasangan(daftar[i], daftar[j])
```

# 2. Time Complexity dan Notasi Big O

**Time complexity** menggambarkan bagaimana jumlah operasi algoritma tumbuh terhadap ukuran input. Notasi **Big O** menyatakan batas pertumbuhan asimtotik dengan menyederhanakan konstanta dan suku yang lebih kecil.

Contoh:

| Jumlah operasi | Big O | Contoh umum |
| ---- | ---- | ---- |
| Konstan | O(1) | Mengakses elemen list berdasarkan indeks |
| Bertambah secara logaritmik | O(log n) | Pencarian biner pada data terurut |
| Bertambah sebanding dengan data | O(n) | Satu lintasan pencarian linear |
| Bertambah sebanding dengan `n log n` | O(n log n) | Pengurutan efisien untuk data umum |
| Bertambah sebanding dengan kuadrat data | O(n²) | Perbandingan semua pasangan data |

Misalnya, `3n + 5` disederhanakan menjadi O(n), sedangkan `2n² + 4n + 1` menjadi O(n²). Big O tidak mencatat faktor konstan; algoritma O(n) pada satu implementasi belum tentu selalu lebih cepat daripada algoritma lain untuk input kecil.

## 2.1 Kasus Terbaik, Rata-rata, dan Terburuk

Jumlah operasi dapat berbeda bergantung pada letak data atau bentuk input:

- **Kasus terbaik:** input yang membutuhkan operasi paling sedikit.
- **Kasus rata-rata:** perkiraan kerja pada input yang umum.
- **Kasus terburuk:** input yang membutuhkan operasi paling banyak.

Dalam materi ini, saat hanya menuliskan Big O untuk sebuah algoritma, biasanya yang dimaksud adalah laju pertumbuhan kasus terburuk kecuali disebutkan lain.

# 3. Space Complexity

**Space complexity** menggambarkan kebutuhan ruang tambahan terhadap ukuran input. Bedakan ruang untuk data masukan dari ruang tambahan yang dibuat algoritma.

Contoh:

```python
jumlah = 0
for nilai in daftar_nilai:
    jumlah += nilai
```

Algoritma memakai beberapa variabel tambahan saja; ruang tambahannya O(1).

Sebaliknya, membuat list baru berisi satu nilai untuk setiap elemen input membutuhkan ruang tambahan O(n):

```python
nilai_urut = sorted(daftar_nilai)
```

> Penggunaan memori tambahan bisa menjadi trade-off: struktur tambahan dapat membuat pencarian lebih cepat, tetapi membutuhkan ruang dan pemeliharaan data.

# 4. Algoritma Pencarian

## 4.1 Pencarian Linear

Pencarian linear memeriksa data dari awal sampai nilai ditemukan atau semua data sudah diperiksa. Tidak ada syarat data harus terurut.

```python
def cari_linear(daftar, nim_dicari):
    for mahasiswa in daftar:
        if mahasiswa["nim"] == nim_dicari:
            return mahasiswa
    return None
```

| Kondisi | Perkiraan perbandingan | Time complexity |
| ---- | ----: | ---- |
| NIM berada di elemen pertama | 1 | O(1) |
| NIM berada di posisi rata-rata | Sejumlah bagian dari `n` | O(n) |
| NIM berada di akhir atau tidak ada | Sampai `n` | O(n) |

Pencarian linear hanya memakai beberapa variabel tambahan, sehingga space complexity tambahannya O(1).

## 4.2 Pencarian Biner

Pencarian biner membandingkan target dengan elemen tengah, lalu mengabaikan setengah rentang yang tidak mungkin berisi target. Syarat utamanya adalah data **sudah terurut berdasarkan kunci pencarian**.

```python
def cari_biner(daftar, nim_dicari):
    kiri = 0
    kanan = len(daftar) - 1

    while kiri <= kanan:
        tengah = (kiri + kanan) // 2
        nim_tengah = daftar[tengah]["nim"]

        if nim_tengah == nim_dicari:
            return daftar[tengah]
        if nim_tengah < nim_dicari:
            kiri = tengah + 1
        else:
            kanan = tengah - 1

    return None
```

Setiap langkah membagi rentang pencarian kira-kira menjadi dua, sehingga waktu kasus terburuknya O(log n). Implementasi iteratif menggunakan ruang tambahan O(1).

### Contoh Perbandingan

Untuk sekitar 1.000 data:

- Pencarian linear dapat memeriksa sampai sekitar 1.000 elemen.
- Pencarian biner hanya memerlukan sekitar 10 langkah pembagian rentang.

Pencarian biner tidak selalu menjadi pilihan yang lebih baik. Mengurutkan data memiliki biaya, dan data yang sering berubah dapat membuat proses menjaga urutan menjadi lebih mahal. Untuk daftar kecil atau pencarian yang jarang dilakukan, pencarian linear mungkin lebih sederhana dan memadai.

# 5. Algoritma Pengurutan

Pengurutan menata data menurut kunci, misalnya NIM secara menaik. Hasil pengurutan dapat memudahkan tampilan laporan dan memungkinkan pencarian biner.

## 5.1 Selection Sort

Selection sort mencari elemen terkecil pada bagian yang belum terurut, lalu menukarnya ke posisi berikutnya. Untuk `n` data, algoritma melakukan `n(n - 1) / 2` perbandingan, sehingga kompleksitas waktunya O(n²) pada kasus terbaik, rata-rata, dan terburuk.

```python
def selection_sort(daftar):
    hasil = daftar.copy()

    for i in range(len(hasil) - 1):
        indeks_minimum = i
        for j in range(i + 1, len(hasil)):
            if hasil[j]["nim"] < hasil[indeks_minimum]["nim"]:
                indeks_minimum = j
        hasil[i], hasil[indeks_minimum] = hasil[indeks_minimum], hasil[i]

    return hasil
```

Pada contoh ini, `daftar.copy()` membuat list baru, sehingga penggunaan ruang tambahannya O(n). Jika selection sort mengubah list yang sama tanpa membuat salinan, kebutuhan ruang tambahannya O(1). Selection sort mudah dipelajari, tetapi kurang sesuai untuk data besar.

## 5.2 Pengurutan Bawaan Python

Untuk program nyata, gunakan alat pengurutan bawaan kecuali ada alasan khusus untuk menulis algoritma sendiri:

```python
daftar_urut = sorted(daftar_mahasiswa, key=lambda item: item["nim"])
```

`sorted()` menghasilkan list baru dan tidak mengubah list masukan. `daftar_mahasiswa.sort(key=...)` mengurutkan list secara langsung.

Pengurutan list Python menggunakan Timsort, yang memanfaatkan bagian data yang sudah terurut. Kompleksitas waktunya O(n log n) pada kasus terburuk dan dapat mendekati O(n) untuk data yang sudah atau hampir terurut. Proses pengurutan membutuhkan ruang tambahan.

| Algoritma/metode | Time complexity | Space complexity tambahan | Catatan |
| ---- | ---- | ---- | ---- |
| Selection sort | O(n²) | O(1) jika in-place; O(n) jika membuat salinan | Sederhana, tidak cocok untuk data besar |
| `sorted()` / `list.sort()` | O(n log n) terburuk; O(n) pada data terurut/hampir terurut | O(n) | Pilihan umum untuk mengurutkan data Python |

# 6. Membandingkan Solusi dan Memilih Optimisasi

| Kebutuhan | Solusi | Trade-off |
| ---- | ---- | ---- |
| Data sedikit, pencarian jarang | Pencarian linear | Sederhana, tidak butuh persiapan |
| Data sudah terurut, pencarian berulang | Pencarian biner | Cepat, tetapi urutan harus dijaga |
| Mengurutkan data ukuran umum | `sorted()` atau `list.sort()` | Cepat dan mudah dipelihara; ada kebutuhan ruang |
| Belajar konsep dasar pengurutan | Selection sort | Mudah ditelusuri; waktu O(n²) |

Langkah optimisasi yang baik:

1. Pastikan program menghasilkan keluaran yang benar dan memiliki pengujian.
2. Amati bagian yang benar-benar lambat atau boros memori.
3. Analisis ukuran data dan pola penggunaan.
4. Pilih algoritma atau struktur data yang sesuai.
5. Ukur kembali dan pastikan hasil program tidak berubah.

> Jangan mengoptimalkan kode secara spekulatif. Utamakan kebenaran, keterbacaan, dan bukti pengukuran.

# 7. Ringkasan

1. Time complexity menjelaskan pertumbuhan jumlah operasi; space complexity menjelaskan pertumbuhan ruang yang dibutuhkan.
2. Big O menyederhanakan pola pertumbuhan dan bukan ukuran waktu dalam detik.
3. Pencarian linear bekerja pada data apa pun dengan kasus terburuk O(n); pencarian biner memerlukan data terurut dan memiliki kasus terburuk O(log n).
4. Selection sort memiliki waktu O(n²); pengurutan bawaan Python lebih sesuai untuk kebutuhan umum.
5. Memilih algoritma merupakan kompromi antara waktu, memori, kemudahan, serta prasyarat data.

## Latihan

1. Hitung jumlah perbandingan maksimum pencarian linear untuk 500 mahasiswa.
2. Jelaskan mengapa pencarian biner pada daftar yang belum terurut dapat menghasilkan jawaban yang salah.
3. Berapa jumlah perbandingan selection sort untuk 5 elemen? Tunjukkan perhitungannya.
4. Bandingkan `sorted(data)` dengan `data.sort()` dari sisi perubahan terhadap list asal.
5. Buat rekomendasi algoritma pencarian untuk data kelas berisi 20 mahasiswa yang jarang dicari dan untuk arsip berisi 100.000 data yang sering dicari. Jelaskan trade-off.

## Praktikum Lanjutan

Praktik implementasi, pencatatan jumlah operasi, dan perbandingan algoritma tersedia di [Hands-on Lab Kompleksitas, Pencarian, dan Pengurutan](13_hands_on_lab_kompleksitas_pencarian_pengurutan.md).
