# Telegram Username Scanner

Bot Telegram untuk menghasilkan kandidat username dan memeriksa status username melalui akun Telegram worker.

## Persyaratan
- Python 3.10 atau lebih baru
- Kredensial Telegram API dan token bot

## Instalasi
1. Buat virtual environment.
2. Instal dependensi: `pip install -r requirements.txt`
3. Salin `.env.example` menjadi `.env`, lalu isi nilainya.
4. Jalankan bot: `python bot.py`

Untuk login akun worker, jalankan `python login.py` setelah konfigurasi API di `.env` tersedia.

## Variabel lingkungan
- `BOT_TOKEN`: token bot Telegram.
- `OWNER_ID`: Telegram chat ID pemilik bot.
- `API_ID`: Telegram API ID.
- `API_HASH`: Telegram API hash.

Jangan commit file `.env`, database, file sesi Telegram, atau log ke repository.
