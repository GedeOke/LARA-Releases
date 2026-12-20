# Panduan Instalasi & Pengaturan LARA

Panduan ini mencakup instalasi pertama kali, pembaruan versi tanpa menimpa konfigurasi, dan penanganan kendala umum untuk **LARA** (`LARA.exe`).

---

## 1. Kebutuhan Sistem

- Windows 10 atau Windows 11 (64-bit).
- `.NET Framework 4.8` (umumnya sudah terpasang bawaan di Windows 10/11 modern).
- Koneksi internet ke portal EATS dan endpoint Web App Google Apps Script.

Tidak diperlukan browser tambahan, ChromeDriver, maupun Selenium.

---

## 2. Instalasi Pertama Kali

1. Unduh file `LARA-v2.4.1-win-x64.zip` dari halaman [Releases](https://github.com/GedeOke/LARA-Releases/releases/latest).
2. Klik kanan file `.zip` -> pilih **Extract All...** -> arahkan ke folder permanen, misalnya `D:\LARA\` (hindari menjalankan langsung dari dalam file `.zip` atau folder sementara `Temp`).
3. Jalankan `LARA.exe`.
   - Jika muncul peringatan **Windows protected your PC (SmartScreen)** pada kali pertama dijalankan, klik **More info** -> **Run anyway**.
4. Masuk ke menu **Pengaturan** di sidebar kiri, lalu isi:
   - **Koneksi EATS**: `Login URL`, `Email`, dan `Password`.
   - **Koneksi Google Spreadsheet**: `Web App URL` dan `Secret Token` dari proyek Standalone Google Apps Script.
   - **Aturan Keterlambatan & Output**: `Folder output` laporan serta ambang batas telat untuk toko khusus dan toko reguler.
5. Klik **Simpan Pengaturan**, lalu verifikasi menggunakan **Tes Koneksi EATS** dan **Tes Koneksi Sheet**.

### Opsi Konfigurasi Manual via JSON

Sebagai alternatif pengisian lewat antarmuka, salin [config/settings.example.json](config/settings.example.json) ke `D:\LARA\config\settings.json`, lalu sesuaikan nilainya sebelum menjalankan `LARA.exe`.

---

## 3. Struktur Folder Runtime

Setelah digunakan, folder instalasi LARA akan memuat:

```text
D:\LARA\
├── LARA.exe                      # Aplikasi utama
├── LARA.Core.dll                 # Pustaka logika inti LARA
├── *.dll                         # Pustaka pendukung (.NET & OpenXML)
├── config\                       # Pengaturan, alias karyawan/toko, & Database Payroll (JANGAN DIHAPUS)
│   ├── settings.json
│   ├── employee-rules.json
│   └── payroll-db\
├── backups\                      # Backup otomatis sebelum edit karyawan massal
└── logs\                         # Log operasional harian dan log API terfilter
```

---

## 4. Cara Upgrade ke Versi Baru

### Cara Otomatis (Mulai `v2.4.0`)

1. Saat ada rilis baru di `GedeOke/LARA-Releases`, LARA menampilkan banner notifikasi di bagian atas aplikasi (atau klik **Cek Update** di menu **Pengaturan**).
2. Klik **Update Sekarang**. LARA akan mengunduh paket terbaru, memverifikasi SHA-256, memperbarui file binary di folder instalasi saat ini **tanpa mengubah `config\`, `backups\`, dan `logs\`**, lalu restart otomatis.

### Cara Manual

1. Tutup aplikasi `LARA.exe` yang sedang berjalan.
2. Cadangkan folder `config\` dan `backups\` terlebih dahulu.
3. Ekstrak file `.zip` versi terbaru ke folder sementara, lalu salin seluruh file `.exe`, `.dll`, dan `.config` ke folder instalasi lama (`D:\LARA\`) **tanpa menimpa folder `config\`, `backups\`, dan `logs\`**.
4. Jalankan kembali `LARA.exe` dan pastikan nomor versi di sudut kiri atas sidebar sudah berubah.

---

## 5. Penanganan Kendala Umum

| Kendala | Penyebab Umum | Solusi |
|---|---|---|
| `Tes Koneksi Sheet` gagal atau timeout | Jaringan memblokir rute IPv6 atau URL/Token belum tepat | Pastikan `Web App URL` berakhir dengan `/exec` dan `Secret Token` cocok dengan `ROBOT_SECRET_TOKEN` di Apps Script. LARA v2.3.1 sudah memprioritaskan IPv4 secara otomatis. |
| File payroll gagal dibaca saat verifikasi | File `.xlsm`/`.xlsx` masih terbuka dan terkunci di Microsoft Excel | Tutup workbook di Excel, atau pastikan tidak ada proses Excel yang menahan file tersebut, lalu ulangi proses. |
| Karyawan tidak cocok antara EATS, Payroll, dan Spreadsheet | Perbedaan penulisan nama, NIK lama vs baru, atau nama outlet berbeda | Tambahkan pemetaan di menu **Data & Aturan** -> **Alias Nama** atau **Alias Toko**, lalu jalankan ulang verifikasi. |
| Pengaturan tema gelap/terang ingin diubah | Default awal adalah tema terang (`Sage Mist`) | Klik tombol **Mode Gelap (Dusk)** / **Mode Terang (Sage)** di bagian bawah sidebar; pilihan langsung tersimpan otomatis. |
