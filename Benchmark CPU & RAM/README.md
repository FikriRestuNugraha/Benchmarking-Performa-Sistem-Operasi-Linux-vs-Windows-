# Proyek 7: Benchmarking Performa Sistem Operasi (Linux vs Windows)

## Laporan Progress Minggu 13: Benchmark CPU & RAM

**Tujuan proyek:** menganalisis performa CPU, RAM, dan Disk pada dua sistem operasi (Linux dan Windows) melalui stress test, pencatatan hasil, dan grafik perbandingan.

| Minggu | Aktivitas | Status |
|:------:|-----------|:------:|
| 11 | Membuat proposal | Selesai |
| 12 | Instalasi tools benchmark | Selesai |
| **13** | **Benchmark CPU & RAM** | **Laporan ini** |
| 14 | Benchmark disk + analisis | Berikutnya |
| 15 | Dokumentasi dan presentasi | Belum |

---

## 1. Lingkungan Pengujian

| Komponen | Linux | Windows |
|----------|-------|---------|
| Sistem operasi | Debian (hostname `debian-almond`) | Windows |
| CPU | 4 core (terdeteksi `stress-ng`: 4 hog) | Intel Celeron N4120 @ 1.10 GHz, 4 thread |
| RAM | Tersedia untuk uji: ±0,93 – 1,42 GB (lihat catatan di bagian 6) | 8 GB DDR4 3200 MT/s (Lexar LD4AS008G-3200ST) |
| Storage | NVMe (`nvme-pci-0100`) | WDC PC SN530 NVMe, 238 GB |
| Tools benchmark | `sysbench 1.0.20`, `stress-ng`, `lm-sensors` | PassMark PerformanceTest V12.0 (Build 17539) |

---

## 2. Benchmark CPU

### 2.1 Linux

**Perintah yang dijalankan**

```bash
sysbench cpu --threads=1 --time=60 run
sysbench cpu --threads=2 --time=60 run
stress-ng --cpu 2 --timeout 60s --metrics-brief
stress-ng --cpu 0 --timeout 60s --metrics-brief     # 0 = semua core (4 worker)
```

**Hasil sysbench (prime numbers limit 10000, 60 detik)**

| Parameter | 1 thread | 2 thread |
|-----------|:--------:|:--------:|
| Events per second | 1480,71 | 2349,62 |
| Total events | 88.846 | 140.985 |
| Latensi min (ms) | 0,64 | 0,67 |
| Latensi rata-rata (ms) | 0,67 | 0,85 |
| Latensi persentil ke-95 (ms) | 0,73 | 0,99 |
| Latensi max (ms) | 1,10 | 2,52 |

**Hasil stress-ng (60 detik)**

| Parameter | 2 worker | 4 worker (semua core) |
|-----------|:--------:|:---------------------:|
| Bogo ops | 85.112 | 116.492 |
| Bogo ops/s (real time) | 1418,53 | 1941,45 |
| Bogo ops/s (usr+sys time) | 709,15 | 500,95 |
| Gagal / dilewati | 0 / 0 | 0 / 0 |

![Grafik CPU Linux](charts/cpu_linux.png)

**Suhu CPU (lm-sensors, `watch sensors`)**: Package 48 °C, Core 0–3 sekitar 49 °C, NVMe 43,9 °C (batas high CPU 105 °C). Screenshot diambil pada satu waktu sehingga belum menunjukkan suhu puncak saat beban penuh.

<details open>
<summary><b>Bukti screenshot</b></summary>

**sysbench cpu, 1 thread**<br>
<img src="screenshots/linux/sysbench-cpu-1thread.png" alt="sysbench cpu, 1 thread" width="520">

**sysbench cpu, 2 thread**<br>
<img src="screenshots/linux/sysbench-cpu-2thread.png" alt="sysbench cpu, 2 thread" width="520">

**stress-ng cpu, 2 worker**<br>
<img src="screenshots/linux/stress-ng-cpu-2worker.png" alt="stress-ng cpu, 2 worker" width="700">

