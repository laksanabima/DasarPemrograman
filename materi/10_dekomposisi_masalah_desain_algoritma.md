## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# PROBLEM DECOMPOSITION, ALGORITHMIC THINKING, ANALISIS INPUT-OUTPUT, DESAIN ALGORITMA, PSEUDOCODE, DAN FLOWCHART

# Capaian Pembelajaran

Setelah mempelajari materi ini, mahasiswa diharapkan mampu:

1. Menjelaskan konsep berpikir algoritmik (algorithmic thinking).
2. Menerapkan dekomposisi masalah untuk memecah masalah besar menjadi bagian kecil.
3. Melakukan analisis input-output untuk menentukan data masukan dan keluaran.
4. Mendesain algoritma dengan langkah-langkah yang sistematis.
5. Menuliskan algoritma dalam bentuk pseudocode.
6. Menggambarkan algoritma dalam bentuk flowchart menggunakan simbol yang benar.
7. Menerjemahkan pseudocode dan flowchart menjadi program Python.
8. Menggunakan alat bantu Flow2Python untuk menyusun flowchart dan membangkitkan kode Python.

## Review Materi Sebelumnya

Kita telah mempelajari struktur kontrol, fungsi, list, string, dan cara membuat kode yang rapi. Sekarang kita kembali ke akar: **bagaimana merancang solusi yang baik sebelum menulis kode**.

```mermaid
graph LR
    A[Masalah] --> B[Dekomposisi]
    B --> C[Analisis Input-Output]
    C --> D[Desain Algoritma]
    D --> E[Pseudocode]
    D --> F[Flowchart]
    E --> G[Program Python]
    F --> G
```

> Menulis kode tanpa desain ibarat membangun rumah tanpa denah: bisa jadi, tetapi sering salah dan berantakan.

# 1. Berpikir Algoritmik (Algorithmic Thinking)

## 1.1 Apa itu Berpikir Algoritmik?

Berpikir algoritmik adalah kemampuan **memecah masalah dan menyusun langkah penyelesaian yang logis, sistematis, dan terurut**.

> Intinya: bagaimana mengubah masalah yang rumit menjadi langkah-langkah sederhana yang bisa dikerjakan komputer.

## 1.2 Ciri Berpikir Algoritmik

1. **Memecah** masalah menjadi bagian kecil.
2. **Mengurutkan** langkah secara logis.
3. **Mengenali pola** yang berulang.
4. **Mengabstraksi** — fokus pada hal penting, abaikan detail yang tidak perlu.

## 1.3 Contoh Sederhana

Masalah: membuat kopi.

Berpikir algoritmik menghasilkan langkah:

1. Siapkan gelas.
2. Masukkan kopi dan gula.
3. Panaskan air.
4. Tuangkan air panas.
5. Aduk.
6. Selesai.

> Langkah yang jelas dan terurut adalah hasil dari berpikir algoritmik.

# 2. Dekomposisi Masalah (Problem Decomposition)

## 2.1 Apa itu Dekomposisi?

Dekomposisi adalah **memecah masalah besar menjadi sub-masalah yang lebih kecil** dan lebih mudah diselesaikan.

```mermaid
graph TD
    A[Masalah Besar] --> B[Sub-masalah 1]
    A --> C[Sub-masalah 2]
    A --> D[Sub-masalah 3]
    B --> E[Langkah 1a]
    B --> F[Langkah 1b]
```

## 2.2 Mengapa Perlu Dekomposisi?

1. Masalah kecil lebih **mudah dipahami**.
2. Setiap bagian bisa **diselesaikan terpisah**.
3. Kesalahan lebih **mudah dilacak**.
4. Bagian bisa **dipakai ulang**.

## 2.3 Contoh Dekomposisi

Masalah: **menghitung nilai akhir mahasiswa**.

Dekomposisi menjadi:

1. Menghitung **nilai akhir** dari tugas, UTS, dan UAS.
2. Menentukan **grade** dari nilai akhir.
3. Menentukan **status kelulusan** dari nilai akhir.

> Tiga sub-masalah yang lebih kecil dan jelas lebih mudah dikerjakan daripada satu masalah besar yang campur aduk.

# 3. Analisis Input-Output

## 3.1 Apa itu Analisis Input-Output?

Analisis input-output adalah **menentukan data yang masuk (input) dan data yang keluar (output)** sebelum menyusun algoritma.

## 3.2 Pertanyaan Kunci

1. **Input:** data apa yang dibutuhkan program?
2. **Proses:** apa yang dilakukan terhadap input?
3. **Output:** hasil apa yang harus ditampilkan?

## 3.3 Contoh Analisis Input-Output

Kasus: **menghitung nilai akhir mahasiswa**.

