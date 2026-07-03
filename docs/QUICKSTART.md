# Quick Start

Get Kvart running locally in under 10 minutes.

## 1. Prerequisites

```bash
python --version    # 3.11+
psql --version      # PostgreSQL client (or skip — SQLite override below)
```

You also need: Telegram bot token, OpenAI API key, and a public HTTPS URL for the webhook (ngrok works for local testing).

## 2. Install

```bash
cd kvart
python -m venv venv
.\venv\Scripts\activate          # Windows
# source venv/bin/activate       # Linux/Mac
pip install -r requirements.txt
```

## 3. Configure

```bash
copy .env.example .env
```

Minimum `.env`:
```ini
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_HOST=localhost
POSTGRES_DB=kvart
# or skip Postgres entirely for local dev:
# DATABASE_URL_OVERRIDE=sqlite+aiosqlite:///./kvart.db

TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN
TELEGRAM_BOT_USERNAME=YourBotUsername
TELEGRAM_WEBHOOK_URL=https://your-domain.com

OPENAI_API_KEY=YOUR_OPENAI_KEY

SECRET_KEY=change-me-to-something-long-and-random
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=pick-something-strong
```

## 4. Database

```bash
createdb -U postgres kvart      # skip if using the SQLite override
```

Tables and migrations apply themselves on first startup — there is no separate migration step.

## 5. Start

```bash
uvicorn app.main:app --reload
```

Startup registers the Telegram webhook automatically (with a secret token) when `TELEGRAM_WEBHOOK_URL` is a public host.

## 6. Open

| URL | Purpose |
|-----|---------|
| http://localhost:8000/ | Public site (audience chooser) |
| http://localhost:8000/dashboard | Manager dashboard |
| http://localhost:8000/dashboard/majstori | Majstor pool + dispatch |
| http://localhost:8000/docs | API docs |
| http://localhost:8000/health | Health check |

First-ever login with `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` bootstraps the initial agency account.

## 7. Test the full loop

1. In the dashboard: create a building, then open **Kodovi** and generate an apartment code
2. Message your bot `/start` → pick a language → enter the code → you're an active tenant
3. Send a problem description ("curi cijev u kupatilu") → the AI classifies it and a ticket appears on the building page
4. Send `/id` to the bot, paste the ID into the building's *Telegram ID upravnika* field → the next report pings you on Telegram instantly

## 8. Run the tests

```bash
pip install -r requirements-dev.txt
python -m pytest
```

The suite runs against a throwaway SQLite database — it can never touch production data.

## Debug mode

```ini
# In .env
DEBUG=True
```

Enables verbose logging and stack traces in 500 responses. Session cookies drop the https-only flag so local http logins work.

---

For full details see [README.md](../README.md) and [GETTING_STARTED.md](GETTING_STARTED.md).
