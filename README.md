# Sizga nima kerak? — MVP

Telegram bot + web admin panel.

## Stack
- Python 3.11+
- aiogram 3
- FastAPI
- SQLAlchemy async
- SQLite (MVP)
- Jinja-like HTML generated directly in FastAPI

## 1. O‘rnatish

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Android:
source .venv/bin/activate

pip install -r requirements.txt
```

## 2. Environment

`.env.example` faylidan `.env` yarating:

```env
BOT_TOKEN=...
BOT_USERNAME=...
DATABASE_URL=sqlite+aiosqlite:///./data/bot.db
ADMIN_IDS=123456789
REFERRAL_VALUE=0.10
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change_me
ADMIN_SESSION_SECRET=change_this_to_a_long_random_string
```

## 3. Botni ishga tushirish

```bash
python run_bot.py
```

## 4. Admin panel

Alohida terminal:

```bash
python run_admin.py
```

Brauzerda:

`http://127.0.0.1:8000/login`

`.env` dagi admin username/password bilan kiring.

## 5. Telegram kanal majburiy obunasi

Bot ishlayotgan akkaunt kanalga admin bo‘lishi kerak. Admin paneldan:
- Telegram chat ID (`-100...`)
- username
- title
- invite link

kiriting.

## 6. Kontent

Admin panel:
`Content -> Add content`

MVP hozir text/image/video/pdf/link formatlarini qo‘llaydi.
Media uchun Telegram `file_id` ishlatish mumkin.

## Muhim

Bu starter MVP. Production uchun HTTPS, reverse proxy, PostgreSQL, CSRF, audit log, background worker, pagination/search UI va to‘liq RBAC kabi qatlamlarni qo‘shish tavsiya qilinadi.
