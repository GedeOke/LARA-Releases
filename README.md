<p align="center">
  <img src="assets/lara-logo.png" alt="Logo LARA" width="110" />
</p>

# LARA - Layanan Automasi Rekap Absensi

[![Platform](https://img.shields.io/badge/Platform-Windows%20(.NET%204.8)-1D5B4E?style=flat-square)](https://github.com/GedeOke/LARA-Releases/releases)
[![Release](https://img.shields.io/badge/Release-v2.4.1-8A6318?style=flat-square)](https://github.com/GedeOke/LARA-Releases/releases/tag/v2.4.1)

**LARA** (*Layanan Automasi Rekap Absensi*, `LARA.exe`) adalah aplikasi desktop Windows untuk membantu tim operasional dan HR melakukan rekap absensi EATS ke workbook payroll Excel, memproses form lupa/kendala absen dari Google Spreadsheet, menjalankan mutasi outlet karyawan, memantau masa kontrak, serta menyinkronkan Master Data Karyawan secara langsung lewat HTTP API native tanpa browser.

> **Pengguna baru?** Ikuti langkah instalasi dan konfigurasi awal di [SETUP.md](SETUP.md).

---

## Ringkasan Fitur

- **Proses Payroll & Absensi**: Tarik kehadiran EATS per periode dan scope cabang, verifikasi otomatis terhadap file payroll `.xlsm`/`.xlsx`, isi sel aman (`m`, `t`, `I`) ke salinan workbook tanpa merusak macro, serta proses approval lembur dan kehadiran PENDING (dengan opsi filter exclude mekanik per Area Coordinator sebelum eksekusi).
- **Upload Form Absen Live**: Ambil data langsung dari Google Spreadsheet (`FORM LUPA ABSEN` dan `FORM KENDALA ABSEN`) lengkap dengan kolom `Catatan`, pilih mutasi outlet manual lewat dropdown outlet live EATS, dan tulis hasil tinjauan ke salinan workbook payroll.
- **Mutasi Karyawan & Sync Outlet**: Validasi file Excel mutasi terhadap katalog live EATS, edit baris bermasalah langsung di tabel lewat dropdown searchable, jalankan perpindahan lokasi dan departemen ke EATS, lalu sinkronkan `Outlet (terkini)` ke Master Spreadsheet.
- **Edit Karyawan Massal**: Perbarui batas `AllowedReqAtt` (Sisa Pengajuan Kehadiran) per karyawan dengan backup lokal otomatis sebelum eksekusi dan dukungan rollback.
- **Data & Aturan Karyawan**: Kelola `Alias Nama` dan `Alias Toko`, telusuri `Data Live EATS` secara server-side, serta arsipkan multi-periode workbook payroll di `Database Payroll` untuk sinkronisasi `Jabatan` dan `Salary (Rp)` periode terbaru per NIK ke Google Spreadsheet.
- **Report Habis Kontrak**: Pantau karyawan aktif yang kontraknya sudah lewat atau akan habis dengan filter **`<= N hari`** maupun **`Rentang Tanggal`** (`Dari` s.d. `Sampai`), lengkap dengan gaji terbaru, rekap absensi 3 bulan terakhir, status SP, dan ekspor hasil filter ke Excel 2 sheet.
- **Auto-Update 1-Klik**: Cek pembaruan otomatis di background saat startup (serta tombol manual **Cek Update** di Pengaturan), tampilkan banner notifikasi, verifikasi SHA-256, dan perbarui binary otomatis di folder LARA tanpa mengubah `config\`, `backups\`, maupun `logs\`.
- **Antarmuka Ringan & Dua Tema**: Sidebar collapsible, pagination 50 baris per halaman di seluruh tabel data, serta perpindahan cepat antara tema terang (**Sage Mist**) dan tema gelap (**Forest Dusk**).

---

## Quick Start

1. Unduh paket rilis terbaru `LARA-v2.4.1-win-x64.zip` dari halaman [Releases](https://github.com/GedeOke/LARA-Releases/releases/latest).
2. Ekstrak ke folder khusus (misalnya `D:\LARA\`).
3. Jalankan `LARA.exe`, buka menu **Pengaturan**, lalu isi kredensial akun EATS, URL Web App + Secret Token Google Apps Script, dan folder output. Klik **Simpan Pengaturan** serta uji koneksi lewat tombol **Tes Koneksi EATS** dan **Tes Koneksi Sheet**.
4. Jika ingin mengisi konfigurasi lewat file JSON sebelum membuka aplikasi, salin [config/settings.example.json](config/settings.example.json) ke `config\settings.json` di dalam folder instalasi LARA.

Panduan instalasi lengkap, cara upgrade versi tanpa kehilangan konfigurasi, dan pemecahan masalah tersedia di [SETUP.md](SETUP.md).

---

## Catatan Rilis Terbaru (`v2.4.1`)

- **Optimasi Performa Payroll & Laptop RAM 4 GB**: Pre-index aturan alias/toko `O(1)` (`CompiledEmployeeRules`), bucket `(Tanggal, HurufAwal)`, dan banded `EditDistance` memangkas waktu CPU `Verifikasi` + `Isi Payroll` 3 hari dari >2 menit menjadi ~2 detik (GC turun 99,2%).
- **Logging Async & Tarik API 4x Paralel**: NLog memakai `AsyncTargetWrapper` + `KeepFileOpen` agar UI thread tidak terblokir disk, penarikan `GetAttendance` EATS berjalan 4x paralel aman (~3,2x lebih cepat), reuse `GetCompanyLookup`, dan `FaceAttendance` hanya menyapu tanggal yang jam masuknya kosong.
- **Filter Waktu Report Kontrak**: Tambah pilihan **`Rentang Tanggal`** (`Dari` s.d. `Sampai`) di samping mode **`<= N hari`**, lengkap dengan ringkasan dan Export Excel yang otomatis mengikuti filter aktif.
- **Auto-Updater 1-Klik (`v2.4.0+`)**: Pengguna `v2.4.0` cukup klik **Update Sekarang** pada banner notifikasi untuk naik ke `v2.4.1` otomatis tanpa mengubah `config\`, `backups\`, maupun `logs\`.
