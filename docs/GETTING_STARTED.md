# Getting Started

Complete setup guide for Kvart. For a faster path, see [QUICKSTART.md](QUICKSTART.md).

---

## Prerequisites

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| Python | 3.11+ | |
| PostgreSQL | 13+ | Optional locally — SQLite override available |
| Telegram Bot Token | — | Get from [@BotFather](https://t.me/botfather) |
| OpenAI API Key | — | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Public HTTPS URL | — | Required for the Telegram webhook (ngrok for local dev) |
| Twilio account | optional | Only needed for P1 emergency voice calls |

---

## Step 1 — Install dependencies

```bash
cd kvart
python -m venv venv
.\venv\Scripts\activate        # Windows
# source venv/bin/activate     # Linux/Mac
pip install -r requirements.txt
pip install -r requirements-dev.txt   # pytest tooling (optional)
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
# Local dev without Postgres:
# DATABASE_URL_OVERRIDE=sqlite+aiosqlite:///./kvart.db

# ── TELEGRAM ──────────────────────────────
TELEGRAM_BOT_TOKEN=1234567890:ABCxxxxx
TELEGRAM_BOT_USERNAME=YourBotUsername          # for QR deep links
TELEGRAM_WEBHOOK_URL=https://your-domain.com   # must be public HTTPS
TELEGRAM_WEBHOOK_PATH=/webhook/telegram
# TELEGRAM_WEBHOOK_SECRET=                     # optional — derived from token if unset

# ── OPENAI ────────────────────────────────
OPENAI_API_KEY=sk-xxxxx
OPENAI_MODEL=gpt-4o-mini             # conversational replies
OPENAI_CLASSIFIER_MODEL=gpt-4o       # ticket classification
OPENAI_TEMPERATURE=0.7

# ── SERVER ────────────────────────────────
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=False

# ── DASHBOARD AUTH ────────────────────────
SECRET_KEY=change-me-to-a-long-random-string
DASHBOARD_USERNAME=admin             # bootstrap credentials for the FIRST login only
DASHBOARD_PASSWORD=pick-something-strong

# ── LEAD NOTIFICATIONS (optional) ─────────
# ADMIN_TELEGRAM_CHAT_ID=123456789   # demo-form leads → your Telegram
# SMTP_HOST=smtp.gmail.com           # demo-form leads → email
# SMTP_USER= / SMTP_PASS=

# ── TWILIO (optional) ─────────────────────
# Required only for P1 emergency voice calls to building managers
# TWILIO_ACCOUNT_SID=ACxxxxx
# TWILIO_AUTH_TOKEN=xxxxx
# TWILIO_FROM_NUMBER=+12015551234
```

### Telegram bot setup
1. Message [@BotFather](https://t.me/botfather) on Telegram
2. `/newbot` → choose a name → choose a username
3. Copy the token into `TELEGRAM_BOT_TOKEN` and the username into `TELEGRAM_BOT_USERNAME`

### Webhook URL requirement
The webhook URL must be publicly accessible over HTTPS (not `localhost` or a private IP). For local development:
```bash
ngrok http 8000
# then set TELEGRAM_WEBHOOK_URL=https://<random>.ngrok.io
```
The app registers the webhook itself on startup — including a **secret token** that every incoming update must carry. Requests without it are rejected, so knowing the URL is not enough to spoof updates.

---

## Step 3 — Create the database

```bash
createdb -U postgres kvart
```

That's the only manual step. Tables, enum patches, backfills, and indexes are applied automatically at startup by the idempotent migration runner — there is no separate migrate command, and re-running is always safe.

---

## Step 4 — Start the server

```bash
uvicorn app.main:app --reload
```

On startup the app will:
1. Apply schema migrations (each statement isolated — one failure can't skip the rest)
2. Register the Telegram webhook with its secret token
3. Start the monthly debt-reminder scheduler

You should see:
```
🚀 Kvart Backend Starting...
Schema migrations applied
Post-create migrations applied
Telegram webhook registered (with secret): https://your-domain.com/webhook/telegram
Debt reminder scheduler started (monthly, 1st at 12:00)
```

---

## Step 5 — First login & seed data

| URL | What you see |
|-----|-------------|
| http://localhost:8000/ | Public site (audience chooser) |
| http://localhost:8000/dashboard | Manager dashboard (login required) |
| http://localhost:8000/dashboard/majstori | Majstor pool |
| http://localhost:8000/docs | Swagger API docs |

The **first-ever login** with `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` bootstraps the initial agency account (and claims any pre-existing buildings). After that, agencies are managed from the `/admin` panel by an `is_admin` account. Failed logins are rate-limited: 5 attempts per username, then a 15-minute lockout.

Seed data comes from the UI: create a building, then generate apartment codes (individually, in bulk 1–N, or by CSV/Excel import with m², phones, and starting balances).

---

## Step 6 — Test the tenant loop

1. In the dashboard, open your building → **Kodovi** → create a code for apartment 1
2. Message your bot `/start` (or scan the printable QR flyer, which deep-links the code)
3. Pick a language → enter the code → welcome message confirms activation
4. Send a problem description → the classifier assigns category + P1–P4 priority, the ticket appears in the dashboard, and the building's manager chat gets an instant alert
5. Send `/id` to the bot to get any chat's ID — paste it into a building's *Telegram ID upravnika* (or the agency's notify field in `/admin`) to route those alerts

---

## Step 7 — Run the test suite

```bash
python -m pytest
```

Covers the paths where bugs cost trust: installment splits summing exactly to the cent, tier gates/limits/prices matching the public pricing page, ledger storno (reversal restores balance, double-reversal refused), E.164 phone normalization, and agency scoping of majstor operations. Tests force a throwaway SQLite database and dummy API keys — they can never touch production services.

---

## Troubleshooting

### "Connection refused to PostgreSQL"
- Verify PostgreSQL is running and `POSTGRES_HOST` is correct
- Or bypass it locally: `DATABASE_URL_OVERRIDE=sqlite+aiosqlite:///./kvart.db`

### Telegram webhook not receiving messages
- `TELEGRAM_WEBHOOK_URL` must be public HTTPS
- Check status: `curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo`
- Re-register manually: `python scripts/setup_webhook.py`
- A `403` in your app logs means the request came **without the secret token** — that's the guard working; genuine Telegram traffic always carries it after registration

### Dashboard redirects to /login
- `SECRET_KEY` must stay consistent — changing it invalidates all sessions
- In production cookies are https-only; over plain http set `DEBUG=True` locally

### "Previše neuspješnih pokušaja" on login
- The lockout releases automatically after 15 minutes (or restart the app locally)

### OpenAI API errors
- Validate `OPENAI_API_KEY` and account credits; both `gpt-4o-mini` and `gpt-4o` must be available

### P1 calls not firing
- All three Twilio vars must be set, and the building needs `manager_phone` populated

---

## Security Checklist (before production)

- [ ] `DEBUG=False`
- [ ] `SECRET_KEY` is a long random string (startup logs a warning if it's the default)
- [ ] `DASHBOARD_PASSWORD` is strong (it bootstraps the first admin-capable account)
- [ ] `.env` is gitignored (never committed)
- [ ] PostgreSQL has a strong password
- [ ] OpenAI API key has spend limits set
- [ ] Database backups configured
- [x] Webhook secret-token verification — automatic
- [x] Login rate limiting / lockout — automatic
- [x] https-only signed session cookies — automatic when `DEBUG=False`
- [x] Multi-tenant ownership checks on every dashboard route — enforced in code

---

## Next Steps

- Customize AI system prompts: `app/services/prompts.py`
- Add majstori and route work orders from `/dashboard/majstori`
- Deploy to Railway: connect the repo, add a PostgreSQL service, set env vars, `git push`
- Read [ARCHITECTURE.md](ARCHITECTURE.md) for system design details
