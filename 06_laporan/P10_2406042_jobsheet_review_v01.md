# LAPORAN REVIEW PRAKTIKUM PERTEMUAN 10
**Deployment Diagram: Dari Komponen ke Lingkungan Implementasi**

## 1. Identitas & Informasi Praktikum
* **Nama Mahasiswa:** Chipta Dhera Aditya
* **NIM:** 2406042
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Institusi:** Institut Teknologi Garut – S1 Teknik Informatika
* **Pertemuan:** 10 (Deployment Diagram)
* **Repositori GitHub:** `IFRWP5149_2406042_LabAlat`
* **Lokasi Penyimpanan File:** `06_Laporan/P10_2406042_jobsheet_review_v01.md`

---

## 2. Capaian Pembelajaran
Setelah mengikuti praktikum pertemuan ke-10 ini, mahasiswa diharapkan mampu:
1. Menentukan *node* dan *execution environment* studi kasus `LAB` dari peran pemakai dan penyedia *interface* pada *component diagram* Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen (**Indikator 10.1**).
2. Menentukan *artifact* yang memanifestasikan setiap komponen Pertemuan 9, dengan *manifestation* satu berbanding satu dan nama *artifact* tanpa ekstensi berkas karangan (**Indikator 10.1**).
3. Menempatkan setiap *artifact* pada *node* dengan *deployment relation* beralasan tertulis, serta membedakan penempatan yang tertelusur ke dokumen dari contoh keputusan desain (**Indikator 10.1**).
4. Menggambar *communication path* antar-*node* mengikuti arah dependensi komponen Pertemuan 9, dengan label generik tanpa nama protokol karangan (**Indikator 10.2**).
5. Menjelaskan mengapa *node* dan *artifact* basis data adalah contoh keputusan desain yang tidak wajib digambar, karena dokumen tidak menetapkan penyimpanan persisten (**Indikator 10.2**).
6. Menggambar *deployment diagram* `SIA` dari komponen Pertemuan 9 tugas sendiri, merevisi diagram berdasarkan *checklist* Bagian C.4, dan mencatat perubahan serta alasan keputusan desain pada *logbook* (**Indikator 10.1 dan 10.2**).

---

## 3. Landasan Teori & Aturan Praktikum

### A. Unsur Utama Deployment Diagram (OMG UML 2.5.1)
1. **Node:** Kubus tiga dimensi yang merepresentasikan sumber daya komputasi tempat *artifact* ditempatkan dan dijalankan. Nama *node* merupakan keputusan desain.
2. **Device:** *Node* perangkat keras berstereotype `<<device>>`, misalnya perangkat yang dipakai pemakai (`Perangkat Pengguna`).
3. **Execution Environment:** Kotak berstereotype `<<executionEnvironment>>` di dalam *node* yang menunjukkan lingkungan perangkat lunak penjalan *artifact*, tanpa nama produk karangan.
4. **Artifact:** Kotak berlipat berstereotype `<<artifact>>` yang merepresentasikan berkas hasil implementasi yang ditempatkan pada *node*, ditulis tanpa ekstensi berkas karangan.
5. **Manifestation:** Panah putus-putus berlabel `<<manifest>>` dari *artifact* ke komponen Pertemuan 9 yang diwujudkannya (pola 1:1).
6. **Deployment Relation:** Panah putus-putus berlabel `<<deploy>>` dari *artifact* ke batas *node* penampungnya untuk menyatakan penempatan secara eksplisit.
7. **Communication Path:** Garis penghubung solid antar-*node* sebagai jalur pertukaran pesan dengan label generik (`jalur komunikasi`) tanpa nama protokol karangan.
8. **Component (Rujukan Pertemuan 9):** Kotak berstereotype `<<component>>` dari *component diagram* Pertemuan 9 yang digambar di bawah *artifact* agar relasi `<<manifest>>` terbaca tanpa mendefinisikan ulang komponen.

### B. Pemetaan Dokumen Sumber ke Deployment Diagram (P10)

