# Progres 4: Benchmarking Performa Sistem Operasi (Linux vs Windows)

**Mata Kuliah:** Sistem Operasi (Kelas C)  
**Kelompok:** 1  
**Tanggal Progres:** 23 Desember 2026

| No | Nama | NIM |
|----|------|-----|
| 1 | Fikri Restu Nugraha | 2501020109 |
| 2 | Virtuando Jagad Saputrana | 2501020106 |
| 3 | Almand Zaky. S | 2501020114 |
| 4 | Yazira Sartika | 2501020103 |
| 5 | Raihan Pharsa | 2501020104 |

---

## 1. Abstrak

Project ini menganalisis performa CPU, RAM, dan disk pada Linux (Debian) dan Windows. Pengujian Linux memakai sysbench, stress-ng, fio, dan lm-sensors, sedangkan pengujian Windows memakai PassMark PerformanceTest V12.0. Hasil disk sequential kedua sistem hampir sama (baca 895 vs 901 MB/s, tulis 680 vs 682 MB/s). Hasil CPU dan RAM belum dapat dibandingkan langsung karena alat ujinya berbeda, sehingga pada tahap ini belum ditarik kesimpulan sistem operasi mana yang lebih cepat.

## 2. Pendahuluan

Sistem operasi mengatur penjadwalan proses, manajemen memori, dan akses penyimpanan, sehingga dapat memengaruhi performa perangkat. Benchmarking digunakan untuk mengukur performa tersebut dengan beban kerja yang terkontrol. Progres 4 berfokus pada pengujian sistem, analisis hasil, serta identifikasi masalah dan rencana optimasi.

## 3. Rumusan Masalah dan Tujuan

**Rumusan masalah**

1. Bagaimana performa CPU, RAM, dan disk pada Linux dan Windows?
2. Bagaimana pengaruh jumlah thread/worker dan ukuran blok terhadap hasil pengujian?
3. Apakah metode pengujian yang dipakai sudah adil untuk membandingkan kedua sistem operasi?

**Tujuan**

1. Mengukur performa CPU, RAM, dan disk pada kedua sistem operasi.
2. Menyajikan hasil dalam bentuk tabel dan grafik perbandingan.
3. Menganalisis hasil serta menentukan perbaikan pengujian.

## 4. Perancangan Arsitektur

```mermaid
flowchart TD
    HW[Perangkat uji] --> L[Linux Debian]
    HW --> W[Windows]
    L --> LC[CPU: sysbench, stress-ng]
    L --> LM[RAM: sysbench, stress-ng]
    L --> LD[Disk: fio]
    L --> LS[Suhu: lm-sensors]
    W --> WP[PassMark PerformanceTest<br>CPU, Memory, Disk]
    LC & LM & LD & LS & WP --> A[Tabel, grafik, analisis]
```

**Spesifikasi yang tercatat pada screenshot**

| Komponen | Linux | Windows |
|---|---|---|
| Sistem | Debian (host `debian-almond`) | Windows |
| CPU | 4 core (model tidak tampak) | Intel Celeron N4120 @ 1,10 GHz, 4 thread |
| RAM | Total tidak tampak | 8 GB DDR4 3200 MT/s |
| Disk | NVMe (`nvme0n1`) | WDC PC SN530 NVMe 256 GB |

Karena model CPU, total RAM, dan model SSD tidak tampak pada screenshot Linux, kesamaan perangkat belum dapat dibuktikan dari dokumentasi ini.

## 5. Implementasi

### 5.1 Instalasi tools (Debian)

```bash
sudo apt update
sudo apt install sysbench stress-ng fio lm-sensors
```

Di Windows digunakan PassMark PerformanceTest V12.0 (Build 17539).

### 5.2 Perintah pengujian Linux

```bash
# CPU
sysbench cpu --threads=1 --time=60 run
sysbench cpu --threads=2 --time=60 run
stress-ng --cpu 2 --timeout 60s --metrics-brief
stress-ng --cpu 0 --timeout 60s --metrics-brief

# RAM
sysbench memory --memory-total-size=2G  --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1K run
stress-ng --vm 1 --vm-bytes 50% --timeout 60s --metrics-brief
stress-ng --vm 2 --vm-bytes 50% --timeout 60s --metrics-brief
stress-ng --vm 1 --vm-bytes 1G  --timeout 60s --metrics-brief

# Suhu
watch -n 2 sensors
```

