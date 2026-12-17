## Universitas Harkat Negeri
### SIF3002 — Dasar Pemrograman

Bima Laksana Putra, S.ST., M.M.

# IMPLEMENTASI PROGRAM LENGKAP, INTEGRASI KONSEP, STUDI KASUS MANAJEMEN DATA SEDERHANA, DOKUMENTASI, DAN TESTING

# Capaian Pembelajaran

Setelah mempelajari materi ini, mahasiswa diharapkan mampu:

1. Mengintegrasikan sequence, selection, iteration, fungsi, list, dan string dalam satu program sederhana.
2. Menerjemahkan analisis input-output menjadi program Python yang terstruktur.
3. Membuat manajemen data sederhana dengan operasi tambah, tampil, cari, dan ringkasan.
4. Memvalidasi input agar program tidak langsung gagal saat pengguna salah memasukkan data.
5. Menulis dokumentasi singkat yang menjelaskan cara memakai program dan fungsi program.
6. Menyusun serta menjalankan pengujian sederhana untuk memverifikasi hasil program.

## Review Materi Sebelumnya

Kita sudah belajar merancang algoritma, menulis pseudocode, dan mempraktikkan flowchart. Sekarang saatnya merangkai konsep-konsep itu menjadi **satu program kecil yang utuh**.

Program lengkap tidak harus panjang atau rumit. Program cukup memiliki:

1. tujuan yang jelas,
2. data yang terorganisasi,
3. fungsi-fungsi kecil,
4. menu yang mudah dipakai,
5. dokumentasi singkat,
6. pengujian untuk memastikan hasilnya benar.

```mermaid
graph LR
    A[Masalah Sederhana] --> B[Analisis Input-Output]
    B --> C[Fungsi-Fungsi Kecil]
    C --> D[Menu Program]
    D --> E[Dokumentasi]
    D --> F[Testing]
    E --> G[Program Siap Dipakai]
    F --> G
```

> Pertemuan ini berfokus pada program yang **kecil, jelas, dan bisa diuji**, bukan program yang rumit.

Panduan praktik langkah demi langkah tersedia di [Hands-on Lab: Membangun Program Daftar Tugas](12_hands_on_lab_daftar_tugas.md).

# 1. Studi Kasus: Daftar Tugas Sederhana

Kita akan membuat program **Daftar Tugas**. Program ini membantu pengguna mencatat tugas yang belum dikerjakan.

Setiap tugas hanya memiliki dua data:

1. nama tugas,
2. status tugas: `belum` atau `selesai`.

Fitur program dibatasi agar tetap nyaman dipelajari:

1. menambahkan tugas,
2. menampilkan semua tugas,
3. mencari tugas berdasarkan nama,
4. menandai tugas sebagai selesai,
5. menampilkan ringkasan jumlah tugas.

Data hanya disimpan selama program berjalan. Jika program ditutup, data akan hilang. Itu sudah cukup untuk pertemuan ini.

## 1.1 Analisis Input-Output

| Bagian | Data atau proses | Bentuk |
| ---- | ---- | ---- |
| Input | Nama tugas | string |
| Input | Pilihan menu | string |
| Data | Daftar tugas | list |
| Proses | Menambah, mencari, menandai selesai, dan menghitung ringkasan | fungsi |
| Output | Daftar tugas, hasil pencarian, dan ringkasan | teks |

Satu tugas disimpan sebagai dictionary, lalu seluruh tugas disimpan dalam list:

```python
tugas = {"nama": "Belajar Python", "status": "belum"}
daftar_tugas = [tugas]
```

> Dictionary dipakai agar setiap data punya nama yang jelas: `nama` dan `status`.

# 2. Integrasi Konsep dalam Satu Program

Program ini menggabungkan konsep yang sudah dipelajari:

| Konsep | Tempat dipakai |
| ---- | ---- |
| Sequence | Langkah berurutan di dalam setiap fungsi |
| Selection | Memilih menu dan menentukan status tugas |
| Iteration | Menampilkan dan mencari data dalam list |
| Fungsi | Memecah setiap fitur menjadi bagian kecil |
| Parameter | Mengirim `daftar_tugas` ke fungsi |
| Return value | Mengembalikan hasil pencarian atau jumlah tugas |
| List | Menyimpan banyak tugas |
| String | Mengolah nama tugas agar pencarian tidak sensitif huruf besar/kecil |

```mermaid
graph TD
    A[main] --> B[tampilkan_menu]
    A --> C[tambah_tugas]
    A --> D[tampilkan_tugas]
    A --> E[cari_tugas]
    A --> F[tandai_selesai]
    A --> G[ringkasan]
```

