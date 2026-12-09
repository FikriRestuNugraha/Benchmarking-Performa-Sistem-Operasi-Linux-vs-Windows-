# Dokumentasi Instalasi Benchmarking — Kelompok 1

Folder ini berisi dokumentasi **instalasi dan verifikasi tools** untuk Proyek 7 — Benchmark Performa Sistem Operasi (Linux vs Windows). Dokumentasi ini menjadi bukti bahwa tools sudah dipasang dan dapat dikenali oleh sistem operasi sebelum pengujian benchmark dilakukan.

> **Catatan status:** versi pada tabel di bawah merupakan versi yang pernah diverifikasi pada perangkat Fikri. Setiap anggota tetap harus mencatat versi yang terpasang pada perangkatnya masing-masing. Dokumentasi instalasi bukan hasil benchmark.

## Struktur folder

Simpan bukti sesuai sistem operasi:

```text
Instalasi Benchmarking/
├── README.md
├── Windows/
│   └── (bukti instalasi dan verifikasi Windows)
└── Linux/
    └── (bukti instalasi dan verifikasi Linux)
```

**Penting:** unggah file langsung ke folder `Windows` atau `Linux`. Jangan membuat folder dengan nama sistem operasi yang sama di dalamnya, misalnya `Windows/Windows` atau `Linux/Linux`.

Pada saat README ini diperbarui, file yang sudah berada di repositori masih tersimpan di subfolder tambahan:
- Windows: `Windows/Windows/` — 1 file gambar.
- Linux: `Linux/Linux/` — 6 file gambar.

Untuk unggahan berikutnya, gunakan folder utama sesuai sistem operasi agar susunannya tetap rapi. File lama dapat dipindahkan ke folder utama saat dirapikan.

## Tools dan fungsi

| Sistem operasi | Tools | Fungsi dalam proyek |
|---|---|---|
| Windows | PassMark PerformanceTest | Pengujian performa sistem, termasuk CPU dan memori. |
| Windows dan Linux | FIO | Pengujian performa penyimpanan melalui beban baca/tulis. |
| Linux | Sysbench | Pengujian workload CPU dan memori pada Linux. |
| Linux | Stress-ng | Memberikan beban/stress untuk mengamati respons dan stabilitas sistem; bukan skor benchmark yang dibandingkan langsung dengan tools lain. |
| Linux | htop | Memantau penggunaan CPU, RAM, dan proses. |
| Linux | lm-sensors | Membaca informasi sensor, termasuk suhu perangkat jika sensor didukung. |

Sysbench, Stress-ng, htop, dan lm-sensors pada daftar ini digunakan pada lingkungan Linux. Jangan menjalankan Sysbench melalui WSL lalu mencatatnya sebagai pengujian Windows native. Catat lingkungan yang benar-benar digunakan.

Hasil dari tools yang berbeda tidak otomatis dapat dibandingkan sebagai skor yang setara. Gunakan workload dan metrik yang sebanding, serta jelaskan apabila tools atau metode pengukurannya berbeda.

## Versi yang telah diverifikasi

Versi berikut merupakan catatan dari perangkat Fikri, bukan ketentuan bahwa semua anggota harus menggunakan versi yang sama.

| Sistem operasi | Tools | Versi terverifikasi |
|---|---|---|
| Windows 11 | PassMark PerformanceTest | 11.1 Build 1014 (x64) |
| Windows 11 | FIO | 3.43 |
| Ubuntu 26.04.1 LTS | Sysbench | 1.0.20 |
| Ubuntu 26.04.1 LTS | FIO | 3.41 |
| Ubuntu 26.04.1 LTS | Stress-ng | 0.20.01 |
| Ubuntu 26.04.1 LTS | htop | 3.4.1 |
| Ubuntu 26.04.1 LTS | lm-sensors | Paket 3.6.2-2build1 |