Konfigurasi fio (contoh sequential read):

```bash
fio --name=sequential-read --filename=testfile --size=1G --rw=read --bs=1M \
    --ioengine=libaio --direct=1 --iodepth=16 --runtime=60 --time_based --group_reporting
```

Pengujian lain mengganti `--rw` menjadi `write`, `randread`, atau `randwrite`. Uji random memakai `--bs=4k`.

## 6. Pengujian dan Analisis

### 6.1 CPU di Linux

| Pengujian | Thread/worker | Hasil | Latensi rata-rata |
|---|---|---|---|
| sysbench | 1 | 1480,71 events/s | 0,67 ms |
| sysbench | 2 | 2349,62 events/s | 0,85 ms |
| stress-ng | 2 | 1418,53 bogo ops/s | - |
| stress-ng | 4 | 1941,45 bogo ops/s | - |

![Skalabilitas CPU Linux](../Progres%204/Dokumentasi/Grafik/02-cpu-linux.png)

- Pada sysbench, dua thread menghasilkan 1,59 kali performa satu thread (efisiensi sekitar 79%), disertai kenaikan latensi.
- Pada stress-ng, empat worker hanya 1,37 kali dari dua worker. Bogo ops per detik CPU time turun dari 709,15 menjadi 500,95 (sekitar 29%).
- Dugaan penyebabnya adalah penurunan frekuensi akibat batas daya atau suhu ketika semua core aktif. Dugaan ini **belum dibuktikan** karena frekuensi CPU tidak direkam.

### 6.2 CPU di Windows

| Sub-test | Single thread | Multi thread | Rasio |
|---|---|---|---|
| **CPU Mark** | **466** | **1297** | **2,78×** |
| Integer (MOps/s) | 2057 | 5845 | 2,84× |
| Floating Point (MOps/s) | 1005 | 2354 | 2,34× |
| Prime (K/s) | 1639 | 4944 | 3,02× |
| Sorting (K/s) | 1097 | 2595 | 2,37× |
| Compression (MB/s) | 7,89 | 20,9 | 2,65× |
| AES Encryption (MB/s) | 294 | 846 | 2,88× |
| SHA256 (MB/s) | 312 | 971 | 3,11× |
| Physics (FPS) | 34,9 | 83,0 | 2,38× |
| Matrix Small (K/s) | 2713 | 5272 | 1,94× |
| Matrix Large (K/s) | 96,6 | 232 | 2,40× |
| JSON Parsing (MB/s) | 311 | 770 | 2,48× |
| XML Parsing (MB/s) | 439 | 991 | 2,26× |

![CPU Mark Windows](../Progres%204/Dokumentasi/Grafik/05-cpu-windows.png)

Peningkatan multi thread bergantung pada jenis beban. Angka PassMark tidak boleh dibandingkan langsung dengan events/s sysbench karena algoritma dan satuannya berbeda.

### 6.3 RAM di Linux

| Pengujian | Konfigurasi | Hasil |
|---|---|---|
| sysbench write | 2 GB, blok 1 MiB | 10678,04 MiB/s |
| sysbench write | 10 GB, blok 1 MiB | 10736,14 MiB/s |
| sysbench write | 10 GB, blok 1 KiB | 3990,46 MiB/s |
| stress-ng vm | 1 worker, 50% (497,73 MB) | 43294,54 bogo ops/s |
| stress-ng vm | 2 worker, 50% (468,76 MB total) | 44752,41 bogo ops/s |
| stress-ng vm | 1 worker, 1 GB | 57484,46 bogo ops/s |

![Pengaruh ukuran blok](../Progres%204/Dokumentasi/Grafik/03-memory-blok.png)

