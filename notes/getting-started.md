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
