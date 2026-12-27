# Proyek 7: Benchmarking Performa Sistem Operasi (Linux vs Windows)

Final project mata kuliah **Sistem Operasi**, Kelompok 1, Program Studi Teknik Informatika, Universitas Maritim Raja Ali Haji (2026).

Dosen pengampu: **Ferdi Chahyadi, S.Kom., M.Cs.**

| Nama | NIM |
|---|---|
| Yazira Sartika | 2501020103 |
| Raihan Parsa Ahza Hamizan | 2501020104 |
| Virtuando Jagad Saputrana | 2501020106 |
| Fikri Restu Nugraha | 2501020109 |
| Almand Zaky. S | 2501020114 |

## Ringkasan Hasil
Proyek ini mengukur performa CPU, RAM, dan disk pada Debian dan Windows 11 di satu laptop yang sama.

| Pengujian | Linux (Debian) | Windows 11 | Keterangan |
|---|---:|---:|---|
| PassMark CPU Single Thread | 877 | 466 | Linux 1,88× |
| PassMark CPU Multi Thread | 2517 | 1297 | Linux 1,94× |
| PassMark Memory Mark | 758 | 633 | Linux sekitar 20% lebih tinggi |
| Sequential read | 895 MB/s | 901 MB/s | Selisih kurang dari 1% |
| Sequential write | 680 MB/s | 682 MB/s | Selisih kurang dari 1% |

> Setiap konfigurasi hanya diuji satu kali, pada satu laptop, dengan build PassMark dan waktu uji yang berbeda. Disk diuji dengan alat berbeda (fio dan PassMark). Hasil ini **tidak membuktikan** Linux selalu lebih cepat daripada Windows.

## Rumusan Masalah dan Tujuan

**Rumusan masalah**
1. Bagaimana performa CPU, RAM, dan disk pada Linux dan Windows?
2. Bagaimana pengaruh jumlah thread atau worker dan ukuran blok terhadap hasil pengujian?
3. Apakah metode pengujian yang dipakai sudah adil untuk membandingkan kedua sistem operasi?

**Tujuan**
1. Mengukur performa CPU, RAM, dan disk pada kedua sistem operasi.
2. Menyajikan hasil pengujian dalam bentuk tabel dan grafik.
3. Menganalisis hasil dan menentukan perbaikan pengujian.

## Perancangan Arsitektur
```mermaid
flowchart TD
    HW["Laptop HP 14s-dq0xxx"] --> L["Debian"]
    HW --> W["Windows 11"]
    L --> LC["CPU dan RAM: PassMark, sysbench, stress-ng"]
    L --> LD["Disk: fio"]
    L --> LS["Suhu: lm-sensors"]
    W --> WC["CPU, RAM, disk: PassMark"]
    W --> WS["Stress test dan suhu: OCCT"]
    LC & LD & LS & WC & WS --> A["Tabel, grafik, dan analisis"]
```

## Perangkat Uji
| Komponen | Spesifikasi |
|---|---|
| Perangkat | HP Laptop 14s-dq0xxx |
| Prosesor | Intel Celeron N4120 @ 1,10 GHz, 4 core, 4 thread |
| RAM | 8 GB DDR4 3200 MT/s |
| Penyimpanan | SSD NVMe WDC PC SN530 256 GB |
| Sistem operasi | Debian dan Windows 11 (bergantian) |

## Alat Uji
| Alat | Sistem | Fungsi |
|---|---|---|
| PassMark PerformanceTest V12.0 | Linux (Build 17696), Windows (Build 17539) | CPU dan memori; disk di Windows |
| sysbench 1.0.20 | Linux | CPU dan memori |
| stress-ng | Linux | Beban CPU dan memori |
| fio 3.39 | Linux | Disk |
| lm-sensors | Linux | Suhu perangkat |
| OCCT Personal 18.0.3 | Windows | Stress test dan pemantauan |

