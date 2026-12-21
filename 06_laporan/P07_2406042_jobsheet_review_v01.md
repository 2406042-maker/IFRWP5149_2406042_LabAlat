# LAPORAN REVIEW PRAKTIKUM PERTEMUAN 7
**Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class**

## 1. Identitas & Informasi Praktikum
* **Nama Mahasiswa:** Chipta Dhera Aditya
* **NIM:** 2406042
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Institusi:** Institut Teknologi Garut – S1 Teknik Informatika
* **Pertemuan:** 7 (Sequence Diagram)
* **Repositori GitHub:** `IFRWP5149_2406042_LabAlat`
* **Lokasi Penyimpanan File:** `06_Laporan/P07_2406042_jobsheet_review_v01.md`

---

## 2. Capaian Pembelajaran
Setelah mengikuti praktikum pertemuan ke-7 ini, mahasiswa diharapkan mampu:
1. Menurunkan *sequence diagram* dari tabel skenario Pertemuan 5 dan *activity diagram* Pertemuan 6 dengan nama aktor dan *use case* yang sama (**Indikator 7.1**).
2. Menentukan objek dan *lifeline* dari kandidat class yang bertanggung jawab pada setiap langkah skenario (**Indikator 7.1**).
3. Menyusun pesan berurutan lengkap dengan nomor, arah panah, *activation bar*, serta fragment *alt*, *opt*, dan *ref* yang *guard*-nya sesuai skenario (**Indikator 7.2**).
4. Menurunkan nama operasi kandidat class dari label pesan pada *sequence diagram* sebagai bekal *class diagram* Pertemuan 8 (**Indikator 7.3**).
5. Memverifikasi kelengkapan berkas `.drawio` dan ekspor `.png` dengan *checklist* penilaian resmi.

---

## 3. Landasan Teori & Aturan Praktikum

### A. Unsur Utama Sequence Diagram (OMG UML 2.5.1)
1. **Lifeline:** Garis vertikal putus-putus yang mewakili objek atau aktor selama interaksi berlangsung.
2. **Activation Bar:** Kotak kecil pada *lifeline* yang menunjukkan objek sedang memproses pesan.
3. **Pesan:** Panah dari pengirim ke penerima; pesan balasan memakai garis putus-putus.
4. **Fragment alt:** Percabangan bersyarat dengan *guard* `[...]` yang saling lepas.
5. **Fragment opt:** Perilaku tambahan bersyarat (*extend*) dengan satu *condition*.
6. **Fragment ref:** Rujukan ke *use case* atau interaksi lain (*include*).
7. **Boundary, Control, Entity:** Stereotype objek antarmuka (`<<boundary>>`), pengendali (`<<control>>`), dan data (`<<entity>>`).

### B. Pemetaan Skenario (P05) dan Activity (P06) ke Sequence Diagram (P07)

