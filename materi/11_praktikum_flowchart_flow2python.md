## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# PRAKTIKUM PERANCANGAN ALGORITMA DAN FLOWCHART LANJUTAN DENGAN FLOW2PYTHON

# Capaian Pembelajaran

Setelah menyelesaikan praktikum ini, mahasiswa diharapkan mampu:

1. Memahami alur kerja perancangan logika program visual menggunakan alat bantu **Flow2Python**.
2. Mengimplementasikan perulangan (*iteration / loop*) dan percabangan (*selection*) dalam diagram alir (*flowchart*).
3. Merancang logika pemrosesan kumpulan data (konsep *Array / List*) melalui visualisasi perulangan dan indeks.
4. Menerapkan penanganan logika nyata seperti akumulasi nilai, validasi input, pencarian nilai ekstrem, dan penghitungan berulang.
5. Memodelkan algoritma dalam bentuk **Pseudocode** terstandar sebelum dipraktikkan langsung pada Flow2Python.
6. Mengekspor rancangan flowchart menjadi kode Python yang valid dan menguji hasil eksekusinya.

---

## Review Singkat Pertemuan 10

Pada pertemuan sebelumnya, kita telah mempelajari dasar berpikir algoritmik (*algorithmic thinking*), dekomposisi masalah, serta pengenalan awal [Flow2Python](https://flow2python.vercel.app/). 

Pada pertemuan ke-11 ini, kita tidak langsung masuk ke arsitektur kode berskala besar yang berat. Kita akan memperkuat intuisi logika komputasi secara langsung melalui **Hands-on Lab Flow2Python** di kelas. Kita akan membedah logika studi kasus nyata ke dalam format **Pseudocode**, lalu bersama-sama menyusun diagram alirnya pada kanvas Flow2Python:
- **Sequence** (urutan input dan inisialisasi variabel)
- **Selection** (kondisi/percabangan keputusan)
- **Iteration** (perulangan berbasis kondisi counter)
- **Array / List Processing** (pemrosesan data berurutan)

---

# 1. Menguasai Node & Alur Perulangan pada Flow2Python

Aplikasi **Flow2Python** (versi website di [https://flow2python.vercel.app](https://flow2python.vercel.app) atau desktop di [https://github.com/laksanabima/flow2python/releases/tag/v1.26.12.1](https://github.com/laksanabima/flow2python/releases/tag/v1.26.12.1)) memiliki node-node visual terstandar yang langsung dipetakan ke sintaks Python.

## 1.1 Anatomi Node Flow2Python

| Node | Tipe Data / Konfigurasi | Representasi Python | Fungsi & Peran |
| :--- | :--- | :--- | :--- |
| **Start** | - | Awal program | Titik awal diagram alir (*source handle: out*). |
| **Input** | `variable`, `prompt`, `varType` (`int`/`float`/`str`) | `var = int(input("..."))` | Menerima masukan dari pengguna dengan tipe data tertentu. |
| **Process** | `label` (ekspresi assignment / perhitungan) | `total = total + harga` | Menjalankan perhitungan atau manipulasi variabel. |
| **Decision** | `label` (kondisi boolean) | `if ...: / else:` | Percabangan keputusan dua arah (*True / False*). |
| **Loop** | `label` (kondisi perulangan) | `while kondisi:` | Mengulang blok instruksi selama kondisi terpenuhi. Memiliki dua cabang keluar: **Body** dan **Selesai (Done)**. |
| **Output** | `variable` / teks / koma | `print(...)` | Menampilkan hasil ke layar konsol. |
| **End** | - | Akhir program | Titik henti eksekusi diagram. |

## 1.2 Aturan Menghubungkan Loop di Flow2Python

1. **Inisialisasi:** Variabel pencacah (*counter*) atau penampung (*accumulator*) harus diatur nilainya sebelum menyentuh node `Loop`.
2. **Handle `Body`:** Menghubungkan node loop ke instruksi pertama yang ingin diulang (blok badan loop).
3. **Loop-back Edge:** Di akhir badan perulangan, panah dari node proses pembaruan pencacah harus ditarik **kembali ke node Loop** (`targetHandle: in`).
4. **Handle `Done (Selesai)`:** Menghubungkan cabang keluar node loop ke instruksi berikutnya ketika kondisi loop sudah bernilai *False*.

> **Catatan Praktik Kelas:** Diagram alir untuk setiap studi kasus di bawah ini akan kita bangun dan simulasikan bersama-sama secara langsung di aplikasi Flow2Python.

---

# 2. Studi Kasus 1: Kasir Toko & Akumulasi Transaksi

Kasus ini mensimulasikan sistem kasir mini di mana kasir memasukkan jumlah belanjaan $N$ barang, lalu menjumlahkan harga tiap barang secara berulang untuk mendapatkan total bayar dan rata-rata harga per barang.

## 2.1 Dekomposisi & Analisis Input-Output

- **Input:**
  - `jumlah_barang` (integer)
  - `harga` (real/float, diinput berulang kali sebanyak `jumlah_barang`)
- **Proses:**
  - Inisialisasi: `total ← 0.0`, `counter ← 1`
  - Perulangan selama `counter <= jumlah_barang`:
    - Masukkan `harga`
    - Akumulasi: `total ← total + harga`
    - Naikkan pencacah: `counter ← counter + 1`
  - Setelah selesai perulangan:
    - Hitung rata-rata: `rata_rata ← total / jumlah_barang`
- **Output:**
  - `total` belanja
  - `rata_rata` harga per barang

## 2.2 Pseudocode Kasir Toko

```
PROGRAM HitungKasirToko

KAMUS
    jumlah_barang, counter : integer
    harga, total, rata_rata : real

START
    // INPUT
    INPUT(jumlah_barang)

    // INISIALISASI
    total ← 0.0
    counter ← 1

    // ITERASI: Akumulasi belanjaan
    WHILE counter <= jumlah_barang
        INPUT(harga)
        total ← total + harga
        counter ← counter + 1
    END WHILE

    // PROSES: Hitung rata-rata
    rata_rata ← total / jumlah_barang

    // OUTPUT
    OUTPUT(total)
    OUTPUT(rata_rata)
END
```

> **Aktivitas Lab:** Buat diagram alir dari pseudocode di atas menggunakan Flow2Python, lakukan *Generate Python Code*, dan verifikasi hasilnya!

---

# 3. Studi Kasus 2: Validasi Input & Keamanan PIN ATM

Dalam aplikasi perbankan, pengguna memiliki batas percobaan memasukkan nomor PIN. Jika PIN benar, akses dibuka. Jika salah hingga 3 kali berturut-turut, sistem otomatis memblokir kartu. Kasus ini memadukan **Loop** dengan **Selection** bertingkat.

## 3.1 Dekomposisi & Analisis Input-Output

- **Input:**
  - `pin_input` (integer, diinput berulang)
- **Konstanta / Penanda:**
  - PIN Rahasia: `123456`
  - Maksimal percobaan: `3`
- **Proses:**
  - Inisialisasi: `percobaan ← 1`, `berhasil ← 0`
  - Perulangan selama `percobaan <= 3 AND berhasil = 0`:
    - Masukkan `pin_input`
    - Evaluasi kondisi:
      - JIKA `pin_input = 123456` MAKA `berhasil ← 1`
      - SELAIN ITU naikkan `percobaan ← percobaan + 1`
  - Setelah perulangan:
    - JIKA `berhasil = 1` MAKA tampilkan pesan berhasil
    - SELAIN ITU tampilkan pesan akun diblokir
- **Output:**
  - Pesan status akses

## 3.2 Pseudocode Validasi PIN ATM

```
PROGRAM ValidasiPinAtm

KAMUS
    pin_input, percobaan, berhasil : integer

START
    // INISIALISASI
    percobaan ← 1
    berhasil ← 0

    // ITERASI: Memeriksa PIN hingga batas percobaan
    WHILE percobaan <= 3 AND berhasil = 0
        INPUT(pin_input)
        
        IF pin_input = 123456 THEN
            berhasil ← 1
        ELSE
            percobaan ← percobaan + 1
        END IF
    END WHILE

    // SELECTION: Penentuan akses akhir
    IF berhasil = 1 THEN
        OUTPUT("PIN Benar. Akses diterima!")
    ELSE
        OUTPUT("Akses Ditolak! Akun Diblokir.")
    END IF
END
```

> **Aktivitas Lab:** Pada Flow2Python, gunakan node `Loop` dengan kondisi `percobaan <= 3 and berhasil == 0`, lalu masukkan node `Decision` di dalam handle `Body` untuk mengevaluasi PIN.

---

# 4. Studi Kasus 3: Simulasi Pemrosesan Array / List

Bagaimana memodelkan pemrosesan sekumpulan data (*array/list*) dalam diagram alir dan pseudocode?

Secara komputasi, sekumpulan data diproses secara terurut menggunakan **pencacah indeks (*index pointer*)** mulai dari indeks `0` hingga `n - 1` (di mana `n` adalah panjang array).

Mari kita modelkan algoritma: **Menemukan Nilai Tertinggi (Maksimum) dan Menghitung Jumlah Mahasiswa yang Lulus dari Sekumpulan Nilai**.

## 4.1 Logika Penelusuran Elemen

Misalkan terdapat array nilai: `nilai_list = [65, 88, 45, 92, 70]` dengan ukuran $n = 5$.

Langkah pemrosesan:
1. Pointer indeks diatur: `i ← 0`.
2. Asumsikan elemen pertama adalah nilai tertinggi: `max_val ← nilai_list[0]`.
3. Penampung kelulusan diatur: `lulus_count ← 0`.
4. Lakukan penelusuran selama `i < n`:
   - Ambil nilai elemen saat ini: `curr ← nilai_list[i]`
   - Jika `curr > max_val`, maka perbarui `max_val ← curr`
   - Jika `curr >= 60`, maka tambahkan `lulus_count ← lulus_count + 1`
   - Geser pointer ke elemen berikutnya: `i ← i + 1`
5. Tampilkan `max_val` dan `lulus_count`.

## 4.2 Pseudocode Pemrosesan Array

```
PROGRAM CariMaksimumDanLulus

KAMUS
    nilai_list : ARRAY OF real
    n, i, lulus_count : integer
    max_val, curr : real

START
    // INISIALISASI DATA
    nilai_list ← [65, 88, 45, 92, 70]
    n ← 5
    i ← 0
    max_val ← nilai_list[0]
    lulus_count ← 0

    // ITERASI: Menelusuri seluruh elemen array
    WHILE i < n
        curr ← nilai_list[i]

        // SELECTION 1: Evaluasi nilai maksimum
        IF curr > max_val THEN
            max_val ← curr
        END IF

        // SELECTION 2: Evaluasi batas kelulusan
        IF curr >= 60 THEN
            lulus_count ← lulus_count + 1
        END IF

        // Pembaruan indeks
        i ← i + 1
    END WHILE

    // OUTPUT
    OUTPUT(max_val)
    OUTPUT(lulus_count)
END
```

> **Aktivitas Lab:** Di Flow2Python, gunakan node `Process` untuk inisialisasi list, lalu gunakan node `Loop` dengan kondisi `i < n` untuk membaca `nilai_list[i]`.

---

# 5. Panduan Praktikum Mandiri: Hands-on Flow2Python

Buka peramban (*browser*) Anda dan akses: **[https://flow2python.vercel.app/](https://flow2python.vercel.app/)**. atau

Download aplikasi terbaru di url **[https://github.com/laksanabima/flow2python/releases/tag/v1.26.12.1](https://github.com/laksanabima/flow2python/releases/tag/v1.26.12.1)**

## 5.1 Langkah Pembuatan Flowchart Berulang

1. **Tambahkan Node `Start`:** Seret atau klik node Start ke kanvas.
2. **Tambahkan Node `Input`:**
   - Atur nama variabel (contoh: `n`).
   - Tuliskan pesan prompt (contoh: `Masukkan batas perulangan: `).
   - Tentukan tipe data (`int`, `float`, atau `str`).
3. **Tambahkan Node `Process` Inisialisasi:**
   - Atur nilai awal counter (contoh: `counter = 1`).
4. **Tambahkan Node `Loop`:**
   - Isi ekspresi kondisi (contoh: `counter <= n`).
5. **Hubungkan Cabang `Body`:**
   - Tarik garis dari handle **Body** pada node Loop ke instruksi proses atau output pertama di dalam loop.
6. **Lakukan Update Nilai Counter:**
   - Gunakan node `Process`: `counter = counter + 1`.
   - Tarik garis balik (*loop-back*) dari node ini ke sisi atas node `Loop` (`targetHandle: in`).
7. **Hubungkan Cabang `Selesai` (Done):**
   - Tarik garis dari handle **Done (Selesai)** pada node Loop ke node `End` atau node ringkasan `Output`.
8. **Generate & Export:**
   - Klik tombol **Generate Python** untuk melihat dan memeriksa kode Python yang dibangkitkan.
   - Klik **Export JSON** untuk mengunduh berkas diagram sebagai bukti pengerjaan praktikum.

---



# 7. Tugas Praktikum Terbimbing

Kerjakan skenario dunia nyata berikut langsung pada aplikasi **Flow2Python**:

### Buat Flowchart 1
Praktikkan membuat diagram flowchart dari semua pseudocode dari pada pertemuan sesi ini (Pertemuan 11)! 

### Buat Flowchart 1 - Skenario Lab: Sistem Peringatan Suhu Mesin Pabrik

Sebuah mesin pendingin pabrik memonitor suhu ruangan selama *5* kali pencatatan berurutan secara otomatis.

**Kebutuhan Sistem:**
1. Gunakan perulangan sebanyak *5* kali (`counter = 1` sampai `5`).
2. Pada tiap putaran, minta masukan suhu (`suhu`, tipe `float`).
3. Akumulasikan total suhu untuk menghitung rata-rata suhu di akhir.
4. Jika ditemukan suhu melebihi *80.0°C*, tampilkan pesan peringatan seketika: `"BAHAYA: Suhu Melebihi Batas Aman!"`.
5. Setelah *5* kali pembacaan selesai, tampilkan rata-rata suhu ruangan.

### Nilai Tambah
Akan saya beri nilai tambah bagi yang mampu mengerjakan tugas proyek UTS menjadi diagram flowchart, tidak harus sama persis tapi bisa ambil dari judul UTS dan di implementasi ke flowchart sesuai dengan kreativitas masing-masing

### Format Pengumpulan
1. Tangkapan layar (*screenshot*) diagram alir lengkap dari kanvas Flow2Python.
2. Berkas ekspor JSON diagram flowchart (`.json`).
3. Salinan kode Python hasil generate dari Flow2Python beserta bukti tangkapan layar eksekusi program di terminal/IDLE.
