# MotoTrack
MotoTrack adalah GUI desktop berbasis Python untuk mengelola antrian bengkel. Admin mencatat kendaraan dan jenis layanan, sistem membuat nomor antrian otomatis dan membagi ke _service bay_. Ada layar admin dan layar publik yang menampilkan antrian pelanggan. Data disimpan di .json, .csv, dan .log. Pelanggan akan menerima update tentang status pengerjaan melalui Whatsapp.

## Fitur Utama
- Multi jenis layanan bengkel, masing-masing punya prefix nomor dan durasi estimasi (misal SR001 servis ringan, SB001 servis berat).
- Multi loket yang dapat diaktifkan atau dinonaktifkan.
- Antrean diambil FIFO, status tiket berjalan: Terdaftar → Dikerjakan → Selesai → Diambil.
- Estimasi pengerjaan selesai.
- Layar publik _auto-refresh_.
- Penyimpanan permanen (data tidak hilang saat app ditutup).
- Riwayat layanan dan jumlah pelanggan.
- Tiket servis.
- Sistem update status kendaraan pelanggan melalui WhatsApp.

## Struktur Direktori Folder
```
moto-track/
├── data/state.json
├── data/activity.log
├── exports/riwayat__YYYY-MM-DD.csv
├── tickets/A-BBB.txt
├── main.py
├── manager.py
├── models.py
├── storage.py 
├── README.md 
```
## Detail Proyek
Dosen Pengampu: Sabrina Amelialevi, S.Kom, M.Kom

Anggota Kelompok:
1. Hendarwan Raditya Harsinanto
2. Ricky
3. Arory Putra Setiaboma 

Dibuat dengan tujuan penyelesaian proyek akhir UAS Pemrograman Dasar 2026.
