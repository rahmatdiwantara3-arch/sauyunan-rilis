# Sauyunan

Aplikasi web lokal untuk studi kelistrikan PLTS desa: baca siteplan, desain jaringan, studi PowerFactory, dan laporan.

## Memasang

1. Unduh [Pasang-Sauyunan.exe](https://github.com/rahmatdiwantara3-arch/sauyunan-rilis/releases/download/pemasang-6843d0ef74a35b73/Pasang-Sauyunan.exe).
2. Klik dua kali. Installer ini belum bertanda tangan digital, jadi Windows bisa menampilkan "Windows protected your PC":
   klik *More info*, lalu *Run anyway*.
3. Klik *Lanjut* sampai selesai, lalu buka Sauyunan dari pintasannya. Python dan semua pustakanya sudah ikut terpasang.

Sauyunan memasang versi terbarunya sendiri setiap kali dibuka, jadi komputernya perlu internet saat itu.

## Yang dibutuhkan

- Windows 10 atau 11, 64-bit
- DIgSILENT PowerFactory 2024 untuk tahap studi
- Microsoft Word untuk PDF laporan

## Lisensi

Sauyunan berlisensi [GNU AGPL-3.0](LICENSE), sama dengan PyMuPDF yang dipakainya untuk membaca PDF, dan diberikan tanpa
jaminan apa pun. Kode tiap versi ada di berkas `Sauyunan-<versi>.zip` pada halaman rilisnya. Pustaka lain yang ikut di
installer membawa lisensinya sendiri di folder `python\Lib\site-packages`.