> Setiap fungsi mengerjakan **satu tugas saja**. Ini membuat program lebih mudah dibaca dan diperbaiki.

# 3. Pseudocode Program

```
PROGRAM DaftarTugas

KAMUS
    daftar_tugas : list
    pilihan : string

START
    daftar_tugas ← []

    REPEAT
        tampilkan menu
        INPUT(pilihan)

        IF pilihan = "1" THEN
            tambah tugas
        ELSE IF pilihan = "2" THEN
            tampilkan semua tugas
        ELSE IF pilihan = "3" THEN
            cari tugas
        ELSE IF pilihan = "4" THEN
            tandai tugas selesai
        ELSE IF pilihan = "5" THEN
            tampilkan ringkasan
        ELSE IF pilihan = "0" THEN
            OUTPUT("Program selesai.")
        ELSE
            OUTPUT("Menu tidak dikenal.")
        END IF
    UNTIL pilihan = "0"
END
```

> Menu membuat program tetap sederhana. Pengguna memilih satu pekerjaan dalam satu waktu.

# 4. Dokumentasi Program

Dokumentasi tidak harus panjang. Untuk program kecil, cukup jelaskan:

1. apa yang dilakukan program,
2. data apa yang disimpan,
3. cara menjalankan program,
4. arti setiap menu.

Contoh dokumentasi di bagian atas file:

```python
"""
Program Daftar Tugas Sederhana

Program ini menyimpan daftar tugas selama program berjalan.
Pengguna dapat menambah, menampilkan, mencari, dan menandai tugas selesai.

Menu:
1. Tambah tugas
2. Tampilkan semua tugas
3. Cari tugas
4. Tandai tugas selesai
5. Tampilkan ringkasan
0. Keluar
"""
```

Fungsi juga diberi docstring singkat:

```python
def cari_tugas(daftar_tugas, kata_kunci):
    """Mengembalikan tugas yang namanya mengandung kata kunci."""
```

> Dokumentasi yang baik menjawab pertanyaan: **program ini untuk apa, dan bagaimana memakainya?**

# 5. Validasi Input Sederhana

Program yang nyaman dipakai tidak langsung gagal saat input kosong atau menu salah.

Beberapa pemeriksaan sederhana:

1. nama tugas tidak boleh kosong,
2. menu yang tidak dikenal menampilkan pesan, bukan membuat program berhenti,
3. pencarian yang tidak menemukan data menampilkan pesan yang jelas,
4. tugas yang sudah selesai tidak perlu ditandai ulang.

```python
nama = input("Nama tugas: ").strip()

if nama == "":
    print("Nama tugas tidak boleh kosong.")
```

`.strip()` menghapus spasi di awal dan akhir teks. Ini membantu jika pengguna tidak sengaja menekan tombol spasi.

# 6. Implementasi Program

Program berikut sengaja dibuat langsung dan mudah ditelusuri. Setiap fitur dipisah menjadi fungsi.

```python
"""
Program Daftar Tugas Sederhana

Program ini menyimpan daftar tugas selama program berjalan.
Pengguna dapat menambah, menampilkan, mencari, dan menandai tugas selesai.
"""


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


def tambah_tugas(daftar_tugas):
    """Menambahkan satu tugas baru jika namanya tidak kosong."""
    nama = input("Nama tugas: ").strip()

    if nama == "":
        print("Nama tugas tidak boleh kosong.")
        return

    tugas = {"nama": nama, "status": "belum"}
    daftar_tugas.append(tugas)
    print("Tugas berhasil ditambahkan.")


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


def main():
    """Menjalankan menu utama program."""
    daftar_tugas = []

    while True:
        tampilkan_menu()
        pilihan = input("Pilih menu: ").strip()

        if pilihan == "1":
            tambah_tugas(daftar_tugas)
        elif pilihan == "2":
            tampilkan_tugas(daftar_tugas)
        elif pilihan == "3":
            tampilkan_hasil_cari(daftar_tugas)
        elif pilihan == "4":
            tandai_selesai(daftar_tugas)
        elif pilihan == "5":
            tampilkan_ringkasan(daftar_tugas)
        elif pilihan == "0":
            print("Program selesai. Terima kasih.")
            break
        else:
            print("Menu tidak dikenal. Silakan pilih 0 sampai 5.")


main()
```

## 6.1 Yang Perlu Diperhatikan

1. `daftar_tugas` dibuat sekali di `main()`, lalu dikirim ke fungsi yang membutuhkan data.
2. Nomor yang dilihat pengguna dimulai dari 1, sedangkan indeks list dimulai dari 0. Karena itu program memakai `nomor - 1`.
3. `cari_tugas()` mengembalikan list hasil. Fungsi ini tidak langsung mencetak, sehingga mudah diuji.
4. `hitung_ringkasan()` juga mengembalikan nilai, bukan langsung mencetak.