- Blok 1 MiB sekitar 2,69 kali lebih cepat daripada blok 1 KiB. Blok kecil membutuhkan jauh lebih banyak operasi untuk jumlah data yang sama, sehingga overhead per operasi lebih besar.
- Total data 2 GB dan 10 GB memberi hasil hampir sama. Namun uji 2 GB hanya berjalan 0,19 detik, sehingga uji 10 GB lebih layak dipakai.
- Menambah worker vm dari 1 menjadi 2 hanya menaikkan hasil sekitar 3%.
- Memori tersedia saat pengujian berbeda-beda (sekitar 930 MB sampai 1,42 GB), sehingga hasil stress-ng vm antar konfigurasi tidak sepenuhnya setara.

### 6.4 RAM di Windows

**Memory Mark: 633**

| Sub-test | Hasil |
|---|---|
| Database Operations | 833 Ops/s |
| Read Cached | 4451 MB/s |
| Read Uncached | 3310 MB/s |
| Write | 2806 MB/s |
| Latency | 76,3 ns |
| Threaded | 6717 MB/s |

Nilai write PassMark (2806 MB/s) tidak dapat dibandingkan langsung dengan sysbench (10736 MiB/s) karena metode pengukurannya berbeda.

### 6.5 Disk di Linux (fio)

| Pengujian | Bandwidth | IOPS | Latensi rata-rata |
|---|---|---|---|
| Sequential read (1 MiB) | 895 MB/s (853 MiB/s) | 853 | 18,74 ms |
| Sequential write (1 MiB) | 680 MB/s (649 MiB/s) | 648 | 24,66 ms |
| Random read (4 KiB) | 299 MB/s (285 MiB/s) | 73,1k | 217 µs |
| Random write (4 KiB) | 194 MB/s (185 MiB/s) | 47,5k | 334 µs |

![Hasil fio](../Progres%204/Dokumentasi/Grafik/04-fio-linux.png)

- Akses sequential jauh lebih tinggi bandwidth-nya daripada random karena data dipindahkan dalam blok besar.
- Pada random read, pemakaian CPU proses fio mencapai hampir 100% satu core (usr 25,90% + sys 74,03%). Artinya hasil random read kemungkinan dibatasi CPU, bukan hanya SSD.

### 6.6 Disk di Windows (PassMark)

**Disk Mark: 9373**

| Sub-test | Hasil |
|---|---|
| Standard Read | 901 MB/s |
| Standard Write | 682 MB/s |
| IOPS 32KQD20 | 797 MB/s |
| IOPS 4KQD1 | 29,9 MB/s |

### 6.7 Perbandingan Linux dan Windows

| Metrik | Linux | Windows | Selisih |
|---|---|---|---|
| Sequential read | 895 MB/s | 901 MB/s | < 1% |
| Sequential write | 680 MB/s | 682 MB/s | < 1% |

![Perbandingan disk](../Progres%204/Dokumentasi/Grafik/01-disk-sequential.png)

Perbandingan ini bersifat **indikatif** karena parameter fio dan PassMark tidak sama. Hasil random 4 KiB tidak dibandingkan karena fio memakai queue depth 16, sedangkan PassMark `4KQD1` memakai queue depth 1.

### 6.8 Suhu CPU

Pembacaan `sensors` menunjukkan suhu package 48 °C, tiap core 49 °C, dan NVMe 43,9 °C. Screenshot diambil setelah rangkaian uji fio, sehingga **bukan suhu puncak** saat CPU dibebani penuh.

### 6.9 Kendala dan Rencana Optimasi

