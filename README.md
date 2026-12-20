# Aplikasi Nusantara International Primary School

Aplikasi web untuk admin, guru, dan wali murid: absensi dan rekap, SPP, jadwal pelajaran, kalender pendidikan.
Tanpa library tambahan. Data disimpan di satu file database (`data/sekolah.db`).

## Menjalankan di komputer sendiri

1. Pasang Node.js versi 22.13 atau lebih baru (https://nodejs.org).
2. Buka terminal di folder ini, lalu jalankan:

   Mac/Linux:  `ADMIN_PASSWORD=GantiIni123 node server.js`
   Windows (PowerShell):  `$env:ADMIN_PASSWORD="GantiIni123"; node server.js`

3. Buka http://localhost:3000 di browser.
4. Masuk sebagai Admin (username `admin`, password sesuai ADMIN_PASSWORD).
   Jika ADMIN_PASSWORD tidak diisi, password acak dibuat dan ditampilkan di terminal saat pertama kali jalan.

Ingin mencoba dengan beberapa data contoh? Tambahkan `DEMO=1` di depan perintah (hanya terisi bila database masih kosong).

## Mengisi data (lewat tampilan Admin)

1. Tab **Siswa**: tambah siswa dan kelasnya.
2. Tab **Guru**: buat akun guru dan centang kelas yang diajar.
3. Tab **SPP**: atur nominal SPP tiap kelas, lalu tandai pembayaran.
4. Tab **Jadwal** dan **Kalender**: isi jadwal dan agenda.
5. Wali murid masuk dengan mengetik nama lengkap anak dan memilih kelas (huruf besar/kecil tidak berpengaruh).
   Tiap wali hanya menerima data anak itu dari server, bukan data siswa lain.

Daftar kelas bawaan: 1A sampai 6A. Ubah dengan variabel `CLASSES`, misalnya `CLASSES=1A,1B,2A`.
Bulan SPP tertulis tetap Juli 2026 sampai Juni 2027 (konstanta `MONTHS` di `public/index.html`). Ubah tiap tahun ajaran.

## Memasang agar bisa diakses wali murid

Aplikasi harus berjalan di server yang menyala terus dan memakai HTTPS. Pilihan umum: VPS kecil, atau layanan seperti Railway atau Render.
Yang wajib diperhatikan:
- Perintah start: `node server.js`.
- Sediakan **penyimpanan permanen** (persistent disk/volume) dan arahkan `DATA_DIR` ke sana, kalau tidak data hilang saat server restart.
- Isi `ADMIN_PASSWORD` dengan password yang kuat. Jika layanan memakai proxy, isi `TRUST_PROXY=1`.
- Cadangkan folder `data/` secara rutin (salin file `sekolah.db`).

## Catatan keamanan

- Login wali hanya nama lengkap + kelas, sesuai permintaan. Nama anak bisa ditebak oleh orang yang mengenalnya, jadi data absensi dan SPP anak itu bisa dilihat. Server membatasi 10 percobaan gagal per 15 menit per alamat IP, tetapi itu tidak menutup risiko ini. Pertimbangkan menambah PIN dari sekolah.
- Sesi disimpan di memori server, jadi semua orang harus masuk lagi setelah server restart.
- Aplikasi ini belum diuji oleh pihak lain. Sebelum dipakai untuk data siswa sungguhan, sebaiknya diperiksa oleh orang yang paham keamanan web.