Proyek ini memakai alat benchmark yang sudah tersedia.

## Cara Menjalankan Pengujian (Linux)
```bash
sudo apt update
sudo apt install sysbench stress-ng fio lm-sensors
```

**CPU**
```bash
sysbench cpu --threads=1 --time=60 run
sysbench cpu --threads=2 --time=60 run
stress-ng --cpu 2 --timeout 60s --metrics-brief
stress-ng --cpu 0 --timeout 60s --metrics-brief   # 0 = semua core
```

**RAM**
```bash
sysbench memory --memory-total-size=2G --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1M run
sysbench memory --memory-total-size=10G --memory-block-size=1K run
stress-ng --vm 1 --vm-bytes 50% --timeout 60s --metrics-brief
stress-ng --vm 2 --vm-bytes 50% --timeout 60s --metrics-brief
stress-ng --vm 1 --vm-bytes 1G --timeout 60s --metrics-brief
```

**Disk** (memakai berkas uji, bukan partisi sistem)
```bash
COMMON="--filename=testfile --size=1G --ioengine=libaio --direct=1 --iodepth=16 --runtime=60 --time_based --group_reporting"
fio --name=sequential-read  --rw=read      --bs=1M $COMMON
fio --name=sequential-write --rw=write     --bs=1M $COMMON
fio --name=random-read      --rw=randread  --bs=4k $COMMON
fio --name=random-write     --rw=randwrite --bs=4k $COMMON
```

**Suhu:** `watch -n 2 sensors`

Di Windows, pengujian dijalankan dari PassMark (CPU Single Threaded, CPU Multi Threaded, Memory Mark, Disk Mark) dan stress test dari OCCT.

## Hasil Pengujian

### CPU di Linux
| Alat | Thread/worker | Hasil | Latensi rata-rata |
|---|---:|---:|---:|
| sysbench | 1 | 1480,71 events/s | 0,67 ms |
| sysbench | 2 | 2349,62 events/s | 0,85 ms |
| stress-ng | 2 | 1418,53 bogo ops/s | - |
| stress-ng | 4 | 1941,45 bogo ops/s | - |

![Grafik CPU Linux](Benchmark%20Disk%20%26%20Analisis/Dokumentasi/Grafik/02-cpu-linux.png)

Penambahan thread menaikkan performa, tetapi tidak linear: dua thread sysbench menghasilkan 1,59× satu thread.

### CPU di Windows
![Grafik CPU Mark Windows](Benchmark%20Disk%20%26%20Analisis/Dokumentasi/Grafik/05-cpu-windows.png)

Skor multi thread (1297) adalah 2,78× single thread (466). Di Linux rasionya 2,87× (877 ke 2517).

### RAM
| Sub-test PassMark | Linux | Windows | Linux dibanding Windows |
|---|---:|---:|---|
| Memory Mark | 758 | 633 | 20% lebih tinggi |
| Database (Ops/s) | 1147 | 833 | 38% lebih tinggi |
| Read Cached (MB/s) | 4580 | 4451 | 3% lebih tinggi |
| Read Uncached (MB/s) | 3997 | 3310 | 21% lebih tinggi |
| Write (MB/s) | 4362 | 2806 | 55% lebih tinggi |
| Latency (ns, lebih kecil lebih baik) | 70,1 | 76,3 | 8% lebih rendah |
| Threaded Test (MB/s) | 8061 | 6717 | 20% lebih tinggi |

Pengujian sysbench write di Linux (10 GB): blok 1 MiB menghasilkan 10736,14 MiB/s dan blok 1 KiB 3990,46 MiB/s (sekitar 2,69×).

![Grafik ukuran blok memori](Benchmark%20Disk%20%26%20Analisis/Dokumentasi/Grafik/03-memory-blok.png)

