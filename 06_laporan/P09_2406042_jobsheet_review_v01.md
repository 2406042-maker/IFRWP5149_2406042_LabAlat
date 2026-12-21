# LAPORAN REVIEW PRAKTIKUM PERTEMUAN 9
**Component Diagram: Dari Class dan Package ke Komponen Perangkat Lunak**

## 1. Identitas & Informasi Praktikum
* **Nama Mahasiswa:** Chipta Dhera Aditya
* **NIM:** 2406042
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Institusi:** Institut Teknologi Garut – S1 Teknik Informatika
* **Pertemuan:** 9 (Component Diagram)
* **Repositori GitHub:** `IFRWP5149_2406042_LabAlat`
* **Lokasi Penyimpanan File:** `06_Laporan/P09_2406042_jobsheet_review_v01.md`

---

## 2. Capaian Pembelajaran
Setelah mengikuti praktikum pertemuan ke-9 ini, mahasiswa diharapkan mampu:
1. Mengelompokkan class dan *package* Pertemuan 8 ke dalam komponen perangkat lunak yang memiliki tanggung jawab jelas (**Indikator 9.1**).
2. Menentukan *provided interface* dan *required interface* beserta operasinya yang sama dengan *method* class Pertemuan 8 (**Indikator 9.1**).
3. Menggambar *assembly connector*, *dependency*, dan *port* dengan arah yang benar (**Indikator 9.2**).
4. Membedakan artefak perangkat lunak dari dokumen keluaran yang tidak boleh dijadikan komponen (**Indikator 9.1**).
5. Memverifikasi kelengkapan berkas `.drawio` dan ekspor `.png` dengan *checklist* penilaian Bagian C.4.

---

## 3. Landasan Teori & Aturan Praktikum

### A. Unsur Utama Component Diagram (OMG UML 2.5.1)
1. **Component:** Kotak dengan stereotype `<<component>>`, nama komponen, dan ikon komponen.
2. **Provided Interface:** Bola (*lollipop*) yang menunjukkan layanan yang disediakan komponen.
3. **Required Interface:** Soket (*half-circle*) yang menunjukkan layanan yang dibutuhkan komponen.
4. **Assembly Connector:** Garis yang menghubungkan soket *required* ke bola *provided* pasangannya.
5. **Dependency:** Garis putus-putus berlabel `<<dependency>>` dari pemakai ke penyedia.
6. **Port:** Kotak kecil pada batas komponen tempat garis *interface* keluar atau masuk.
7. **Artifact/Manifestation/Delegation:** Hanya dipakai bila perlu; tidak wajib pada diagram analisis.

### B. Pemetaan Dokumen Sumber ke Component Diagram (P09)

