# LAPORAN REVIEW PRAKTIKUM PERTEMUAN 8
**Class Diagram: Dari Kandidat Class ke Model Statis**

## 1. Identitas & Informasi Praktikum
* **Nama Mahasiswa:** Chipta Dhera Aditya
* **NIM:** 2406042
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Institusi:** Institut Teknologi Garut – S1 Teknik Informatika
* **Pertemuan:** 8 (Class Diagram)
* **Repositori GitHub:** `IFRWP5149_2406042_LabAlat`
* **Lokasi Penyimpanan File:** `06_Laporan/P08_2406042_jobsheet_review_v01.md`

---

## 2. Capaian Pembelajaran
Setelah mengikuti praktikum pertemuan ke-8 ini, mahasiswa diharapkan mampu:
1. Menyusun *class diagram* dari kandidat class hasil *sequence diagram* Pertemuan 7 dengan nama class, atribut, dan *method* yang tertelusur ke dokumen sumber (**Indikator 8.1**).
2. Menentukan visibilitas atribut (`-`) dan *method* (`+`) serta menempatkan class pada *package* yang benar (**Indikator 8.1**).
3. Menentukan jenis relasi *association* dan *composition* beserta arah, multiplisitas, dan alasannya (**Indikator 8.2**).
4. Menghindari *generalization* class yang berasal dari *generalization* aktor atau *use case* Pertemuan 4 (**Indikator 8.2**).
5. Memverifikasi kelengkapan berkas `.drawio` dan ekspor `.png` dengan *checklist* penilaian resmi.

---

## 3. Landasan Teori & Aturan Praktikum

### A. Unsur Utama Class Diagram (OMG UML 2.5.1)
1. **Class:** Kotak tiga kompartemen berisi nama class, atribut, dan *method*.
2. **Visibility:** `-` untuk *private* atribut dan `+` untuk *public* *method*.
3. **Enumeration:** Class khusus berisi daftar nilai tetap dengan stereotype `«enumeration»`.
4. **Association:** Garis yang menghubungkan dua class dengan nama relasi dan multiplisitas.
5. **Composition:** Belah ketupat terisi yang menunjukkan class bagian hanya bermakna bersama class pemiliknya.
6. **Package:** Bingkai yang mengelompokkan class dalam satu *namespace* (misal `LabAlat` dan `Akademik`).
7. **Multiplisitas:** Jumlah instans yang terlibat pada ujung relasi (`1`, `0..1`, `0..*`).

### B. Pemetaan Dokumen Sumber ke Class Diagram (P08)

