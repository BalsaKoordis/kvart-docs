# Quick Start

Get Kvart running locally in under 10 minutes.

## 1. Prerequisites

```bash
python --version    # 3.11+
psql --version      # PostgreSQL client
```

You also need: Telegram bot token, OpenAI API key, public HTTPS URL for webhook.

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

TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN
TELEGRAM_WEBHOOK_URL=https://your-domain.com

OPENAI_API_KEY=YOUR_OPENAI_KEY

SECRET_KEY=change-me-to-something-long-and-random
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=admin
```

## 4. Database

```bash
createdb -U postgres kvart
python scripts/init_database.py
```

## 5. Start

```bash
python app/main.py
```

## 6. Open

| URL | Purpose |
|-----|---------|
| http://localhost:8000/ | Landing page |
| http://localhost:8000/dashboard | Manager dashboard |
| http://localhost:8000/docs | API docs |
| http://localhost:8000/health | Health check |

Log in at `/dashboard` with your `DASHBOARD_USERNAME` and `DASHBOARD_PASSWORD`.

## 7. Test the bot

Message your Telegram bot:
1. Enter `ZGRADA001` as building code
2. Enter an apartment number (e.g. `12`)
3. Send any problem description — AI classifies it and creates a ticket

Check `/dashboard` to see the ticket.

## Sample building codes (after init_database.py)

| Code | Building |
|------|---------|
| `ZGRADA001` | Zgrada A – Centar |
| `ZGRADA002` | Zgrada B – Novi grad |
| `ZGRADA003` | Zgrada C – Vendome |

## Quick command reference

| Command | Purpose |
|---------|---------|
| `python app/main.py` | Start the server |
| `python scripts/init_database.py` | Seed / reset sample data |
| `python scripts/setup_webhook.py` | Manually register Telegram webhook |
| `python scripts/test_api.py` | Run functional tests |

## Debug mode

```ini
# In .env
DEBUG=True
```

Enables verbose logging, stack traces in 500 errors, and the `/config` endpoint.

---

For full details see [README.md](../README.md) and [GETTING_STARTED.md](GETTING_STARTED.md).