> Fungsi yang mengembalikan nilai lebih mudah diuji daripada fungsi yang hanya menampilkan teks.

# 7. Testing dan Verifikasi Hasil

Testing berarti mencoba program dengan data yang hasilnya **sudah kita ketahui**.

Kita tidak perlu alat pengujian yang rumit. Untuk fungsi murni, kita bisa membandingkan hasil aktual dengan hasil yang diharapkan.

## 7.1 Kasus Uji Pencarian

| Data awal | Input | Harapan |
| ---- | ---- | ---- |
| Belajar Python, Buat Laporan | `python` | 1 tugas ditemukan |
| Belajar Python, Buat Laporan | `UAS` | tidak ada tugas |

```python
data_uji = [
    {"nama": "Belajar Python", "status": "belum"},
    {"nama": "Buat Laporan", "status": "selesai"},
]

hasil = cari_tugas(data_uji, "python")
print(len(hasil) == 1)

hasil_kosong = cari_tugas(data_uji, "UAS")
print(len(hasil_kosong) == 0)
```

Jika kedua baris menampilkan `True`, pencarian sesuai harapan.

## 7.2 Kasus Uji Ringkasan

| Data | Total | Selesai | Belum |
| ---- | ---- | ---- | ---- |
| 2 tugas belum, 1 tugas selesai | 3 | 1 | 2 |
| tidak ada tugas | 0 | 0 | 0 |

```python
data_uji = [
    {"nama": "Belajar Python", "status": "belum"},
    {"nama": "Buat Flowchart", "status": "selesai"},
    {"nama": "Kerjakan Latihan", "status": "belum"},
]

total, selesai, belum = hitung_ringkasan(data_uji)

print(total == 3)
print(selesai == 1)
print(belum == 2)
```

## 7.3 Jejak Uji Menu

Selain menguji fungsi, program menu juga perlu dicoba secara manual.

Contoh jejak uji:

1. Pilih menu `1`, masukkan `Belajar Python`.
2. Pilih menu `1`, masukkan `Buat Laporan`.
3. Pilih menu `2`, pastikan kedua tugas tampil dengan status `belum`.
4. Pilih menu `4`, masukkan nomor `1`.
5. Pilih menu `5`, pastikan ringkasannya: total 2, selesai 1, belum 1.
6. Pilih menu `9`, pastikan program menampilkan pesan menu tidak dikenal dan tidak berhenti mendadak.
7. Pilih menu `0`, pastikan program berhenti.

> Satu pengujian yang terdokumentasi lebih berguna daripada menjalankan program berkali-kali tanpa mencatat hasilnya.

# 8. Kesalahan yang Sering Terjadi

1. Menyimpan semua logika di dalam `main()`, sehingga program sulit dibaca.
2. Lupa bahwa indeks list dimulai dari 0.
3. Membandingkan string tanpa menangani perbedaan huruf besar dan kecil.
4. Tidak memeriksa input kosong atau nomor yang bukan angka.
5. Fungsi pencarian langsung memakai `print()`, sehingga sulit diuji.
6. Tidak mencoba kasus "data kosong".
7. Dokumentasi tidak sesuai dengan menu yang sebenarnya.

# 9. Kuis Singkat

1. Mengapa data tugas lebih nyaman disimpan sebagai dictionary daripada hanya disimpan sebagai string?
2. Apa perbedaan antara fungsi yang mengembalikan nilai dan fungsi yang hanya menampilkan output?
3. Mengapa program perlu diuji dengan data kosong?
4. Apa akibatnya jika pengguna memasukkan nomor `1`, tetapi program langsung memakai indeks `1` pada list?

# 10. Latihan

Buat pengembangan kecil dari program di atas.

Tambahkan satu fitur saja:

**Menu 6: Hapus tugas**

Ketentuan:

1. Program menampilkan daftar tugas.
2. Pengguna memasukkan nomor tugas.
3. Program menolak input yang bukan angka.
4. Program menolak nomor yang tidak ada.
5. Jika nomor valid, tugas dihapus dari list.
6. Tambahkan minimal dua kasus uji:
   - menghapus tugas yang ada,
   - mencoba menghapus saat daftar masih kosong.
7. Perbarui dokumentasi menu agar sesuai dengan fitur baru.

> Jangan menambah banyak fitur sekaligus. Satu fitur yang benar, tervalidasi, dan teruji sudah menunjukkan integrasi konsep dengan baik.
