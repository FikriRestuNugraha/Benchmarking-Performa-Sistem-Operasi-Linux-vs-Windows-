# Bukti Instalasi Tools Benchmark — Fikri Restu Nugraha

Dokumentasi ini berisi bukti pemasangan dan pemeriksaan awal tools pada laptop milik **Fikri Restu Nugraha** untuk Proyek 7 — Benchmark Performa Sistem Operasi (Linux vs Windows).

> **Status:** instalasi dan verifikasi awal tools. Belum ada benchmark resmi yang dijalankan dan belum ada hasil performa yang dianalisis.

## 1. Perangkat dan lingkungan

| Komponen | Spesifikasi |
|---|---|
| Laptop | MSI Modern 14 C7M |
| Prosesor | AMD Ryzen 5 7430U (6 core / 12 thread) |
| RAM | 16 GB DDR4 |
| Penyimpanan | SSD NVMe 512 GB |
| Metode | Dual boot / native |

### Sistem operasi

| Sistem operasi | Versi |
|---|---|
| Windows | Windows 11 Home Single Language 25H2 |
| Linux | Ubuntu 26.04.1 LTS (Resolute), kernel 7.0.0-42-generic |

## 2. Tools yang dipasang dan diverifikasi

### Ubuntu 26.04.1 LTS

| Tools | Versi yang terlihat | Fungsi dalam proyek | Status bukti |
|---|---:|---|---|
| Sysbench | 1.0.20 | Benchmark CPU dan operasi memori | Terverifikasi melalui `sysbench --version` |
| FIO | 3.41 | Benchmark performa baca/tulis storage | Terverifikasi melalui `fio --version` |
| Stress-ng | 0.20.01 | Memberikan beban CPU/memori untuk pengamatan respons sistem | Terverifikasi melalui `stress-ng --version` |
| htop | 3.4.1 | Monitoring proses, penggunaan CPU, dan RAM | Terverifikasi melalui `htop --version` |
| lm-sensors | 3.6.2-2build1 | Membaca sensor temperatur perangkat | Paket terpasang; perintah `sensors` berhasil menampilkan data |

Perintah instalasi yang digunakan:

```bash
sudo apt update
sudo apt install -y sysbench fio stress-ng htop lm-sensors
```

Perintah verifikasi:

```bash
sysbench --version
fio --version
stress-ng --version
htop --version
sensors
```

### Windows 11

| Tools | Versi yang diketahui | Fungsi dalam proyek | Status bukti |
|---|---:|---|---|
| PassMark PerformanceTest | 11.1 | Benchmark CPU dan memori; aplikasi berhasil dibuka | Tampilan aplikasi disertakan pada bukti Windows |
| FIO | 3.43 | Benchmark performa baca/tulis storage | Versi pernah diverifikasi melalui `fio --version`; tangkapan layar verifikasi belum disertakan pada folder ini |

## 3. Dokumentasi bukti instalasi

### Ubuntu

**01 — Pembaruan daftar paket dan ringkasan perintah instalasi**

![Bukti Ubuntu 01](Linux/01-apt-update-dan-perintah-instalasi.webp)

**02 — Paket yang akan dipasang dan proses pengunduhan**

![Bukti Ubuntu 02](Linux/02-daftar-paket-dan-pengunduhan.webp)

**03 — Proses unpack paket**

![Bukti Ubuntu 03](Linux/03-proses-unpack-paket.webp)

**04 — Konfigurasi dan penyelesaian instalasi paket**

![Bukti Ubuntu 04](Linux/04-konfigurasi-paket.webp)

**05 — Pemeriksaan versi tools dan pembacaan sensor**

![Bukti Ubuntu 05](Linux/05-verifikasi-versi-dan-sensor.webp)

**06 — Detail pembacaan sensor perangkat**

![Bukti Ubuntu 06](Linux/06-detail-sensor.webp)

### Windows

**PassMark PerformanceTest 11.1 — aplikasi berhasil dibuka**

![Bukti PassMark Windows](Windows/01-passmark-performance-test-11-1.webp)

## 4. Catatan teknis sebelum benchmark resmi

1. Versi FIO yang tercatat pada Windows adalah **3.43**, sedangkan pada Ubuntu adalah **3.41**. Versi perlu disamakan sebelum pengujian disk resmi, atau perbedaan versi harus dicatat dan dipertimbangkan dalam analisis.
2. Sysbench dan Stress-ng pada dokumentasi ini digunakan di Linux. Keduanya tidak dianggap sebagai pengujian native Windows.
3. htop dan lm-sensors adalah alat monitoring/pendukung, bukan penghasil skor benchmark utama.
4. PassMark yang dibuktikan pada folder ini adalah aplikasi Windows versi 11.1. Instalasi PassMark Linux belum termasuk bukti ini.
5. Screenshot temperatur hanya menunjukkan pembacaan sensor pada saat perintah dijalankan; bukan hasil stress test atau hasil benchmark.
6. Untuk pengujian FIO, gunakan file uji khusus. Jangan arahkan FIO ke raw disk atau partisi sistem.
7. Pengujian Windows dan Ubuntu pada laptop ini dilakukan sebagai lingkungan native/dual boot. Pastikan workload, parameter, kondisi daya, dan pengulangan dibuat konsisten.

## 5. Batas cakupan dokumentasi

Folder ini hanya mencatat **instalasi serta verifikasi awal alat pada perangkat Fikri**. Folder ini tidak memuat:
- hasil benchmark CPU, RAM, atau disk;
- grafik perbandingan;
- analisis performa Windows dan Ubuntu; atau
- kesimpulan penelitian.

Hasil tersebut akan ditambahkan setelah prosedur benchmark kelompok ditetapkan dan eksperimen benar-benar dijalankan.