| Unsur Sumber | Representasi pada Sequence Diagram (P07) |
| :--- | :--- |
| Aktor pada skenario | *Lifeline* aktor (misal `Peminjam`, `Petugas Laboratorium`, `Dosen`). |
| Kolom Respon Sistem | Objek *boundary*, *control*, dan *entity* pengolah data. |
| Langkah `<<include>>` | Fragment `ref` menuju *use case* yang disertakan. |
| Langkah `<<extend>>` | Fragment `opt` dengan *condition* dan *extension point*. |
| Skenario Alternative | Fragment `alt` dengan *guard* yang saling lepas. |
| Nama aksi pada pesan | Operasi kandidat class (`ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `periksaKetersediaan()`, `periksaKondisi()`, `inputNilai()`, `publikasikan()`). |

---

## 4. Hasil Pelaksanaan Praktikum

### A. Pemodelan Sequence Diagram Studi Kasus Laboratorium (`LAB`)
Ketiga *use case* utama pada sistem `LabAlat` telah dimodelkan ke dalam format `.drawio` dan `.png` di dalam direktori `04_model_analisis/P07/LAB/`:

1. **`LAB-UC03` Ajukan Peminjaman (`P07_2406042_LAB_sequence_peminjaman_v01`)**
   * **Lifeline:** Peminjam, `:Sistem Peminjaman`, `:Peralatan`, `:Peminjaman`.
   * **Alur & Logika:** Peminjam memilih peralatan, mengisi tanggal pinjam, dan melengkapi data pengajuan; Sistem memeriksa kelengkapan isian (`[isian lengkap]` / `[isian tidak lengkap]`) lalu menampilkan ringkasan pengajuan.
   * **Relasi:** Fragment `ref` **Periksa Ketersediaan (LAB-UC04)** memanggil `periksaKetersediaan()` dengan cabang `[peralatan tersedia]` dan `[peralatan tidak tersedia]`. Pengajuan dikirim melalui `ajukan()` yang menyimpan status **Menunggu Keputusan**. Fragment `opt` dengan *condition* `[mahasiswa memilih cetak]` dan *extension point* **Bukti pengajuan tersedia** menampilkan bukti pengajuan (LAB-UC05).

2. **`LAB-UC06` Proses Keputusan Peminjaman (`P07_2406042_LAB_sequence_keputusan_v01`)**
   * **Lifeline:** Petugas Laboratorium, `:View Keputusan Peminjaman`, `:Controller Keputusan`, `:Data Pengajuan Peminjaman`.
   * **Alur & Logika:** Petugas membuka daftar pengajuan berstatus Menunggu Keputusan. Fragment `alt` memisahkan `[Pengajuan ditemukan & status == Menunggu Keputusan]` dari cabang `[Pengajuan tidak ditemukan atau statusnya sudah berubah]`.
   * **Keputusan:** `[Petugas menetapkan persetujuan]` mengubah status menjadi **Disetujui**; `[Petugas menetapkan penolakan]` mengubah status menjadi **Ditolak**; cabang gagal menampilkan pesan bahwa pengajuan tidak dapat diproses.

3. **`LAB-UC11` Catat Pengembalian Peralatan (`P07_2406042_LAB_sequence_pengembalian_v01`)**
   * **Lifeline:** Petugas Laboratorium, `:View Pengembalian`, `:Controller Pengembalian`, `:Data Peminjaman`, `:Data Peralatan`.
   * **Alur & Logika:** Petugas memilih peminjaman dan mengonfirmasi alat yang kembali. Fragment `ref` memanggil **LAB-UC12 Periksa Kondisi Peralatan** (Baik / Rusak Ringan / Rusak Berat).
   * **Alternative:** *Guard* `[Status == Dipinjam]` / `[Status bukan Dipinjam]`, `[Jumlah alat sesuai]` / `[Jumlah alat tidak sesuai]`, dan `[Kondisi == Baik]` / `[Kondisi == Rusak Ringan / Rusak Berat]`. Pencatatan berhasil menyimpan tanggal kembali, kondisi, dan status **Selesai**.

### B. Pemodelan Tugas Sistem Informasi Akademik (`SIA`)
* **File:** `04_model_analisis/P07/SIA/P07_2406042_SIA_sequence_v01.drawio` dan `.png`.
* **Use Case:** `SIA-UC08` Input Nilai Mata Kuliah.
* **Lifeline:** Dosen, `<<boundary>> :FormInputNilai`, `<<control>> :NilaiController`, `<<entity>> :MataKuliah`, `<<entity>> :Nilai`.
* **Alur:** Dosen memilih mata kuliah (`pilihMataKuliah(kodeMK)`), Sistem menampilkan daftar mahasiswa peserta, lalu Dosen mengisi nilai (`inputNilaiMahasiswa(nim, nilai)`). Controller menjalankan `validasiRentangNilai(nilai)`.
* **Alternative:** `[nilai dalam rentang yang sah]` menyimpan nilai (`simpanDataNilai()`, `simpanNilai(...)`, `save(...)`) dan menampilkan konfirmasi; `[nilai di luar rentang yang sah]` menolak penyimpanan (`tolakPenyimpanan()`) dan menampilkan pesan kesalahan nilai.

### C. Kandidat Class SIA
* **File:** `04_model_analisis/P07/SIA/P07__2406042__SIA_class_v01.drawio` dan `.png`.
* **Isi:** Kandidat class `Mahasiswa` (`- nim`, `- nama`, `+ lihatKHS()`), `Dosen` (`- nidn`, `- nama`), `Admin Akademik` (`- idAdmin`, `+ sahkanNilai()`), `Sistem Hasil Studi` (`- statusSistem`, `+ tampilkanFormInput()`, `+ tampilkanDaftarSemester()`, `+ tampilkanKHS()`), dan `Nilai Mata Kuliah` (`- nilai`, `- status`, `- semester`, `- sks`, `+ inputNilai()`, `+ memeriksaRentangNilai()`, `+ publikasikan()`, `+ mengambilNilaiSemester()`). Kandidat ini menjadi bahan penyempurnaan *class diagram* Pertemuan 8.

### D. Pemetaan Susunan Direktori Repositori (`IFRWP5149_2406042_LabAlat`)
```text
IFRWP5149_2406042_LabAlat/
├── 01_skenario/                                  (Tetap, tidak diubah)
├── 03_Latihan_Tools/                             (Tetap)
├── 04_Model_Analisis/
│   ├── P03/, P04/, P05/, P06/                    (Tetap, tidak diubah)
│   └── P07/
│       ├── LAB/
│       │   ├── P07_2406042_LAB_sequence_peminjaman_v01.drawio & .png
│       │   ├── P07_2406042_LAB_sequence_keputusan_v01.drawio & .png
│       │   └── P07_2406042_LAB_sequence_pengembalian_v01.drawio & .png
│       └── SIA/
│           ├── P07_2406042_SIA_sequence_v01.drawio & .png
│           └── P07__2406042__SIA_class_v01.drawio & .png
├── 05_Model_Desain/
└── 06_Laporan/
    └── P07_2406042_jobsheet_review_v01.md        <-- (File ini)
```

---

## 5. Pembahasan & Verifikasi Checklist Penilaian

1. **Keterlacakan (*Traceability*) ke Dokumen Sumber:**
   * Seluruh *lifeline*, pesan, dan *guard* diturunkan dari tabel skenario Pertemuan 5 dan *activity diagram* Pertemuan 6.
   * Nama aksi seperti `Periksa Ketersediaan (LAB-UC04)`, `Periksa Kondisi Peralatan`, dan *extension point* `Bukti pengajuan tersedia` ditulis sama persis dengan dokumen sebelumnya supaya jalur penelusurannya tetap utuh.
2. **Konsistensi Kandidat Class:**
   * Nama operasi pada pesan (`ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `periksaKetersediaan()`, `periksaKondisi()`, `inputNilai()`, `publikasikan()`) dipakai ulang sebagai nama *method* kandidat class dan *method* class diagram Pertemuan 8.
3. **Kelengkapan Fragment dan Notasi:**
   * Kasus utama, kegagalan validasi, `include` (`ref`), dan `extend` (`opt`) sudah dimodelkan dengan *guard* yang saling lepas; setiap pesan balasan memakai garis putus-putus dan *activation bar*.
4. **Catatan Berkas:**
   * Nama berkas kandidat class SIA memakai garis bawah ganda (`P07__2406042__SIA_class_v01`) sesuai berkas yang tersimpan. Seluruh berkas `.drawio` dapat dibuka ulang dan memiliki ekspor `.png` dengan nomor versi yang sama.

---

## 6. Kesimpulan
*Sequence diagram* Pertemuan 7 memetakan langkah skenario menjadi interaksi antarobjek secara berurutan. Fragment `alt`, `opt`, dan `ref` menjaga alur normal, alur alternatif, `include`, dan `extend` tetap konsisten dengan Pertemuan 5 dan 6. Label pesan pada diagram sekaligus menjadi dasar penamaan operasi kandidat class untuk penyusunan *class diagram* Pertemuan 8. Seluruh berkas `.drawio` dan `.png` versi `v01` telah tersimpan pada folder `04_model_analisis/P07/`.