**stress-ng cpu, 4 worker (semua core)**<br>
<img src="screenshots/linux/stress-ng-cpu-4worker.png" alt="stress-ng cpu, 4 worker (semua core)" width="700">

**lm-sensors, suhu CPU**<br>
<img src="screenshots/linux/lm-sensors-temperatur.png" alt="lm-sensors, suhu CPU" width="700">

</details>

### 2.2 Windows (PassMark PerformanceTest)

| Sub-test | Single thread | Multi thread |
|----------|:-------------:|:------------:|
| **Skor CPU Mark** | **466** | **1.297** |
| Integer (MOps/s) | 2.057 | 5.845 |
| Floating Point (MOps/s) | 1.005 | 2.354 |
| Prime (K/s) | 1.639 | 4.944 |
| Sorting (K/s) | 1.097 | 2.595 |
| Compression (MB/s) | 7,89 | 20,9 |
| AES Encryption (MB/s) | 294 | 846 |
| SHA256 Hashing (MB/s) | 312 | 971 |
| Physics (FPS) | 34,9 | 83,0 |
| Matrix Small - Float (K/s) | 2.713 | 5.272 |
| Matrix Large - Int8 (K/s) | 96,6 | 232 |
| JSON Parsing (MB/s) | 311 | 770 |
| XML Parsing (MB/s) | 439 | 991 |

![Grafik CPU Windows](charts/cpu_windows.png)

<details open>
<summary><b>Bukti screenshot</b></summary>

**PassMark CPU Single Threaded Mark**<br>
<img src="screenshots/windows/passmark-cpu-single.png" alt="PassMark CPU Single Threaded Mark" width="420">

**PassMark CPU Multi Threaded Mark**<br>
<img src="screenshots/windows/passmark-cpu-multi.png" alt="PassMark CPU Multi Threaded Mark" width="420">

</details>

### 2.3 Analisis CPU

- **Skalabilitas multi-thread Linux.** Pada sysbench, 2 thread menghasilkan 1,59x performa 1 thread (2349,62 / 1480,71), atau efisiensi sekitar 79% dari skala ideal 2x. Pada stress-ng, menambah worker dari 2 menjadi 4 hanya menaikkan throughput 1,37x (1941,45 / 1418,53), dan bogo ops/s per waktu CPU turun dari 709,15 menjadi 500,95. Artinya setiap core bekerja lebih lambat ketika semua core dibebani.
- **Latensi.** Latensi rata-rata sysbench naik dari 0,67 ms (1 thread) menjadi 0,85 ms (2 thread), dan latensi maksimum naik dari 1,10 ms menjadi 2,52 ms. Ini wajar karena ada kontensi sumber daya antar thread.
- **Skalabilitas Windows.** Skor multi thread (1.297) adalah 2,78x skor single thread (466) pada 4 thread, atau sekitar 70% dari skala ideal 4x.
- **Penyebab yang mungkin (hipotesis, belum diuji).** Penurunan efisiensi pada beban penuh konsisten dengan keterbatasan CPU kelas Celeron daya rendah (TDP kecil, cache bersama, kemungkinan pembatasan frekuensi akibat panas/daya). Untuk memastikannya, minggu depan suhu dan frekuensi CPU perlu dicatat selama beban berjalan.
- **Stabilitas.** Seluruh uji stress-ng selesai tanpa kegagalan (`failed: 0`, `metrics untrustworthy: 0`).

---

## 3. Benchmark RAM

### 3.1 Linux

**Perintah yang dijalankan**

```bash
sysbench memory --memory-total-size=2G  --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1K run
stress-ng --vm 1 --vm-bytes 1G  --timeout 60s --metrics-brief
stress-ng --vm 1 --vm-bytes 50% --timeout 60s --metrics-brief
stress-ng --vm 2 --vm-bytes 50% --timeout 60s --metrics-brief
```

**Hasil sysbench memory (operasi write, 1 thread, scope global)**

