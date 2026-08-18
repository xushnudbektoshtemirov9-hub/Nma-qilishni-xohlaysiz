# Render Free — Webhook deployment

## 1. GitHub
Ushbu papkadagi fayllarni GitHub repositoryga joylang.

## 2. Render
Render → New → Web Service → GitHub repositoryni tanlang.

Build:
`pip install -r requirements.txt`

Start:
`uvicorn app.main:app --host 0.0.0.0 --port $PORT`

Plan:
`Free`

## 3. Environment Variables
Quyidagilarni kiriting:

- BOT_TOKEN = BotFather token
- BOT_USERNAME = username, @siz
- ADMIN_IDS = Telegram admin ID
- REFERRAL_VALUE = 0.10
- ADMIN_USERNAME = admin login
- ADMIN_PASSWORD = kuchli parol
- WEBHOOK_URL = Render servisining to‘liq HTTPS manzili, masalan:
  `https://sizga-nima-kerak.onrender.com`

`ADMIN_SESSION_SECRET` avtomatik generate qilinishi mumkin.

## 4. Admin panel
Deploydan keyin:

`https://YOUR-SERVICE.onrender.com/admin/login`

## 5. Health check

`https://YOUR-SERVICE.onrender.com/health`

`{"status":"ok"}` chiqishi kerak.

## 6. Webhook
Render service ishga tushganda bot avtomatik:

`WEBHOOK_URL + /telegram/webhook/<BOT_TOKEN>`

manziliga webhook o‘rnatadi.

Polling ishlatilmaydi. Background Worker kerak emas.

## 7. Muhim: SQLite
Render Free servisining local filesystemi doimiy database saqlash uchun ishonchli emas. MVP test uchun SQLite ishlaydi, lekin real foydalanuvchilar ko‘payishidan oldin PostgreSQLga o'ting.

Shuningdek Render free servis uxlab qolsa, webhook bot birinchi request kelganda uyg‘onishi mumkin; bu Telegram botning javobida kechikish keltirishi mumkin.

## 8. Lokal test

`.env` ichida:
`WEBHOOK_URL=` bo‘sh qoldirib turish mumkin.

Ishga tushirish:
`uvicorn app.main:app --reload`

Webhook lokalda public HTTPS bo‘lmagani uchun Telegramdan update kelmaydi. Renderga deploy qilinganda `WEBHOOK_URL` ni to‘ldiring.