| Unsur Sumber (P07–P08) | Representasi pada Component Diagram (P09) |
| :--- | :--- |
| *Package* dan class domain Pertemuan 8 | Isi komponen perangkat lunak. |
| Objek antarmuka `:Sistem Peminjaman` / `:Sistem Hasil Studi` | Komponen antarmuka pemakai. |
| *Method* class Pertemuan 8 | Operasi pada *provided*/*required interface*. |
| Asosiasi antarkomponen | *Dependency* dan *assembly connector*. |
| Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS) | Tidak digambar sebagai komponen. |

---

## 4. Hasil Pelaksanaan Praktikum

### A. Component Diagram Studi Kasus Laboratorium (`LAB`)
* **File:** `04_model_analisis/P09/LAB/P08_2406042_LAB_component_v01.drawio` (berkas sumber) dan `P08_2406042_LAB_component_v0.png` (ekspor).
* **Komponen:**
  * **Antarmuka Peminjaman:** Titik masuk pemakai, bersumber dari objek antarmuka `:Sistem Peminjaman` pada *sequence* Pertemuan 7. Komponen ini tidak memuat class domain dan membutuhkan `Layanan Peminjaman`.
  * **Pengelola Peminjaman:** Memuat class `Peminjaman` dan `Pengembalian` dari *package* `LabAlat`. Menyediakan `Layanan Peminjaman` dengan operasi `ajukan()`, `prosesKeputusan()`, `catatPengembalian()` dan membutuhkan `Layanan Peralatan`.
  * **Pengelola Peralatan:** Memuat class `Peralatan` dari *package* `LabAlat`. Menyediakan `Layanan Peralatan` dengan operasi `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`.
* **Interface dan Dependency:** *Provided interface* digambar sebagai bola, *required interface* sebagai soket, dan keduanya dihubungkan *assembly connector*. *Dependency* `<<dependency>>` mengarah dari Antarmuka Peminjaman ke Pengelola Peminjaman, lalu dari Pengelola Peminjaman ke Pengelola Peralatan (pemakai ke penyedia).
* **Port:** *Port* digambar sebagai kotak kecil pada batas komponen penyedia utama, yaitu Pengelola Peminjaman, dan dilalui garis `Layanan Peminjaman`.

### B. Component Diagram Tugas Sistem Informasi Akademik (`SIA`)
* **File:** `04_model_analisis/P09/SIA/P09_2406042_SIA_component_v01.drawio` dan `.png`.
* **Komponen:**
  * **Antarmuka Hasil Studi:** Bersumber dari objek antarmuka `:Sistem Hasil Studi`; membutuhkan `Layanan Nilai`.
  * **Pengelola Nilai:** Memuat class `Nilai Mata Kuliah` dari *package* `Akademik`; menyediakan `Layanan Nilai` (`inputNilai(nilai: int)`, `publikasikan()`) dan membutuhkan `Layanan Mahasiswa`. Enumeration `StatusPublikasi` tetap menjadi tipe atribut di dalam komponen ini.
  * **Pengelola Mahasiswa:** Memuat class `Mahasiswa` dari *package* `Akademik`; menyediakan `Layanan Mahasiswa` (`tambah()`, `ubah()`, `hapus()`).
* **Dependency:** `<<dependency>>` Antarmuka Hasil Studi $\rightarrow$ Pengelola Nilai $\rightarrow$ Pengelola Mahasiswa. *Assembly connector* menghubungkan setiap soket ke bola pasangannya tanpa soket menggantung. *Port* berada pada batas kiri Pengelola Nilai.

### C. Keputusan Desain
* `KHS`, `Bukti Pengajuan`, dan `Laporan Peminjaman` tidak digambar sebagai komponen karena merupakan dokumen keluaran, bukan perangkat lunak penyedia *interface*.
* `Kalender Akademik` tetap menjadi pertanyaan terbuka dan tidak digambar sebagai komponen pada tugas SIA.
* Atribut class tidak ditambahkan pada diagram agar tidak mengarang data yang tidak disebut jobsheet.
* Nama komponen dan nama *interface* adalah keputusan desain; operasi *interface* sama persis dengan *method* class Pertemuan 8.

### D. Pemetaan Susunan Direktori Repositori (`IFRWP5149_2406042_LabAlat`)
```text
IFRWP5149_2406042_LabAlat/
├── 01_skenario/                                  (Tetap, tidak diubah)
├── 03_Latihan_Tools/                             (Tetap)
├── 04_Model_Analisis/
│   ├── P03/ s.d. P08/                            (Tetap, tidak diubah)
│   └── P09/
│       ├── LAB/
│       │   ├── P08_2406042_LAB_component_v01.drawio
│       │   └── P08_2406042_LAB_component_v0.png
│       └── SIA/
│           ├── P09_2406042_SIA_component_v01.drawio
│           └── P09_2406042_SIA_component_v01.png
├── 05_Model_Desain/
└── 06_Laporan/
    └── P09_2406042_jobsheet_review_v01.md        <-- (File ini)
```

---

## 5. Pembahasan & Verifikasi Checklist Penilaian

1. **Keterlacakan Komponen:**
   * Setiap komponen tertelusur ke class/*package* Pertemuan 8 (`Peralatan`, `Peminjaman`, `Pengembalian`, `Mahasiswa`, `Nilai Mata Kuliah`) atau objek antarmuka *sequence* Pertemuan 7 (`:Sistem Peminjaman`, `:Sistem Hasil Studi`), tanpa fungsi baru yang dikarang.
2. **Kesesuaian Operasi Interface:**
   * Operasi *interface* sama persis dengan *method* class Pertemuan 8, termasuk `inputNilai(nilai: int)`, `publikasikan()`, `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, dan `periksaKondisi()`.
3. **Connector dan Arah Dependency:**
   * Setiap soket *required* terhubung ke bola *provided* pasangannya, dan *dependency* mengarah dari komponen pemakai ke penyedia disertai alasan tertulis.
4. **Catatan Penamaan Berkas:**
   * Berkas LAB pada folder `P09/LAB/` masih memakai awalan `P08_` (`P08_2406042_LAB_component_v01.drawio` dan `P08_2406042_LAB_component_v0.png`), berbeda dari pola `P09_2406042_LAB_component_v01`. Berkas SIA sudah sesuai pola P09. Berkas P07 dan P08 tidak diubah.
5. **Berkas Sumber:**
   * Seluruh berkas `.drawio` dapat dibuka kembali dan diekspor ke PNG.

---

## 6. Kesimpulan
*Component diagram* Pertemuan 9 mengubah class dan *package* hasil Pertemuan 8 menjadi komponen perangkat lunak yang memiliki tanggung jawab jelas. *Provided interface*, *required interface*, *assembly connector*, *port*, dan *dependency* memisahkan tanggung jawab antarmuka, pengelolaan data, dan layanan pendukung. Keputusan desain dicatat tertulis, termasuk pengecualian dokumen keluaran dari diagram komponen.
