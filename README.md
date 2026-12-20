# Nusantara International Primary School: Portal Sekolah

Prototipe aplikasi web untuk sekolah dasar dengan tiga peran (admin, guru, wali murid): absensi dan rekap kehadiran, pembayaran SPP, jadwal pelajaran, dan kalender pendidikan. Dibuat sebagai tugas mata kuliah **[Aplikasi Manajemen Komputer]** dengan bantuan AI.

- **Pengembang:** [Annisa Desanti] ([2530109050])
- **Dosen pengampu:** [Kukuh Rohman Hidayat]
- **Demo online:** [ https://annisadsi.github.io/Nusantara-International-School/]

> Nama sekolah, nama guru, nama siswa, dan semua data dalam aplikasi adalah **data fiktif** untuk keperluan tugas. Tidak ada data pribadi.

## Akun untuk mencoba

| Peran | Cara masuk |
|---|---|
| Admin | Username `admin`, password `admin123` |
| Guru kelas 1A | Username `guru1`, password `guru123` |
| Guru kelas 2A | Username `guru2`, password `guru123` |
| Guru kelas 3A | Username `guru3`, password `guru123` |
| Wali murid | Pilih tab **Wali Murid**, lalu ketik nama lengkap anak dan kelasnya (tanpa password). Contoh: `Aisyah Putri Rahma`, kelas `1A` |

## Fitur

| Menu | Keterangan | Admin | Guru | Wali murid |
|---|---|---|---|---|
| Beranda (Anak Saya untuk wali) | Ringkasan kehadiran dan kondisi hari ini | Ya | Ya | Ya |
| Absensi | Input kehadiran harian per kelas (hadir, sakit, izin, alpa) dan rekap bulanan | Ya | Ya (kelasnya) | Lihat kehadiran anak |
| SPP | Pembayaran SPP per bulan per siswa | Ya | Tidak | Lihat tagihan anak |
| Jadwal | Jadwal pelajaran per kelas | Ya (ubah) | Lihat | Lihat |
| Kalender | Kalender pendidikan (libur, ujian, kegiatan, rapat) | Ya (ubah) | Lihat | Lihat |
| Siswa | Tambah dan hapus data siswa | Ya | Tidak | Tidak |

Aplikasi juga punya tampilan responsif untuk HP dan mode gelap otomatis mengikuti pengaturan perangkat.

## Cara menjalankan

1. Buka alamat demo online di atas, atau
2. Unduh repository ini, lalu buka file `index.html` di browser. Tidak perlu instalasi.

## Teknologi

HTML, CSS, dan JavaScript dalam satu file (`index.html`). Data disimpan di `localStorage` browser. Dibuat dengan bantuan AI.

## Batasan versi ini

- Data tersimpan di browser perangkat yang dipakai, jadi tidak sama di perangkat lain dan bisa hilang kalau data situs dihapus (ada tombol reset ke data contoh).
- Password belum dienkripsi, dan login wali murid hanya memakai nama anak, sehingga belum aman untuk dipakai sungguhan.
- Ini prototipe untuk demonstrasi, belum terhubung ke database atau sistem pembayaran.

## Rencana pengembangan

- Database online dan login yang aman.
- Notifikasi tagihan SPP dan pengumuman sekolah.
- Cetak rapor dan laporan.