### Disk
| Pengujian fio (Linux) | Bandwidth | IOPS | Latensi rata-rata |
|---|---:|---:|---:|
| Sequential read (1 MiB) | 895 MB/s | 853 | 18,74 ms |
| Sequential write (1 MiB) | 680 MB/s | 648 | 24,66 ms |
| Random read (4 KiB) | 299 MB/s | 73,1 ribu | 217 µs |
| Random write (4 KiB) | 194 MB/s | 47,5 ribu | 334 µs |

![Grafik perbandingan disk sekuensial](Benchmark%20Disk%20%26%20Analisis/Dokumentasi/Grafik/01-disk-sequential.png)

PassMark Disk Mark di Windows: skor 9373, Standard Read 901 MB/s, Standard Write 682 MB/s. Hasil random 4 KiB tidak dibandingkan karena queue depth berbeda (fio 16, PassMark 4KQD1 1).

### Suhu dan Stress Test
Linux (lm-sensors, setelah uji fio, bukan suhu puncak): CPU package 48 °C, core 49 °C, NVMe 43,9 °C.

| OCCT di Windows | Tes CPU | Tes Memory |
|---|---:|---:|
| Waktu berjalan | 5 menit 14 detik | 5 menit 29 detik |
| Beban CPU | 100% | 100% |
| Suhu CPU package saat screenshot | 59 °C | 58 °C |
| Error | Tidak ada | Tidak ada |

Suhu puncak CPU package selama pemantauan 78 °C.

## Kesimpulan
1. Pada pengujian PassMark ini, Linux lebih tinggi untuk CPU (1,88× single thread, 1,94× multi thread) dan memori (1,20×).
2. Performa disk sekuensial hampir sama, dengan catatan alat dan parameternya berbeda.
3. Penambahan thread menaikkan performa CPU di Linux, tetapi tidak linear.
4. Ukuran blok sangat memengaruhi throughput memori.
5. Pengujian beban berjalan tanpa error selama durasi yang diamati.
6. Hasil hanya berlaku untuk kondisi yang diuji dan belum dapat digeneralisasi.


## Batasan
- Data berasal dari satu laptop. Perangkat lain dan lingkungan VirtualBox yang direncanakan di proposal belum termasuk.
- Aplikasi benchmarking buatan sendiri yang direncanakan di proposal tidak dibuat; pengujian memakai alat yang sudah tersedia.
- Dokumentasi instalasi di repository dibuat pada laptop lain (MSI Modern 14 C7M, Ubuntu), sehingga versi alatnya dapat berbeda dari laptop uji.

## Struktur Repository
```text
.
├── Instalasi Benchmarking/          # Bukti instalasi alat di Linux dan Windows
├── Benchmark CPU & RAM/             # Laporan progres, screenshot, dan grafik CPU serta RAM
│   ├── charts/
│   └── screenshots/                 # linux/ dan windows/
├── Benchmark Disk & Analisis/       # Laporan progres disk dan analisis
│   └── Dokumentasi/                 # Grafik/, Linux/, Windows/
├── Laporan Project SO Benchmark.pdf
├── Proposal Kelompok 1.docx
└── README.md
```

## Jadwal Pelaksanaan

| Minggu | Aktivitas |
|---:|---|
| 11 | Membuat proposal |
| 12 | Instalasi alat benchmark |
| 13 | Benchmark CPU dan RAM |
| 14 | Benchmark disk dan analisis |
| 15 | Dokumentasi dan presentasi |
- Nurhalizah, A. P., Ramdani, I. N., & Imelda, I. (2026). *Analisis komparatif overhead kinerja CPU pada lingkungan bare metal, Docker container, dan KVM virtual machine berbasis Linux Ubuntu.* Jurnal Algoritma, 23(1). https://doi.org/10.33364/algoritma/v.23-1.3411
- Verano, D. A., & Purnamasari, E. (2025). *Benchmarking kinerja sistem operasi Linux dan Windows dalam pengelolaan proses dan memori.* SMARTICS Journal, 11(2). https://doi.org/10.21067/smartics.v11i2.13850