| Kendala yang ditemukan | Rencana perbaikan |
|---|---|
| Alat uji Linux dan Windows berbeda | Jalankan [PassMark PerformanceTest Linux](https://www.passmark.com/products/pt_linux/index.php) untuk CPU dan RAM |
| Parameter uji disk tidak sama | Jalankan fio juga di Windows (`--ioengine=windowsaio`) dengan parameter lain yang sama |
| sysbench CPU baru diuji 1 dan 2 thread | Tambahkan uji `--threads=4` |
| Penyebab efisiensi multi-core belum terbukti | Rekam suhu dan frekuensi CPU selama stress test |
| Random read dibatasi satu core | Uji tambahan dengan `--numjobs=4` |
| Setiap uji baru dijalankan satu kali per konfigurasi | Ulangi minimal 3 kali lalu ambil rata-rata |
| Spesifikasi Linux belum lengkap | Catat keluaran `lscpu`, `free -h`, `lsblk`, dan `uname -r` |

## 7. Kesimpulan

1. Performa disk sequential Linux dan Windows hampir sama pada pengujian ini, dengan catatan alat dan parameternya berbeda.
2. Di Linux, penambahan thread menaikkan performa CPU tetapi tidak linear.
3. Ukuran blok sangat memengaruhi throughput memori: blok 1 MiB sekitar 2,69 kali blok 1 KiB.
4. Belum dapat disimpulkan sistem operasi mana yang unggul pada CPU dan RAM. Diperlukan pengujian ulang dengan alat yang sama pada tahap berikutnya.

## 8. Daftar Pustaka

- sysbench: https://github.com/akopytov/sysbench
- stress-ng: https://github.com/ColinIanKing/stress-ng
- fio Documentation: https://fio.readthedocs.io/
- lm-sensors: https://github.com/lm-sensors/lm-sensors
- PassMark PerformanceTest: https://www.passmark.com/products/performancetest/
- PassMark PerformanceTest Linux: https://www.passmark.com/products/pt_linux/index.php

## 9. Lampiran (Screenshot)

### 9.1 Linux

**sysbench cpu 1 thread**

![sysbench cpu 1 thread](../Progres%204/Dokumentasi/Linux/01-sysbench-cpu-1-thread.png)

**sysbench cpu 2 thread**

![sysbench cpu 2 thread](../Progres%204/Dokumentasi/Linux/02-sysbench-cpu-2-thread.png)

**stress ng cpu 2 worker**

![stress ng cpu 2 worker](../Progres%204/Dokumentasi/Linux/03-stress-ng-cpu-2-worker.png)

**stress ng cpu 4 worker**

![stress ng cpu 4 worker](../Progres%204/Dokumentasi/Linux/04-stress-ng-cpu-4-worker.png)

**sysbench memory 2g blok 1m**

![sysbench memory 2g blok 1m](../Progres%204/Dokumentasi/Linux/05-sysbench-memory-2g-blok-1m.png)

**sysbench memory 10g blok 1m**

![sysbench memory 10g blok 1m](../Progres%204/Dokumentasi/Linux/06-sysbench-memory-10g-blok-1m.png)

**sysbench memory 10g blok 1k**

![sysbench memory 10g blok 1k](../Progres%204/Dokumentasi/Linux/07-sysbench-memory-10g-blok-1k.png)

**stress ng vm 1 worker 50%**

![stress ng vm 1 worker 50%](../Progres%204/Dokumentasi/Linux/08-stress-ng-vm-1-worker-50persen.png)

**stress ng vm 2 worker 50%**

![stress ng vm 2 worker 50%](../Progres%204/Dokumentasi/Linux/09-stress-ng-vm-2-worker-50persen.png)

**stress ng vm 1 worker 1g**

![stress ng vm 1 worker 1g](../Progres%204/Dokumentasi/Linux/10-stress-ng-vm-1-worker-1g.png)

**fio sequential read**

![fio sequential read](../Progres%204/Dokumentasi/Linux/11-fio-sequential-read.png)

**fio sequential write**

![fio sequential write](../Progres%204/Dokumentasi/Linux/12-fio-sequential-write.png)

**fio random read**

![fio random read](../Progres%204/Dokumentasi/Linux/13-fio-random-read.png)

**fio random write**

![fio random write](../Progres%204/Dokumentasi/Linux/14-fio-random-write.png)

**lm sensors suhu cpu**

![lm sensors suhu cpu](../Progres%204/Dokumentasi/Linux/15-lm-sensors-suhu-cpu.png)

### 9.2 Windows

**passmark cpu single thread**

![passmark cpu single thread](../Progres%204/Dokumentasi/Windows/01-passmark-cpu-single-thread.png)

**passmark cpu multi thread**

![passmark cpu multi thread](../Progres%204/Dokumentasi/Windows/02-passmark-cpu-multi-thread.png)

**passmark memory mark**

![passmark memory mark](../Progres%204/Dokumentasi/Windows/03-passmark-memory-mark.png)

**passmark disk mark**

![passmark disk mark](../Progres%204/Dokumentasi/Windows/04-passmark-disk-mark.png)
