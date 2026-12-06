<div align="center">

# DISABLE THERMAL UNIVARSAL

**Magisk / KernelSU Module untuk menonaktifkan thermal secara universal (best-effort)**

![Version](https://img.shields.io/badge/Version-1.12-7c3aed?style=flat-square)
![Updated](https://img.shields.io/badge/Updated-2026--04--06-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Android-green?style=flat-square)
![Author](https://img.shields.io/badge/Author-CJ7-orange?style=flat-square)

</div>

---

## Ringkasan

**DISABLE THERMAL UNIVARSAL** adalah modul Magisk/KernelSU yang mencoba menonaktifkan thermal engine, thermal zone, dan layanan thermal terkait pada perangkat Android saat boot. Modul ini juga dilengkapi **WebUI** (tema dark purple) untuk memantau status thermal dan menjalankan perintah disable secara manual.

> [!WARNING]
> **Peringatan penting**
> - Menonaktifkan thermal dapat menyebabkan **overheat**, throttling tidak normal, penurunan umur baterai, atau **kerusakan hardware**.
> - Gunakan dengan bijak dan pahami risikonya.
> - **Jangan** mengisi daya sambil bermain game berat saat modul aktif.
> - Semua risiko sepenuhnya menjadi tanggung jawab pengguna.

---

## Fitur

- **Disable thermal saat boot** melalui `service.sh` (late start).
- **Disable thermal zone** secara best-effort (`/sys/class/thermal/thermal_zone*/mode`).
- **Hentikan layanan thermal umum** (contoh: `thermal-engine`, `thermald`, `mi_thermald`, thermal HAL, dll).
- **Set properti/flag thermal** terkait ke kondisi non-aktif (best-effort, tergantung perangkat).
- **WebUI bawaan** untuk:
  - Melihat status thermal zone (type/suhu/mode)
  - Melihat properti thermal (`getprop | grep thermal`)
  - Menjalankan disable thermal manual
  - Mengecek layanan/prop thermal
- **Tombol Action (`action.sh`)** untuk membuat snapshot status dan menjalankan WebUI server lokal (busybox httpd).
- **Update channel Magisk** via `updateJson`.

---

## Kompatibilitas

- **Root manager:** Magisk / KernelSU (dan varian yang mendukung struktur modul serupa).
- **Perangkat:** Universal (best-effort).
- **Catatan:** Nama service, path thermal, dan perilaku driver berbeda-beda tiap device/ROM/vendor. Modul ini tidak menjamin semua thermal pada semua perangkat bisa dimatikan total.

---

## Instalasi

1. Download file ZIP modul terbaru.
2. Buka **Magisk / KernelSU**.
3. Pilih **Install from storage** lalu pilih ZIP modul.
4. Reboot perangkat.
5. (Opsional) Buka menu **WebUI** modul untuk memeriksa status.

---

## Cara Menggunakan WebUI

### 1. Buka dari WebUI Manager (disarankan)
Buka modul dari menu **WebUI** di KernelSU/Magisk. Mode ini paling disarankan karena WebUI memakai API `ksu.exec` untuk membaca status dan menjalankan perintah.

Yang ditampilkan di WebUI:
- **Status Thermal:** daftar thermal zone (type, suhu, mode/policy)
- **Aksi Cepat:** tombol *Disable Thermal Sekarang* dan *Cek Layanan Thermal*
- **Status Prop Thermal:** output `getprop | grep thermal`
- **Link YouTube:** [@CJ7xGAM1NG](https://www.youtube.com/@CJ7xGAM1NG)

### 2. Tombol Action (alternatif/snapshot)
Tombol **Action** modul menjalankan `action.sh`:
- Membuat snapshot status ke `webroot/status.txt`
- Mencoba menjalankan server lokal `http://127.0.0.1:8765/` (jika `busybox httpd` tersedia)
- Tekan Action lagi untuk menghentikan server

> Jika WebUI dibuka lewat browser biasa, fungsi eksekusi shell live bisa terbatas. Gunakan snapshot (`status.txt`) atau buka lewat WebUI manager.

---

## Struktur Modul (ringkas)

```text
.
├── module.prop
├── customize.sh
├── service.sh / common/service.sh
├── post-fs-data.sh / common/post-fs-data.sh
├── action.sh
├── webroot/                # WebUI (HTML/CSS/JS + banner)
├── system/                 # File/override thermal (best-effort)
├── update.json             # Metadata update Magisk
└── CHANGELOG.md
```

---

## Update Magisk

Modul ini menyertakan `updateJson` di `module.prop`:

```prop
updateJson=https://raw.githubusercontent.com/Hafiezanarman/DISABLE-THERMAL-UNIVARSAL/main/update.json
```

Agar notifikasi update muncul:
1. File `update.json` dan `CHANGELOG.md` harus tersedia di branch `main` repo GitHub.
2. Release/tag dan file ZIP harus sesuai dengan URL di `update.json`.
3. Versi yang terpasang harus lebih rendah dari `versionCode` di `update.json`.

---

## Catatan Penting

- Modul ini bekerja dengan pendekatan **universal best-effort**; hasil bisa berbeda di setiap perangkat.
- Beberapa layanan thermal bisa hidup kembali oleh vendor service/ROM tertentu.
- Jika mengalami bootloop, panas berlebih, atau perilaku aneh, nonaktifkan/hapus modul melalui safe mode / recovery / module manager.
- Gunakan hanya jika Anda benar-benar memahami dampaknya.

---

## Changelog

Lihat riwayat perubahan di [CHANGELOG.md](./CHANGELOG.md).

---

## Kredit

- **Author:** CJ7
- **YouTube:** [https://www.youtube.com/@CJ7xGAM1NG](https://www.youtube.com/@CJ7xGAM1NG)

---

<div align="center">

**Gunakan dengan bijak. Risiko ditanggung pengguna.**

</div>
