# Getting Started

Complete setup guide for Kvart. For a faster path, see [QUICKSTART.md](QUICKSTART.md).

---

## Prerequisites

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| Python | 3.11+ | |
| PostgreSQL | 13+ | Must be running and accessible |
| Telegram Bot Token | — | Get from [@BotFather](https://t.me/botfather) |
| OpenAI API Key | — | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Public HTTPS URL | — | Required for Telegram webhook (not localhost) |
| Twilio account | optional | Only needed for P1 emergency voice calls |

---

## Step 1 — Install dependencies

```bash
cd kvart
python -m venv venv
.\venv\Scripts\activate        # Windows
# source venv/bin/activate     # Linux/Mac
pip install -r requirements.txt
```

---

## Step 2 — Configure environment

```bash
copy .env.example .env
```

Edit `.env` with your actual values:

```ini
# ── DATABASE ──────────────────────────────
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=kvart

# ── TELEGRAM ──────────────────────────────
TELEGRAM_BOT_TOKEN=1234567890:ABCxxxxx
TELEGRAM_WEBHOOK_URL=https://your-domain.com   # must be public HTTPS
TELEGRAM_WEBHOOK_PATH=/webhook/telegram

# ── OPENAI ────────────────────────────────
OPENAI_API_KEY=sk-xxxxx
OPENAI_MODEL=gpt-4o-mini        # conversational replies
OPENAI_TEMPERATURE=0.7

# ── SERVER ────────────────────────────────
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=False

# ── DASHBOARD AUTH ────────────────────────
SECRET_KEY=change-me-to-a-long-random-string
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=admin

# ── TWILIO (optional) ─────────────────────
# Required only for P1 emergency voice calls to building managers
# TWILIO_ACCOUNT_SID=ACxxxxx
# TWILIO_AUTH_TOKEN=xxxxx
# TWILIO_FROM_NUMBER=+12015551234
# TWILIO_VOICE_MESSAGE_URL=https://example.com/message.mp3
```

### Telegram bot setup
1. Message [@BotFather](https://t.me/botfather) on Telegram
2. `/newbot` → choose a name → choose a username
3. Copy the token into `TELEGRAM_BOT_TOKEN`

### Webhook URL requirement
The webhook URL must be:
- Publicly accessible from the internet
- HTTPS (not HTTP)
- Not `localhost` or a private IP

For local development, use a tunnel tool like ngrok:
```bash
ngrok http 8000
# then set TELEGRAM_WEBHOOK_URL=https://<random>.ngrok.io
```

---

## Step 3 — Create the database

```bash
createdb -U postgres kvart
```

Or with a full connection string:
```bash
psql -U postgres -c "CREATE DATABASE kvart;"
```

---

## Step 4 — Seed sample data

```bash
python scripts/init_database.py
```

Creates:
- 3 sample buildings with codes `ZGRADA001`, `ZGRADA002`, `ZGRADA003`
- Workers assigned to each building

---

## Step 5 — Start the server

```bash
python app/main.py
```

On startup the app will:
1. Initialize all database tables (if they don't exist)
2. Auto-register the Telegram webhook (if `TELEGRAM_WEBHOOK_URL` is not localhost)

You should see:
```
🚀 Kvart Backend Starting...
Database initialized successfully
Telegram webhook registered: https://your-domain.com/webhook/telegram
Application started successfully
🌐 API running on 0.0.0.0:8000
```

---

## Step 6 — Access the app

| URL | What you see |
|-----|-------------|
| http://localhost:8000/ | Public landing page |
| http://localhost:8000/dashboard | Manager dashboard (login required) |
| http://localhost:8000/docs | Swagger API docs |
| http://localhost:8000/health | Health check JSON |

Log into the dashboard with `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` from `.env`.

---

## Step 7 — Test the bot

Send a message to your Telegram bot:
1. `/start` → bot asks for building code
2. Enter `ZGRADA001` → bot asks for apartment number
3. Enter `42` → you're registered as tenant in apartment 42
4. Send any message describing a problem → AI classifies and creates a ticket

Check the dashboard at `/dashboard` to see the ticket appear.

---

## Step 8 — Run the test suite

```bash
python scripts/test_api.py
```

This simulates the full tenant registration flow and verifies all service layers.

---

## Common Operations

### View users in the database
```python
import asyncio
from app.core.database import async_session
from app.models.models import User
from sqlalchemy import select

async def main():
    async with async_session() as session:
        result = await session.execute(select(User))
        for user in result.scalars():
            print(f"{user.id}: telegram={user.telegram_id} apt={user.apartment_number} status={user.status}")

asyncio.run(main())
```

### Reset a stuck tenant registration
```python
import asyncio
from app.core.database import async_session
from app.services.db_service import UserService
from app.models.models import UserStatus

async def main():
    async with async_session() as session:
        user = await UserService.update_user_status(
            session, user_id=1, status=UserStatus.unregistered
        )

asyncio.run(main())
```

### Drop and recreate all tables
```bash
python -c "
import asyncio
from app.core.database import engine
from app.models.models import Base
from sqlalchemy import text

async def reset():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
        await conn.run_sync(Base.metadata.create_all)

asyncio.run(reset())
"
python scripts/init_database.py
```

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Python | 3.11 | 3.11+ |
| PostgreSQL | 13 | 15+ |
| RAM | 512 MB | 2 GB |
| Storage | 100 MB | 500 MB |

---

## Troubleshooting

### "Connection refused to PostgreSQL"
- Verify PostgreSQL is running
- Check `POSTGRES_HOST` in `.env` (default: `localhost`)
- Ensure the database exists: `createdb -U postgres kvart`

### "Telegram webhook not receiving messages"
- `TELEGRAM_WEBHOOK_URL` must be public HTTPS
- Re-register: `python scripts/setup_webhook.py`
- Check status: `curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo`

### Dashboard redirects to /login
- Ensure `SECRET_KEY`, `DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD` are set in `.env`
- `SECRET_KEY` must stay consistent — changing it invalidates all existing sessions

### OpenAI API errors
- Validate `OPENAI_API_KEY` and check account credits
- Ensure `gpt-4o-mini` is available in your account tier

### P1 calls not firing
- Twilio env vars (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`) must all be set
- Building must have `manager_phone` populated in the database

---

## Security Checklist (before production)

- [ ] `DEBUG=False`
- [ ] `SECRET_KEY` is a long, random string (not the default)
- [ ] `DASHBOARD_PASSWORD` is not `admin`
- [ ] `.env` is in `.gitignore` (never committed)
- [ ] PostgreSQL has a strong password
- [ ] HTTPS enabled for webhook URL
- [ ] Database backups configured
- [ ] OpenAI API key has spend limits set

---

## Next Steps

- Customize AI system prompts: [app/services/prompts.py](app/services/prompts.py)
- Add buildings and workers via the dashboard or directly in the DB
- Deploy to Railway or Heroku — see README.md for deployment instructions
- Check ARCHITECTURE.md for system design details

<!-- apr14: QR flyer + debt tracking notes wired up in dashboard -->
