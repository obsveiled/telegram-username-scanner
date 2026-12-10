# Telegram Username Scanner

Bot Telegram untuk membuat kandidat username dari kata dasar, lalu memeriksa status kandidat melalui akun Telegram worker yang ditambahkan oleh owner.

## Fitur

- Input satu atau beberapa kata dasar (satu kata per baris atau dipisahkan koma).
- Sembilan kriteria variasi: On Point, Semi On Point, Canon, Scanon, Tamping, Tamdal, Ganti Huruf, Kurang Huruf, dan Pindah Huruf.
- Pemeriksaan username melalui Telegram API menggunakan akun worker.
- Beberapa worker dengan antrean bersama; worker berjenis private hanya mengambil tugas milik owner.
- Pengiriman hasil satu per satu atau rekap di akhir.
- Role owner, admin, VIP, dan basic; kuota harian dapat diatur owner.
- Riwayat hasil, pembatalan antrean, dan penanganan FloodWait.
- SQLite untuk menyimpan user, akun worker, kuota, dan riwayat scan.

## Persyaratan

- Python 3.11 atau lebih baru.
- Bot token dari @BotFather.
- API_ID dan API_HASH dari https://my.telegram.org.
- OWNER_ID berupa Telegram numeric user ID.
- Akun Telegram yang sah dan mendapat izin pemiliknya untuk digunakan sebagai worker.

## Instalasi lokal

1. Clone atau unduh repository.
2. Buat virtual environment: `python -m venv .venv`.
3. Aktifkan environment: Windows PowerShell `.venv\\Scripts\\Activate.ps1`; Linux/macOS `source .venv/bin/activate`.
4. Instal dependensi: `python -m pip install -r requirements.txt`.
5. Salin `.env.example` menjadi `.env`, lalu isi `BOT_TOKEN`, `OWNER_ID`, `API_ID`, dan `API_HASH`.
6. Jalankan: `python bot.py`.
7. Buka chat pribadi bot dan kirim `/start`.

## Menambahkan worker

1. Buka menu **Akun worker** sebagai owner.
2. Pilih cakupan **Publik** (dapat membantu scan semua pengguna) atau **Private** (khusus tugas owner).
3. Masukkan nomor telepon akun worker dalam format internasional, misalnya `+628123456789`.
4. Masukkan kode login dan password 2FA bila diminta.

Pesan nomor, kode, dan password diminta melalui chat privat. Bot berusaha menghapus pesan sensitif setelah diproses, tetapi penghapusan pesan bukan jaminan bahwa pesan tidak pernah terlihat atau tersimpan. File sesi Telethon disimpan di `sessions/`; lindungi folder ini seperti kredensial akun. Menghapus worker dari bot menghapus file sesi lokal, tetapi sesi Telegram juga perlu dicabut dari **Settings → Devices** bila ingin memutus akses sepenuhnya.

## Aturan username dan batas pemeriksaan

- Kata dasar dan kandidat yang dibuat dibatasi ke huruf kecil `a-z`, panjang 5–32 karakter. Scanner sengaja tidak membuat kandidat dengan angka atau underscore.
- Hasil `tersedia` adalah hasil pemeriksaan pada saat scan, bukan jaminan username tetap tersedia atau dapat diklaim nanti.
- Telegram dapat menerapkan FloodWait atau pembatasan lain. Worker yang terkena FloodWait dijeda; hindari penggunaan agresif.
- Setiap worker menggunakan jeda 10 detik antar pemeriksaan.

## Data dan keamanan

- `.env`, `sessions/`, file `.session`, database, dan log adalah data privat/runtime. Jangan unggah atau membagikannya.
- `scanner.db` menyimpan akun pengguna, konfigurasi, kuota, riwayat, dan metadata worker. Simpan backup database secara privat.
- Gunakan hanya akun worker yang kamu miliki atau yang pemiliknya memberi izin.
- Jangan pernah mengirim token, API hash, kode OTP, password 2FA, atau file sesi ke repository.

## Restart dan deployment

Bot memakai polling Telegram dan koneksi Telethon yang berjalan terus-menerus; jalankan pada host Python yang mendukung proses jangka panjang serta penyimpanan persisten. Cloudflare Workers bukan target langsung untuk menjalankan proses Python/Telethon ini.

Database dan sesi worker tetap ada setelah restart jika direktori proyek disimpan pada disk persisten. Namun, antrean scan yang belum selesai tidak otomatis dilanjutkan setelah proses berhenti; statusnya ditandai `terhenti` agar tidak dianggap selesai. Siapkan backup privat untuk `scanner.db` dan `sessions/`.

## Pengujian

Jalankan:

```bash
python -m compileall -q bot.py scanner.py db.py tests
python -m unittest discover -s tests -v
```

Unit test memeriksa validasi dan pembentukan kandidat serta operasi/migrasi database. Tes tersebut tidak menggantikan uji integrasi dengan bot dan akun Telegram sungguhan.
