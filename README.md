# Proyek 7 — Benchmark Performa Sistem Operasi (Linux vs Windows)

Repositori Kelompok 1 untuk proyek Mata Kuliah **Sistem Operasi**.

Proyek ini bertujuan mengukur dan membandingkan kinerja **CPU, RAM, dan disk storage** pada Windows 11 dan distribusi Linux (Ubuntu dan Debian). Pengujian menggunakan perangkat benchmark yang sesuai dengan kebutuhan dan kompatibilitas sistem operasi.

> **Status proyek:** tahap persiapan dan pelaksanaan pengujian sesuai proposal. Parameter final, data hasil benchmark, grafik, dan kesimpulan akan ditambahkan setelah pengujian dilakukan dan diverifikasi.

## Identitas Proyek

| Keterangan | Informasi |
|---|---|
| Mata kuliah | Sistem Operasi |
| Proyek | Proyek 7 — Benchmark Performa Sistem Operasi (Linux vs Windows) |
| Kelompok | 1 |
| Dosen pengampu | Ferdi Chahyadi, S.Kom., M.Cs. |
| Program studi | Teknik Informatika |
| Institusi | Universitas Maritim Raja Ali Haji |
| Tahun | 2026 |

## Anggota Kelompok

Nama dan NIM mengikuti proposal.

| No. | Nama | NIM |
|---:|---|---|
| 1 | Yazira Sartika | 2501020103 |
| 2 | Raihan Parsa Ahza Hamizan | 2501020104 |
| 3 | Virtuando Jagad Saputrana | 2501020106 |
| 4 | Fikri Restu Nugraha | 2501020109 |
| 5 | Almand Zaky.S | 2501020114 |

Pembagian tanggung jawab teknis dapat disesuaikan dengan kebutuhan pelaksanaan dan koordinasi kelompok.

## Latar Belakang dan Tujuan

Setiap sistem operasi memiliki pendekatan pengelolaan sumber daya yang berbeda. Karena itu, proyek ini melakukan pengujian terukur untuk mengamati performa sistem operasi pada beban kerja yang telah ditentukan.

Tujuan proyek:
- Menguji performa CPU, RAM, dan disk pada Windows 11 serta distribusi Linux yang digunakan kelompok.
- Mengumpulkan dan membandingkan hasil berdasarkan perangkat serta sistem operasi.
- Mengamati respons sistem ketika diberi beban melalui pengujian stress.
- Menyajikan hasil dalam tabel, grafik, dan laporan analisis.
- Mendokumentasikan konfigurasi, langkah kerja, serta hasil agar pengujian dapat ditelusuri kembali.

## Ruang Lingkup

Pengujian berfokus pada tiga komponen:

| Komponen | Fokus pengujian | Tools yang direncanakan |
|---|---|---|
| CPU | Kinerja pemrosesan berdasarkan workload dan parameter yang sesuai | Sysbench dan/atau alat yang kompatibel |
| RAM | Operasi memori, termasuk pembacaan/penulisan jika didukung | Sysbench dan/atau alat yang kompatibel |
| Disk storage | Kecepatan baca/tulis, IOPS, dan latency jika didukung | FIO |

**Stress-ng** direncanakan sebagai alat pendukung untuk memberikan beban dan mengamati respons sistem Linux. Hasil stress test merupakan data pendukung, bukan skor yang dibandingkan langsung dengan skor benchmark dari alat lain.

Tools dan parameter akhir ditentukan setelah instalasi, pemeriksaan kompatibilitas, dan uji coba awal. Pembuatan aplikasi benchmark sendiri bukan fokus proyek.

## Sistem Operasi dan Lingkungan Pengujian

Sistem operasi yang menjadi objek proyek:
- Windows 11
- Ubuntu
- Debian

### Metode pengujian

**1. Pengujian utama — Native**

Windows dan Linux dijalankan langsung pada perangkat keras (misalnya dual boot) yang sama. Perbandingan utama diutamakan pada perangkat yang memiliki kedua sistem operasi tersebut agar pengaruh perbedaan hardware dapat dikurangi.

**2. Pengujian tambahan — VirtualBox**

Linux yang dijalankan melalui VirtualBox digunakan untuk pengamatan tambahan. Hasil VirtualBox harus dicatat dan dianalisis terpisah dari hasil Native karena alokasi vCPU, RAM, dan storage virtual memengaruhi hasil.

> Hasil dari perangkat yang berbeda tidak boleh dianggap sebagai perbandingan langsung yang setara tanpa mempertimbangkan perbedaan spesifikasi perangkat.

## Inventaris Perangkat Pengujian

Spesifikasi berikut disalin dari tabel inventaris proposal dan perlu diperiksa kembali sebelum eksperimen.

| Anggota | Perangkat dan spesifikasi | Lingkungan yang direncanakan |
|---|---|---|
| Fikri | MSI Modern 14 C7M; AMD Ryzen 5 7430U; RAM 16 GB; SSD NVMe 512 GB | Windows 11 dan Ubuntu (Native) |
| Almand | HP Laptop 14s-dq0xxx; Intel Celeron N4120; RAM 8 GB; SSD NVMe 256 GB | Windows 11 dan Debian (Native) |
| Virtuando | ASUS Vivobook Go E1404FA; AMD Ryzen 5 7520U; RAM 16 GB; SSD NVMe 512 GB | Windows 11 dan Ubuntu (Native) |
| Raihan | ASUS ROG Zephyrus M15 GU502LW; Intel Core i7-10875H; RAM 16 GB; SSD sekitar 1 TB | Windows 11 dan Ubuntu melalui VirtualBox |
| Yazira | Lenovo 20XLS06700; AMD Ryzen 5 PRO 5650U; RAM 24 GB; SSD NVMe 512 GB | Windows 11 dan Ubuntu melalui VirtualBox |

