# Getting started — detailed setup

For a faster path, see quickstart.md.

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| Python 3.11+ | |
| PostgreSQL 13+ | |
| Telegram Bot Token | from @BotFather |
| OpenAI API key | platform.openai.com |
| Public HTTPS URL | Telegram refuses localhost |

## Detailed install

```bash
cd e-upravnik
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
# edit .env with your values
createdb -U postgres e_upravnik
python scripts/init_database.py
python app/main.py
```

## Troubleshooting

### Webhook not receiving messages
- TELEGRAM_WEBHOOK_URL must be public HTTPS, not localhost
- Re-run scripts/setup_webhook.py

### DB connection refused
- Verify Postgres is running
- Check POSTGRES_HOST in .env

### Dashboard redirects to /login
- SECRET_KEY, DASHBOARD_USERNAME, DASHBOARD_PASSWORD must all be set
- SECRET_KEY must stay consistent across restarts (cookie signing)

## Security checklist (production)

- [ ] DEBUG=False
- [ ] SECRET_KEY is long and random (not the default)
- [ ] DASHBOARD_PASSWORD is not "admin"
- [ ] .env is in .gitignore (never committed)
- [ ] PostgreSQL has a strong password
- [ ] HTTPS enabled
- [ ] Database backups configured
- [ ] OpenAI API key has spend limits