| Komponen | Rincian | Tipe data |
| ---- | ---- | ---- |
| Input | `tugas` | float |
| Input | `uts` | float |
| Input | `uas` | float |
| Proses | `nilai_akhir = 0.2*tugas + 0.3*uts + 0.5*uas` | float |
| Proses | menentukan `grade` | string |
| Proses | menentukan `status` | string |
| Output | `nilai_akhir`, `grade`, `status` | float, string |

> Analisis input-output membuat kita tahu persis data apa yang terlibat sebelum menulis algoritma.

# 4. Desain Algoritma

## 4.1 Langkah Menyusun Algoritma

1. **Pahami masalah** — apa yang ingin diselesaikan?
2. **Dekomposisi** — pecah menjadi sub-masalah.
3. **Analisis input-output** — tentukan data masuk dan keluar.
4. **Susun langkah** — tulis langkah secara logis dan berurutan.
5. **Uji** — telusuri langkah dengan contoh data.

## 4.2 Contoh Desain Algoritma

Kasus: **menghitung nilai akhir mahasiswa**.

Algoritma:

1. Mulai.
2. Masukkan nilai tugas, UTS, dan UAS.
3. Hitung nilai akhir dengan rumus.
4. Tentukan grade berdasarkan nilai akhir.
5. Tentukan status kelulusan.
6. Tampilkan nilai akhir, grade, dan status.
7. Selesai.

# 5. Pseudocode

## 5.1 Apa itu Pseudocode?

Pseudocode adalah **penulisan algoritma menggunakan bahasa sederhana** yang menyerupai struktur program, tanpa terikat aturan bahasa pemrograman tertentu.

## 5.2 Contoh Pseudocode

Kasus: **menghitung nilai akhir mahasiswa**.

```
PROGRAM HitungNilaiAkhir

KAMUS
    tugas, uts, uas, nilai_akhir : real
    grade, status : string

START
    // INPUT
    INPUT(tugas)
    INPUT(uts)
    INPUT(uas)

    // PROSES: hitung nilai akhir
    nilai_akhir ← (tugas * 0.2) + (uts * 0.3) + (uas * 0.5)

    // PROSES: tentukan grade
    IF nilai_akhir >= 85 THEN
        grade ← "A"
    ELSE IF nilai_akhir >= 75 THEN
        grade ← "B"
    ELSE IF nilai_akhir >= 60 THEN
        grade ← "C"
    ELSE IF nilai_akhir >= 50 THEN
        grade ← "D"
    ELSE
        grade ← "E"
    END IF

    // PROSES: tentukan status
    IF nilai_akhir >= 60 THEN
        status ← "Lulus"
    ELSE
        status ← "Tidak Lulus"
    END IF

    // OUTPUT
    OUTPUT(nilai_akhir)
    OUTPUT(grade)
    OUTPUT(status)
END
```

# 6. Flowchart

## 6.1 Apa itu Flowchart?

Flowchart adalah **gambaran visual** algoritma menggunakan simbol-simbol standar yang dihubungkan anak panah.

| Simbol | Fungsi |
| ---- | ---- |
| Oval | Mulai / selesai |
| Jajar genjang | Input / output |
| Persegi panjang | Proses |
| Belah ketupat | Keputusan (kondisi) |
| Anak panah | Alur / arah |

## 6.2 Contoh Flowchart

Kasus: **menghitung nilai akhir mahasiswa**.

```mermaid
flowchart TD
    A[Mulai] --> B[Input tugas, uts, uas]
    B --> C[nilai_akhir = 0.2*tugas + 0.3*uts + 0.5*uas]
    C --> D{nilai_akhir >= 85?}
    D -- ya --> E[grade = A]
    D -- tidak --> F{nilai_akhir >= 75?}
    F -- ya --> G[grade = B]
    F -- tidak --> H{nilai_akhir >= 60?}
    H -- ya --> I[grade = C]
    H -- tidak --> J{nilai_akhir >= 50?}
    J -- ya --> K[grade = D]
    J -- tidak --> L[grade = E]
    E --> M{nilai_akhir >= 60?}
    G --> M
    I --> M
    K --> M
    L --> M
    M -- ya --> N[status = Lulus]
    M -- tidak --> O[status = Tidak Lulus]
    N --> P[Output nilai_akhir, grade, status]
    O --> P
    P --> Q[Selesai]
```

# 7. Dari Pseudocode/Flowchart ke Python

Pseudocode dan flowchart adalah **rancangan**. Program Python adalah **wujud nyata** rancangan tersebut.