| Unsur Sumber (P09) | Representasi pada Deployment Diagram (P10) |
| :--- | :--- |
| Peran pemakai & penyedia *interface* komponen | *Node* perangkat pemakai (`<<device>>`) dan *node* penyedia layanan (`Server Aplikasi`). |
| Setiap komponen perangkat lunak (`<<component>>`) | Satu *artifact* (`<<artifact>>`) yang dihubungkan dengan panah `<<manifest>>` (1:1). |
| Arah *dependency* antar komponen | Urutan *node* kiri ke kanan dan *communication path* berlabel generik (`jalur komunikasi`). |
| Penempatan *artifact* pada *node* | *Containment* di dalam *node*/*execution environment* diperjelas dengan panah `<<deploy>>`. |
| Dokumen keluaran (`Bukti Pengajuan`, `Laporan Peminjaman`, `KHS`) & `Kalender Akademik` | Tidak digambar sebagai *artifact* maupun *node*. |

---

## 4. Hasil Pelaksanaan Praktikum

### A. Deployment Diagram Studi Kasus Laboratorium (`LAB`)
* **File:** `04_model_analisis/P10/LAB/P10_2406042_LAB_deployment_v01.drawio` dan `P10_2406042_LAB_deployment_v01.png`.
* **Node & Execution Environment:**
  * **`<<device>> Perangkat Pengguna`:** *Node* pemakai di sisi kiri untuk menampung *artifact* antarmuka.
  * **`Server Aplikasi`:** *Node* penyedia layanan di bagian tengah yang memuat `<<executionEnvironment>> Lingkungan Eksekusi Aplikasi`.
  * **`Server Basis Data` *(contoh keputusan desain)*:** *Node* di sisi kanan sebagai contoh penyimpanan persisten yang bersifat opsional (tidak wajib).
* **Artifact & Manifestation (`<<manifest>>`):**
  * `Antarmuka Peminjaman` $\rightarrow$ memanifestasikan `<<component>> Antarmuka Peminjaman` (di dalam `Perangkat Pengguna`).
  * `Layanan Peminjaman` $\rightarrow$ memanifestasikan `<<component>> Pengelola Peminjaman` (di dalam `Lingkungan Eksekusi Aplikasi`).
  * `Layanan Peralatan` $\rightarrow$ memanifestasikan `<<component>> Pengelola Peralatan` (di dalam `Lingkungan Eksekusi Aplikasi`).
  * `Basis Data LabAlat (contoh keputusan desain)` $\rightarrow$ ditempatkan pada `Server Basis Data`, tidak memanifestasikan komponen Pertemuan 9.
* **Deployment Relation & Communication Path:** Setiap *artifact* dihubungkan dengan panah `<<deploy>>` ke batas *node* penampungnya. Garis `jalur komunikasi` menghubungkan `Perangkat Pengguna` ke `Server Aplikasi`, serta `Server Aplikasi` ke `Server Basis Data`.

### B. Deployment Diagram Tugas Sistem Informasi Akademik (`SIA`)
* **File:** `04_model_analisis/P10/SIA/P10_2406042_SIA_deployment_v01.drawio` dan `P10_2406042_SIA_deployment_v01.png`.
* **Node & Execution Environment:**
  * **`<<device>> Perangkat Pengguna` *(keputusan desain)*:** *Node* pemakai di sisi kiri yang diturunkan dari peran pemakai *interface* pada komponen antarmuka `:Sistem Hasil Studi`.
  * **`Server Aplikasi SIA` *(keputusan desain)*:** *Node* penyedia layanan di sisi kanan yang memuat `<<executionEnvironment>> Lingkungan Eksekusi Aplikasi` *(keputusan desain)* untuk menjalankan *artifact* layanan pengelolaan data akademik.
  * **Node Basis Data (Tidak Digambar):** Tidak digambar karena dokumen skenario SIA tidak menetapkan penyimpanan persisten tertentu, sehingga seluruh *artifact* tertelusur 1:1 ke komponen Pertemuan 9.
* **Artifact & Manifestation (`<<manifest>>`):**
  * `Antarmuka Hasil Studi` $\rightarrow$ memanifestasikan `<<component>> Antarmuka Hasil Studi` (ditempatkan di `Perangkat Pengguna`).
  * `Layanan Mahasiswa` $\rightarrow$ memanifestasikan `<<component>> Pengelola Mahasiswa` (ditempatkan di `Lingkungan Eksekusi Aplikasi` pada `Server Aplikasi SIA`).
  * `Layanan Nilai Mata Kuliah` $\rightarrow$ memanifestasikan `<<component>> Pengelola Nilai` / `Pengelola Nilai Mata Kuliah` (ditempatkan di `Lingkungan Eksekusi Aplikasi` pada `Server Aplikasi SIA`).
* **Deployment Relation & Communication Path:** Setiap *artifact* memiliki panah putus-putus `<<deploy>>` menuju batas *node* penampungnya. Satu *communication path* berlabel generik `jalur komunikasi` menghubungkan `Perangkat Pengguna` (kiri) ke `Server Aplikasi SIA` (kanan) mengikuti arah dependensi komponen Pertemuan 9.

### C. Keputusan Desain
* **`KHS`, `Bukti Pengajuan`, dan `Laporan Peminjaman` bukan *artifact*:** Ketiganya adalah dokumen keluaran hasil pembacaan/pengolahan data, bukan berkas hasil implementasi perangkat lunak, sehingga tidak digambar pada *deployment diagram*.
* **`Kalender Akademik` tetap keputusan terbuka:** Sebagaimana pada pertemuan sebelumnya, `Kalender Akademik` tidak digambar sebagai *artifact* maupun *node* pada tugas SIA.
* **Penamaan generik tanpa asumsi produk/protokol:** Nama *node*, *execution environment*, dan *artifact* ditandai sebagai keputusan desain; tidak memakai ekstensi berkas karangan (seperti `.jar`, `.war`, `.exe`), tidak menyebut merek perangkat lunak/basis data, serta memakai label generik `jalur komunikasi` tanpa protokol karangan.
* **Konsistensi topologi:** Pada studi kasus `LAB`, *node* dan *artifact* basis data ditandai secara eksplisit sebagai contoh keputusan desain. Pada tugas `SIA`, digunakan topologi dua *node* agar tidak sekadar menyalin topologi contoh tanpa dasar dokumen.

### D. Pemetaan Susunan Direktori Repositori (`IFRWP5149_2406042_LabAlat`)
```text
IFRWP5149_2406042_LabAlat/
├── 01_skenario/                                  (Tetap, tidak diubah)
├── 03_Latihan_Tools/                             (Tetap)
├── 04_Model_Analisis/
│   ├── P03/ s.d. P09/                            (Tetap, tidak diubah)
│   └── P10/
│       ├── LAB/
│       │   ├── P10_2406042_LAB_deployment_v01.drawio
│       │   └── P10_2406042_LAB_deployment_v01.png
│       └── SIA/
│           ├── P10_2406042_SIA_deployment_v01.drawio
│           └── P10_2406042_SIA_deployment_v01.png
├── 05_Model_Desain/
└── 06_Laporan/
    ├── P09_2406042_jobsheet_review_v01.md        (Tetap)
    └── P10_2406042_jobsheet_review_v01.md        <-- (File ini)
```

---

## 5. Pembahasan & Verifikasi Checklist Penilaian

1. **Ketertelusuran Manifestation (`<<manifest>>`):**
   * Setiap *artifact* layanan dan antarmuka pada diagram `LAB` maupun `SIA` tertelusur 1:1 ke komponen Pertemuan 9 melalui panah `<<manifest>>`, kecuali *artifact* `Basis Data LabAlat` pada contoh `LAB` yang telah ditandai sebagai contoh keputusan desain.
2. **Penempatan & Deployment Relation (`<<deploy>>`):**
   * Seluruh *artifact* ditempatkan di dalam *node*/*execution environment* yang sesuai peran pemakai/penyedia serta dilengkapi panah `<<deploy>>` ke batas *node* beserta alasan tertulisnya.
