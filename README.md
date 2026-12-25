# SIMANJA — UPT Puskesmas Lendah I

Portal mandiri Sistem Manajemen Penilaian Kinerja untuk Penanggung Jawab Unit (PJ UNIT).

## Publikasi
Aktifkan GitHub Pages melalui Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
Alamat yang disiapkan: https://admenld1.github.io/SIMANJA/

## Akses
- Portal ini khusus akun Admin PJ UNIT.
- Akun dibuat dan dikelola Admin Utama dari RUANG TU → Kepegawaian → SIMANJA → Akun PJ UNIT.
- Login PJ UNIT diverifikasi oleh Google Apps Script yang sama dengan RUANG TU.
- Hak akses dan filter data pegawai ditentukan di backend, bukan hanya dari tampilan.
- Lima kelompok: TU / ADMEN; UKM; KIA; FARMASI–LAB–PENDAFTARAN–GIGI; BP UMUM.

## Backend
Konfigurasi publik GAS ada pada `assets/js/config.js`. Jangan menaruh kode akses, password, token, ID spreadsheet privat, atau data pegawai pada repository.