| Konfigurasi | Throughput (MiB/s) | Operasi/detik | Waktu total (s) | Latensi rata-rata (ms) |
|-------------|:------------------:|:-------------:|:---------------:|:----------------------:|
| 2 GB, blok 1 MiB | 10.678,04 | 10.678,04 | 0,1900 | 0,09 |
| 10 GB, blok 1 MiB | 10.736,14 | 10.736,14 | 0,9521 | 0,09 |
| 10 GB, blok 1 KiB | 3.990,46 | 4.086.225,99 | 2,5644 | 0,00 |

![Grafik RAM Linux sysbench](charts/ram_linux_sysbench.png)

**Hasil stress-ng vm (60 detik)**

| Konfigurasi | Memori per worker | Memori tersedia | Bogo ops | Bogo ops/s (real) | Bogo ops/s (usr+sys) |
|-------------|:-----------------:|:---------------:|:--------:|:-----------------:|:--------------------:|
| 1 worker, 1 GB | 1 GB | 1,42 GB | 3.449.507 | 57.484,46 | 62.720,03 |
| 1 worker, 50% | 497,73 MB | 988,07 MB | 2.597.708 | 43.294,54 | 44.728,16 |
| 2 worker, 50% | 234,38 MB | 930,13 MB | 2.685.242 | 44.752,41 | 22.776,05 |

![Grafik RAM Linux stress-ng](charts/ram_linux_stressng.png)

<details open>
<summary><b>Bukti screenshot</b></summary>

**sysbench memory, 2 GB blok 1 MiB**<br>
<img src="screenshots/linux/sysbench-mem-2G-blok1M.png" alt="sysbench memory, 2 GB blok 1 MiB" width="520">

**sysbench memory, 10 GB blok 1 MiB**<br>
<img src="screenshots/linux/sysbench-mem-10G-blok1M.png" alt="sysbench memory, 10 GB blok 1 MiB" width="520">

**sysbench memory, 10 GB blok 1 KiB**<br>
<img src="screenshots/linux/sysbench-mem-10G-blok1K.png" alt="sysbench memory, 10 GB blok 1 KiB" width="520">

**stress-ng vm, 1 worker 1 GB**<br>
<img src="screenshots/linux/stress-ng-vm-1worker-1G.png" alt="stress-ng vm, 1 worker 1 GB" width="700">

**stress-ng vm, 1 worker 50% RAM**<br>
<img src="screenshots/linux/stress-ng-vm-1worker-50persen.png" alt="stress-ng vm, 1 worker 50% RAM" width="700">

**stress-ng vm, 2 worker 50% RAM**<br>
<img src="screenshots/linux/stress-ng-vm-2worker-50persen.png" alt="stress-ng vm, 2 worker 50% RAM" width="700">

</details>

### 3.2 Windows (PassMark Memory Mark)

Modul RAM: 8 GB DDR4 3200 MT/s, Lexar LD4AS008G-3200ST.

| Sub-test | Hasil |
|----------|:-----:|
| **Skor Memory Mark** | **633** |
| Database | 833 Ops/s |
| Read Cached | 4.451 MB/s |
| Read Un-Cached | 3.310 MB/s |
| Write | 2.806 MB/s |
| Latency | 76,3 ns |
| Threaded Test | 6.717 MB/s |

![Grafik RAM Windows](charts/ram_windows.png)

<details open>
<summary><b>Bukti screenshot</b></summary>

**PassMark Memory Mark**<br>
<img src="screenshots/windows/passmark-memory.png" alt="PassMark Memory Mark" width="420">

</details>

### 3.3 Analisis RAM