Catatan:
- Inventaris merupakan rencana sesuai proposal, bukan hasil verifikasi perangkat terkini.
- Versi sistem operasi, model storage, serta detail spesifikasi harus diperiksa kembali sebelum pengujian.
- Konfigurasi mesin virtual (vCPU, RAM, dan penyimpanan) harus ikut didokumentasikan.

## Metodologi Pengujian

### 1. Persiapan

- Memeriksa spesifikasi perangkat dan sistem operasi.
- Memasang Sysbench, FIO, dan Stress-ng sesuai kompatibilitas.
- Mencatat versi setiap tools.
- Melakukan uji coba awal untuk memastikan tools berjalan.
- Menetapkan workload, parameter, durasi, dan metode pencatatan berdasarkan hasil uji coba.

### 2. Pengujian CPU

Pengujian mengukur kemampuan prosesor menjalankan workload komputasi. Parameter yang akan ditentukan mencakup jenis workload, jumlah thread, dan durasi pengujian sesuai kemampuan tools.

### 3. Pengujian RAM

Pengujian mengevaluasi operasi memori, ukuran data, serta kecepatan operasi jika didukung tools. Informasi penggunaan RAM dapat dicatat sebagai data pendukung.

### 4. Pengujian Disk

Pengujian menggunakan FIO atau alat lain yang sesuai untuk mengukur baca/tulis, IOPS, dan latency jika tersedia. Pengujian wajib menggunakan **file uji khusus**, bukan raw disk atau partisi sistem.

### 5. Pengumpulan dan Analisis Data

Setiap hasil dicatat bersama identitas perangkat, sistem operasi, versi tools, konfigurasi, parameter, satuan, dan lingkungan pengujian (Native atau VirtualBox). Data disusun dalam tabel dan grafik, kemudian dianalisis dengan mempertimbangkan spesifikasi perangkat serta kondisi pengujian.

Pengulangan pengujian dilakukan jika memungkinkan. Jumlah pengulangan dan parameter final belum ditetapkan di proposal dan akan diputuskan setelah uji coba awal.

## Prinsip Keadilan dan Keamanan Pengujian

- Gunakan perangkat yang sama untuk perbandingan utama Windows dan Linux Native.
- Samakan workload dan parameter sejauh didukung oleh tools pada kedua sistem.
- Catat kondisi pengujian, konfigurasi, versi OS, dan versi tools.
- Pisahkan data Native dan VirtualBox.
- Jangan membandingkan hasil dari hardware berbeda tanpa menjelaskan perbedaan spesifikasinya.
- Tutup aplikasi yang tidak diperlukan dan jaga kondisi pasokan daya tetap stabil.
- Cadangkan data penting sebelum eksperimen.
- Pantau suhu dan stabilitas perangkat ketika stress test berjalan.
- Hentikan pengujian jika suhu berlebihan, perangkat mati mendadak, atau terjadi restart tidak terduga.

## Rencana Jadwal

Jadwal berikut mengikuti proposal proyek.

| Minggu | Aktivitas | Target |
|---:|---|---|
| 11 | Membuat proposal | Menetapkan tujuan, ruang lingkup, metode, dan rencana proyek |
| 12 | Instalasi tools benchmark | Memasang dan memeriksa Sysbench, FIO, Stress-ng; mencatat versi dan melakukan uji coba awal |
| 13 | Benchmark CPU dan RAM | Menjalankan pengujian serta menyimpan data dan log |
| 14 | Benchmark disk dan analisis | Menguji disk, melakukan stress test pendukung, mengolah hasil, dan membuat grafik awal |
| 15 | Dokumentasi dan presentasi | Menyelesaikan laporan, merapikan repository, menyiapkan demonstrasi, dan presentasi akhir |

## Target Luaran

Sesuai proposal, luaran proyek meliputi:
1. Data hasil pengujian CPU, RAM, dan disk.
2. Tabel dan grafik perbandingan.
3. Analisis hasil pengujian.
4. Dokumentasi spesifikasi perangkat, sistem operasi, tools, dan konfigurasi.
5. Laporan akhir.
6. Materi presentasi dan demonstrasi sistem.
7. File konfigurasi atau skrip pendukung yang relevan.

## Struktur Repository

Struktur berikut merupakan **struktur yang direncanakan** untuk mengorganisasi dokumen dan hasil proyek. Folder dapat ditambahkan sesuai kebutuhan pelaksanaan.

```text
.
├── README.md
├── docs/
│   ├── proposal/
│   ├── laporan-akhir/
│   └── referensi/
├── benchmark/
│   ├── windows/
│   ├── ubuntu/
│   ├── debian/
│   ├── konfigurasi/
│   └── scripts/
├── data/
│   ├── mentah/
│   ├── olahan/
│   └── templat/
├── analisis/
├── bukti-pengujian/
│   └── screenshot/
└── presentasi/
```

## Referensi dan Dokumentasi Tools

- [Dokumentasi Debian](https://www.debian.org/doc/)
- [Dokumentasi FIO](https://fio.readthedocs.io/)
- [Sysbench — GitHub](https://github.com/akopytov/sysbench)
- [Stress-ng — GitHub](https://github.com/ColinIanKing/stress-ng)

---

**Catatan:** README ini menjelaskan rencana berdasarkan proposal Kelompok 1. Hasil benchmark, grafik, dan kesimpulan tidak dicantumkan sebelum eksperimen benar-benar dilakukan dan datanya tersedia.