```python
def hitung_nilai_akhir(tugas, uts, uas):
    return (tugas * 0.2) + (uts * 0.3) + (uas * 0.5)


def tentukan_grade(nilai):
    if nilai >= 85:
        return "A"
    elif nilai >= 75:
        return "B"
    elif nilai >= 60:
        return "C"
    elif nilai >= 50:
        return "D"
    else:
        return "E"


def tentukan_status(nilai):
    if nilai >= 60:
        return "Lulus"
    else:
        return "Tidak Lulus"


def main():
    tugas = float(input("Nilai tugas: "))
    uts = float(input("Nilai UTS: "))
    uas = float(input("Nilai UAS: "))

    nilai_akhir = hitung_nilai_akhir(tugas, uts, uas)
    grade = tentukan_grade(nilai_akhir)
    status = tentukan_status(nilai_akhir)

    print(f"Nilai akhir: {nilai_akhir:.2f}")
    print(f"Grade: {grade}")
    print(f"Status: {status}")


main()
```

Perhatikan bahwa **dekomposisi** tadi menjadi tiga fungsi (`hitung_nilai_akhir`, `tentukan_grade`, `tentukan_status`) — satu fungsi untuk satu sub-masalah.

# 8. Lab: Menggunakan Flow2Python

**Flow2Python** adalah aplikasi pembuat flowchart yang dapat **membangkitkan kode Python** dari flowchart yang kita susun. Aplikasi ini cocok untuk latihan mendesain algoritma.

![Tampilan aplikasi Flow2Python](../.gitbook/assets/flow2python.png)

Akses aplikasi: <https://flow2python.vercel.app/>

## Langkah Praktikum

1. Buka <https://flow2python.vercel.app/>.
2. **Tentukan kasus** yang akan diselesaikan (misalnya menentukan bilangan ganjil/genap, atau menghitung diskon).
3. **Susun flowchart** dengan simbol yang sesuai: mulai, input, proses, keputusan, output, selesai.
4. **Periksa alur** — pastikan anak panah menghubungkan langkah dengan benar.
5. Gunakan fitur **generate** untuk membangkitkan kode Python dari flowchart.
6. **Bandingkan** kode hasil generate dengan kode yang Anda tulis manual.
7. **Jalankan** kode Python dan verifikasi hasilnya dengan beberapa kasus uji.

> Dengan Flow2Python, mahasiswa dapat langsung melihat hubungan antara flowchart dan kode Python yang dihasilkannya.

# 9. Kesalahan Umum

1. **Langsung menulis kode** tanpa desain algoritma terlebih dahulu.
2. **Tidak melakukan dekomposisi** sehingga langkah campur aduk.
3. **Salah menentukan input-output**, sehingga data tidak lengkap.
4. **Pseudocode tidak konsisten** dengan flowchart.
5. **Simbol flowchart salah** (misalnya proses memakai simbol keputusan).
6. **Alur flowchart tidak jelas** — anak panah tidak terhubung dengan benar.
7. **Lupa menguji algoritma** dengan contoh data sebelum diimplementasikan.

# Kuis Cepat

**1.** Apa yang dimaksud dengan dekomposisi masalah?

**2.** Sebutkan tiga pertanyaan kunci dalam analisis input-output.

**3.** Simbol flowchart apa yang digunakan untuk **keputusan/kondisi**?

**4.** Apa perbedaan pseudocode dan program Python?

**5.** Urutkan tahapan yang benar:

```
a) desain algoritma → dekomposisi → analisis input-output → pseudocode
b) dekomposisi → analisis input-output → desain algoritma → pseudocode
c) pseudocode → dekomposisi → analisis input-output → desain algoritma
```

**6.** Masalah "menghitung total belanja dengan diskon" dapat didekomposisi menjadi sub-masalah apa saja?

**7.** Mengapa flowchart dan pseudocode dibuat **sebelum** menulis program?

# Tugas

## Latihan 1: Analisis Input-Output

Untuk setiap kasus berikut, tentukan input, proses, dan output:

1. Menghitung konversi suhu Celsius ke Fahrenheit.
2. Menentukan bilangan ganjil atau genap.
3. Menghitung tarif parkir berdasarkan durasi.

## Latihan 2: Desain Algoritma dan Pseudocode

Pilih **satu** kasus dari Latihan 1, lalu:

1. Lakukan dekomposisi masalah.
2. Tuliskan algoritma (langkah berurutan).
3. Tuliskan pseudocode dengan struktur yang benar.

## Latihan 3: Flowchart

Gambarkan flowchart dari pseudocode pada Latihan 2 menggunakan **Flow2Python**. Pastikan simbol yang digunakan benar dan alurnya jelas.

## Latihan 4: Implementasi Python

Terjemahkan pseudocode/flowchart tersebut menjadi program Python, lalu jalankan dan verifikasi hasilnya dengan minimal tiga kasus uji.

## Ketentuan

1. Dikerjakan secara individu.
2. Pseudocode, flowchart, dan program Python harus **konsisten** satu sama lain.
3. Flowchart dibuat menggunakan Flow2Python (sertakan screenshot).
4. Program Python harus berjalan benar dan terverifikasi.
5. Kumpulkan pseudocode, screenshot flowchart, dan file program Python beserta outputnya.
