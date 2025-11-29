xrp-qris-telegram-payment-gateway

Sistem pembayaran otomatis untuk produk digital (EA, indikator, eBook, video tutorial) menggunakan QRIS, XRP, dan XNO, terintegrasi dengan Telegram Bot sebagai pusat notifikasi, manajemen order, dan verifikasi pembayaran.

🚀 Fitur Utama

Pembayaran QRIS (Manual / Semi-Otomatis)

User menerima kode QR langsung

Admin menerima notifikasi order

Konfirmasi dapat otomatis via webhook atau manual

Pembayaran Crypto (XRP & XNO) — Full Auto

Generate alamat pembayaran + memo/tag

Monitoring transaksi real-time

Order otomatis berubah status menjadi Paid

Notifikasi otomatis ke admin & user

Telegram Bot Control Panel

/start → menu utama

/buat_order → membuat invoice

/cek_order → cek status pembayaran

Admin menu → dashboard admin, cek transaksi, broadcast, update harga

Dukungan Produk Digital

EA (expiry bisa di-set otomatis lewat MetaEditor)

Indikator (tanpa expiry)

eBook

Video tutorial

Template digital

Lisensi digital

Deployment Mudah

Docker & docker-compose

Reverse proxy via Nginx

Struktur modular (API + Worker + Bot)

📂 Struktur Direktori

xrp-qris-telegram-payment-gateway/
├── README.md
├── .env.example
├── requirements.txt
├── src/
│ ├── config.py
│ ├── utils/
│ ├── payment/
│ ├── bot/
│ ├── database/
│ └── services/
├── tests/
└── deploy/

⚙️ Instalasi Lokal

Clone Repository
git clone https://github.com/USERNAME/xrp-qris-telegram-payment-gateway.git

cd xrp-qris-telegram-payment-gateway

Install Dependencies
pip install -r requirements.txt

Setup Environment
cp .env.example .env

Isi variabel berikut di .env:
TELEGRAM_BOT_TOKEN=
ADMIN_ID=
DATABASE_URL=
XRP_WALLET_ADDRESS=
XRP_API_KEY=
XNO_WALLET_ADDRESS=
QRIS_MERCHANT_ID=
WEBHOOK_SECRET=

🧠 Cara Kerja Sistem Pembayaran

User membuat order melalui bot

Bot mencatat order

Sistem membuat invoice

User memilih metode pembayaran (QRIS / XRP / XNO)

Sistem memonitor pembayaran

QRIS → via webhook callback atau manual input

XRP → cek memo/tag + hash pembayaran

XNO → monitor hash transaksi

Order otomatis berubah menjadi Paid

Sistem mengirim produk digital

Admin mendapatkan notifikasi real-time

User menerima file / pesan sukses

🛠️ Menjalankan Server (API + Telegram Bot)

python3 src/bot/telegram_bot.py
python3 src/payment/webhook_xrp.py
python3 src/payment/webhook_qris.py

🐳 Deployment via Docker

Build & Run
docker-compose up -d --build

Cek container
docker ps

Update container
docker-compose down
docker-compose up -d --build

🧾 API Endpoint (Webhook)

/webhook/qris → POST → Auto-verifikasi QRIS
/webhook/xrp → POST → Auto-verifikasi XRP
/webhook/xno → POST → Auto-verifikasi XNO

Semua webhook menggunakan header keamanan:
X-Signature: <WEBHOOK_SECRET>

🔐 Keamanan

Signature validation

Anti duplicate payment

Anti fake callback

Random unique order ID

Rate limit Telegram bot

📜 Lisensi

Project ini menggunakan MIT License — bebas digunakan untuk keperluan pribadi maupun komersial.

🤝 Kontribusi

Silakan buat issue atau pull request jika ingin menambahkan fitur atau memperbaiki bug.

📮 Kontak Developer

Jika Anda ingin menambahkan:

sistem lisensi EA

marketplace otomatis

bot delivery produk

gateway tambahan (USDT, BNB, SOL)

Silakan hubungi melalui Telegram / WhatsApp.
