<h1 align="center">DISABLE THERMAL UNIVARSAL</h1>

<div align="center">
    <img src="https://img.shields.io/badge/Updated-2026/04/06-blue.svg?longCache=true&style=popout-round"/>
    <img src="https://img.shields.io/badge/Magisk-Module-green.svg?longCache=true&style=flat-round"/>
    <img src="https://img.shields.io/badge/Author-CJ7-orange.svg?longCache=true&style=flat-round"/>
    <h3>
        <a href="https://github.com/topjohnwu/Magisk">Magisk</a> module untuk menonaktifkan thermal engine perangkat Android (universal).
    </h3>
</div>

## Deskripsi
Modul ini menonaktifkan thermal engine/layanan thermal pada perangkat Android saat boot. Modul ini juga menyertakan **WebUI** untuk memantau status thermal zone dan menerapkan disable thermal secara manual.

> **Peringatan:** Menonaktifkan thermal dapat menyebabkan perangkat overheat, throttling abnormal, atau kerusakan hardware. Gunakan dengan bijak. Semua risiko adalah tanggung jawab Anda sendiri. Jangan gunakan saat mengisi daya sambil bermain game berat.

## Fitur
- Menonaktifkan thermal zone (`/sys/class/thermal/thermal_zone*/mode`)
- Menghentikan layanan thermal umum (thermal-engine, thermald, mi_thermald, thermal HAL, dll)
- WebUI sederhana untuk melihat status thermal & menjalankan disable manual
- Kompatibel sebagai modul Magisk / KernelSU (struktur modul standar)

## WebUI
Buka modul ini dari menu WebUI di manager Anda (KernelSU / Magisk dengan dukungan WebUI). WebUI menampilkan:
- Daftar thermal zone (type, suhu, mode)
- Tombol **Disable Thermal Sekarang**
- Tombol cek layanan/prop thermal

## Instalasi
1. Download ZIP modul.
2. Flash lewat Magisk / KernelSU.
3. Reboot perangkat.

## Catatan
- Perangkat yang berbeda memakai nama layanan/driver thermal yang berbeda; modul ini memakai pendekatan "universal best-effort".
- Jika perangkat Anda memiliki implementasi thermal vendor khusus, beberapa layanan mungkin tetap aktif.

## Author
- CJ7