| Unsur Sumber (P05–P07) | Representasi pada Class Diagram (P08) |
| :--- | :--- |
| Aktor pada skenario dan *sequence* | Class aktor (Peminjam, Mahasiswa, Dosen, Petugas Lab, Kepala Lab). |
| Objek *entity*/*control* pada *sequence* | Class domain (Peralatan, Peminjaman, Pengembalian, Nilai Mata Kuliah). |
| Label pesan pada *sequence* | Nama *method* *public* (`+`) pada class penerima. |
| Data yang disebut skenario | Atribut *private* (`-`) class. |
| Nilai status/kondisi | Enumeration (`Status Peminjaman`, `Kondisi Peralatan`, `StatusPublikasi`). |
| Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS) | Tidak digambar sebagai class. |

---

## 4. Hasil Pelaksanaan Praktikum

### A. Class Diagram Studi Kasus Laboratorium (`LAB`)
* **File:** `04_model_analisis/P08/LAB/P08_2406042_LAB_class_v01.drawio` dan `.png`.
* **Package:** `LabAlat`.
* **Class domain:**
  * **Peralatan:** `- id: int`, `- nama: string`, `- Ketersediaan: boolean`, `- kondisi: kondisiperalatan`, `- keadaan: boolean`; *method* `+ tambah()`, `+ ubah()`, `+ hapus()`, `+ periksaKetersediaan(): boolean`, `+ periksaKondisi(): KondisiPeralatan`.
  * **Peminjaman:** `- id: int`, `- nomorPengajuan: string`, `- status: statusPeminjaman`; *method* `+ ajukan(): void`, `+ prosesKeputusan(): void`.
  * **Pengembalian:** `- id: int`, `- tanggalKembali: date`, `- kondisiSaatKembali: KondisiPeralatan`; *method* `+ catatPengembalian(): void`; *constraint* `{aturan pengembalian hanya bila status Dipinjam, berakhir, selesai}`.
* **Class aktor:** Peminjam (`+ ajukanPeminjaman()`, `+ lihatRiwayatPeminjaman()`), Mahasiswa, Dosen, Petugas Lab (`+ kelolaDataPeralatan()`, `+ prosesKeputusanPeminjaman()`, `+ catatPengembalian()`, `+ lihatRiwayatPeminjaman()`), dan Kepala Lab (`+ prosesKeputusanPeminjaman()`, `+ lihatRiwayatPeminjaman()`, `+ lihatLaporanPeminjamanDanKondisi()`).
* **Enumeration:** `«enumeration» Status Peminjaman` (Menunggu Keputusan, Ditolak, Dipinjam, Selesai) dan `«enumeration» Kondisi Peralatan` (Rusak Ringan, Rusak Berat, Baik).
* **Relasi:** *Composition* `Peminjaman` ke `Pengembalian` (1 ke 0..1) dengan nama relasi mencatat pengembalian Peralatan; *association* `Peminjaman` ke `Peralatan` (0..* ke 1) dengan nama relasi merujuk peralatan yang dipinjam; *association* aktor ke class domain dengan nama relasi mengajukan peminjaman peralatan, mengelola data peralatan, konfirmasi pengembalian, dan melihat laporan.

### B. Class Diagram Tugas Sistem Informasi Akademik (`SIA`)
* **File:** `04_model_analisis/P08/SIA/P08_2406042_SIA_class_v01.drawio` dan `.png`.
* **Package:** Frame berlabel `Sistem Akademik` (merujuk *package* Akademik pada jobsheet SIA).
* **Class:**
  * **Mahasiswa:** `- nim: String`, `- nama: String`; *method* `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void`.
  * **Nilai Mata Kuliah:** `- nilai: int`, `- statusPublikasi: StatusPublikasi`; *method* `+ inputNilai(nilai: int): void`, `+ publikasikan(): void`.
* **Enumeration:** `<<enumeration>> StatusPublikasi` dengan nilai Belum Terpublikasi dan Terpublikasi.
* **Relasi:** *Association* `nilai milik mahasiswa` dengan multiplisitas `0..*` pada `Nilai Mata Kuliah` dan `1` pada `Mahasiswa`; setiap nilai dimiliki tepat satu mahasiswa dan satu mahasiswa dapat memiliki banyak nilai.

### C. Dokumen yang Tidak Digambar sebagai Class
Dokumen `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai kotak class karena merupakan keluaran dokumen, bukan entitas data yang disimpan. Tidak ada *generalization* class yang diturunkan dari *generalization* aktor atau *use case* Pertemuan 4.

### D. Pemetaan Susunan Direktori Repositori (`IFRWP5149_2406042_LabAlat`)
```text
IFRWP5149_2406042_LabAlat/
├── 01_skenario/                                  (Tetap, tidak diubah)
├── 03_Latihan_Tools/                             (Tetap)
├── 04_Model_Analisis/
│   ├── P03/ s.d. P06/                            (Tetap, tidak diubah)
│   ├── P07/                                      (Tetap, tidak diubah)
│   └── P08/
│       ├── LAB/
│       │   └── P08_2406042_LAB_class_v01.drawio & .png
│       └── SIA/
│           ├── P08_2406042_SIA_class_v01.drawio & .png
│           └── P08_2406042_SIA_ceklish_v01.md
├── 05_Model_Desain/
└── 06_Laporan/
    └── P08_2406042_jobsheet_review_v01.md        <-- (File ini)
```

---

## 5. Pembahasan & Verifikasi Checklist Penilaian

1. **Keterlacakan Nama dan Operasi:**
   * Seluruh class dan *method* tertelusur ke skenario Pertemuan 5 dan *sequence diagram* Pertemuan 7, antara lain `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `periksaKetersediaan()`, `periksaKondisi()`, `inputNilai(nilai: int)`, dan `publikasikan()`.
2. **Atribut dan Enumeration:**
   * Atribut hanya berasal dari data yang disebut dokumen. Nilai enumerasi sesuai dokumen: status Peminjaman empat nilai, kondisi Peralatan tiga nilai, StatusPublikasi dua nilai.
3. **Relasi dan Multiplisitas:**
   * *Composition* `Peminjaman`–`Pengembalian` dipilih karena data pengembalian bergantung pada peminjaman; *association* ke `Peralatan` dipilih karena peralatan berdiri sendiri sebagai inventaris. Setiap ujung relasi diberi multiplisitas.
4. **Catatan Berkas:**
   * Berkas `.drawio` dapat dibuka ulang dan memiliki ekspor `.png` dengan nomor versi sama. Folder `04_model_analisis/P08/SIA/` juga memuat *checklist* `P08_2406042_SIA_ceklish_v01.md` dan satu berkas ekspor bernama `P08_2406042_LAB_class_v01.png`.

---

## 6. Kesimpulan
*Class diagram* Pertemuan 8 mengubah kandidat class dan label pesan *sequence* Pertemuan 7 menjadi model statis yang lengkap dengan atribut, *method*, *package*, enumerasi, relasi, dan multiplisitas. Pemisahan class domain pada *package* `LabAlat` serta `Mahasiswa` dan `Nilai Mata Kuliah` pada *package* `Sistem Akademik` menjaga tanggung jawab setiap class tetap jelas. Seluruh berkas `.drawio` dan `.png` versi `v01` telah diverifikasi dengan *checklist* dan tersimpan pada folder `04_model_analisis/P08/`.