3. **Notasi & Penanda Keputusan Desain:**
   * *Node*, `<<device>>`, dan `<<executionEnvironment>>` digambar sesuai standar OMG UML 2.5.1 dan seluruh penamaannya ditandai sebagai keputusan desain.
4. **Penamaan Artifact & Communication Path:**
   * Nama *artifact* bebas dari ekstensi berkas karangan maupun nama produk. *Communication path* mengikuti arah dependensi komponen Pertemuan 9 dengan label generik `jalur komunikasi`.
5. **Pengecualian Unsur Terlarang & Opsional:**
   * `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai *artifact*; `Kalender Akademik` tidak digambar sebagai *artifact* maupun *node*. Ketiadaan *node* basis data pada `SIA` konsisten dengan ketiadaan ketetapan penyimpanan persisten pada dokumen.
6. **Penamaan Berkas & Integritas Arsip:**
   * Seluruh berkas `.drawio` dan ekspor `.png` pada folder `04_model_analisis/P10/LAB/` dan `04_model_analisis/P10/SIA/` mengikuti pola penamaan resmi `P10_2406042_*_deployment_v01`, tanpa mengubah atau menimpa berkas Pertemuan 8 dan 9.

---

## 6. Kesimpulan
*Deployment diagram* Pertemuan 10 memetakan komponen perangkat lunak hasil Pertemuan 9 ke lingkungan implementasinya melalui *node*, *device*, *execution environment*, *artifact*, *manifestation*, *deployment relation*, dan *communication path*. Dengan menjaga ketertelusuran 1:1 dari *artifact* ke komponen serta menandai seluruh keputusan desain secara eksplisit—termasuk pengecualian dokumen keluaran (`KHS`, `Bukti Pengajuan`, `Laporan Peminjaman`) dan `Kalender Akademik`—arsitektur implementasi `LAB` dan `SIA` tetap konsisten dengan dokumen skenario tanpa mengarang infrastruktur maupun protokol.
