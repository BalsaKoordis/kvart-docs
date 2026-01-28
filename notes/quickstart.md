# Quickstart — draft

Goal: anyone can clone the repo and have it running locally inside 10 minutes.

## Steps (rough)

1. clone + venv + pip install
2. set up .env
3. create db
4. seed sample buildings
5. run uvicorn

## 1. Install

```bash
cd e-upravnik
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Postgres

```bash
createdb -U postgres e_upravnik
```

Set POSTGRES_* in .env so the app can connect.

## 3. Seed sample data

```bash
python scripts/init_database.py
```

Inserts 3 buildings (ZGRADA001, ZGRADA002, ZGRADA003) and a few workers.

## 4. Debug mode

```ini
DEBUG=True
```

Enables verbose logging, shows stack traces in 500 errors, exposes /config.

## Command reference

| Command | Purpose |
|---------|---------|
| `python app/main.py` | start server |
| `python scripts/init_database.py` | seed sample data |
| `python scripts/setup_webhook.py` | manually register webhook |
| `python scripts/test_api.py` | functional tests |