**Perhatian:** versi FIO Windows (3.43) dan Ubuntu (3.41) berbeda. Samakan versinya sebelum pengujian disk formal apabila memungkinkan. Jika tidak memungkinkan, tuliskan perbedaan versi tersebut pada dokumentasi hasil dan pertimbangkan saat menganalisis data.

## Bukti yang perlu diunggah

### Folder Windows

Simpan bukti berikut di `Windows/`:
1. Proses atau tampilan instalasi PassMark PerformanceTest.
2. PassMark berhasil dibuka dan versi/build aplikasi terlihat.
3. Instalasi FIO.
4. Hasil pemeriksaan versi FIO melalui PowerShell atau Command Prompt, misalnya `fio --version`.

### Folder Linux

Simpan bukti berikut di `Linux/`:
1. Perintah instalasi paket melalui Terminal.
2. Proses instalasi selesai tanpa error yang menghalangi penggunaan.
3. Hasil pemeriksaan versi Sysbench, FIO, Stress-ng, dan htop.
4. Verifikasi lm-sensors, termasuk keluaran perintah `sensors` jika sensor tersedia.

Contoh perintah instalasi pada Ubuntu:

```bash
sudo apt update
sudo apt install -y sysbench fio stress-ng htop lm-sensors
```

Contoh pemeriksaan versi:

```bash
sysbench --version
fio --version
stress-ng --version
htop --version
dpkg-query -W lm-sensors
sensors
```

Jika distribusi atau versi sistem operasi berbeda, sesuaikan perintah dan catat sistem yang digunakan.

## Informasi yang wajib dicantumkan

Setiap anggota sebaiknya menyertakan informasi berikut pada nama file, keterangan, atau deskripsi commit:

- Nama anggota.
- Model perangkat atau identitas perangkat yang relevan.
- Sistem operasi dan versinya.
- Lingkungan: **Native/Dual Boot** atau **VirtualBox**.
- Untuk VirtualBox: alokasi vCPU, RAM, dan kapasitas disk virtual.
- Nama tools dan versi yang berhasil diverifikasi.
- Tanggal dokumentasi.

Informasi lingkungan penting karena hasil pada VirtualBox tidak boleh dicampur begitu saja dengan hasil pengujian Native/Dual Boot.

## Penamaan file

Gunakan nama yang konsisten dan mudah dicari. Contoh:

```text
Windows/
├── fikri-passmark-instalasi.png
└── fikri-fio-verifikasi-versi.png

Linux/
├── fikri-ubuntu-instalasi-tools.png
├── fikri-ubuntu-sysbench-versi.png
├── fikri-ubuntu-fio-versi.png
├── fikri-ubuntu-stress-ng-versi.png
└── fikri-ubuntu-sensors.png
```

Nama di atas hanya contoh. Sesuaikan dengan anggota, sistem operasi, dan bukti yang benar-benar tersedia.

## Ketentuan dokumentasi

1. Pastikan teks perintah, nama aplikasi, versi, dan hasil verifikasi terbaca jelas.
2. Ambil tangkapan layar dari proses atau aplikasi yang benar-benar dijalankan; jangan menggunakan gambar ilustrasi sebagai bukti instalasi.
3. Pisahkan bukti Windows dan Linux.
4. Jangan mengunggah kata sandi, token, kunci API, atau informasi pribadi yang tidak diperlukan.
5. Hindari file tidak relevan seperti `desktop.ini`.
6. Folder ini hanya untuk bukti instalasi dan verifikasi tools. Data pengukuran, log benchmark, tabel, grafik, dan analisis hasil disimpan pada bagian hasil pengujian yang terpisah.
7. Jangan menyatakan benchmark telah dilakukan hanya karena tools berhasil diinstal.

---

**Status:** dokumentasi instalasi dan verifikasi tools. Pelaksanaan benchmark, pengumpulan data, serta analisis hasil didokumentasikan secara terpisah setelah pengujian benar-benar dilakukan.