- **Pengaruh ukuran blok (Linux).** Dengan total data sama (10 GB), blok 1 MiB mencapai 10.736 MiB/s sedangkan blok 1 KiB hanya 3.990 MiB/s, sekitar 2,7x lebih lambat. Blok kecil membutuhkan jauh lebih banyak operasi (10.485.760 vs 10.240), sehingga overhead per operasi menjadi dominan.
- **Pengaruh total data (Linux).** Hasil 2 GB (10.678 MiB/s) dan 10 GB (10.736 MiB/s) hampir sama (selisih sekitar 0,5%), sehingga throughput tidak bergantung pada total data yang ditransfer.
- **Beban stress-ng (Linux).** Throughput total dengan 1 worker (43.294 ops/s) dan 2 worker (44.752 ops/s) pada 50% memori nyaris sama (selisih sekitar 3%), tetapi ops/s per waktu CPU turun hampir setengah (44.728 menjadi 22.776). Menambah worker tidak meningkatkan throughput secara berarti, yang menunjukkan jalur memori sudah menjadi pembatas, bukan CPU. Hasil 1 worker 1 GB lebih tinggi (57.484 ops/s) dibanding 1 worker 50% (43.294 ops/s), namun kedua uji dijalankan pada kondisi memori tersedia yang berbeda (1,42 GB vs 988 MB) sehingga tidak bisa dibandingkan langsung.
- **Perbandingan dengan Windows.** Angka write Linux (sysbench, ±10,7 GiB/s) jauh lebih tinggi dari write Windows (PassMark, 2,8 GB/s). **Angka ini tidak boleh langsung disimpulkan sebagai Linux lebih cepat**, karena metodologinya berbeda: sysbench menulis ulang satu blok 1 MiB berulang kali (kemungkinan besar berada di cache CPU), sedangkan PassMark menguji dengan buffer yang lebih besar dan pola akses berbeda. Hipotesis ini belum diverifikasi.

---

## 4. Ringkasan Temuan Sementara

1. Skalabilitas CPU tidak linear pada kedua OS (Linux 1,37x–1,59x untuk penggandaan thread/worker, Windows 2,78x untuk 4 thread).
2. Ukuran blok memori sangat memengaruhi throughput sysbench (blok 1 KiB sekitar 2,7x lebih lambat dari 1 MiB).
3. Seluruh stress test Linux berjalan stabil tanpa error.
4. Perbandingan langsung Linux vs Windows belum valid karena tool yang dipakai berbeda (lihat bagian 5).

## 5. Keterbatasan

- **Tool berbeda di tiap OS.** Linux memakai `sysbench`/`stress-ng` (satuan: events/s, bogo ops/s, MiB/s), Windows memakai PassMark (skor dan MB/s). Angka tidak sebanding satu-satu.
- **Jumlah thread tidak setara.** sysbench Linux diuji dengan 1 dan 2 thread, PassMark multi thread memakai 4 thread.
- **Satu kali pengulangan.** Setiap konfigurasi dijalankan sekali, sehingga belum ada rata-rata atau standar deviasi.
- **Suhu dan frekuensi** belum dicatat sepanjang uji berlangsung.

## 6. Catatan Kondisi RAM Linux

Pada Linux, `stress-ng` melaporkan memori tersedia hanya ±0,93 – 1,42 GB, sedangkan Windows memiliki 8 GB. Selisih ini memengaruhi ukuran beban uji RAM (misalnya 50% di Linux hanya sekitar 234–498 MB per worker). Kondisi ini perlu dijelaskan (misalnya konfigurasi mesin Linux) dan sebaiknya diseragamkan sebelum perbandingan akhir.

## 7. Rencana Minggu 14 dan Seterusnya

- [ ] Benchmark disk dengan `fio` (sequential/random read-write) di Linux dan Disk Mark di Windows (screenshot sudah tersedia).
- [ ] Jalankan `sysbench cpu --threads=4` agar jumlah thread setara dengan Windows.
- [ ] Ulangi tiap uji minimal 3 kali dan hitung rata-rata serta standar deviasi.
- [ ] Catat suhu dan frekuensi CPU selama beban berjalan.
- [ ] Jika memungkinkan, gunakan tool lintas platform yang sama di kedua OS (misalnya `sysbench` atau Geekbench) untuk perbandingan yang adil.
- [ ] Susun grafik perbandingan akhir dan laporan analisis lengkap.

## 8. Struktur Folder

```
Benchmark CPU & RAM/
├── README.md        # laporan ini
├── charts/          # grafik hasil benchmark CPU & RAM
└── screenshots/
    ├── linux/       # bukti hasil sysbench, stress-ng, lm-sensors
    └── windows/     # bukti hasil PassMark PerformanceTest
```
