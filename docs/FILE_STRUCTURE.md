# File Structure

```
Kvart/
│
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   └── database.py
│   ├── models/
│   │   └── models.py
│   ├── schemas/
│   │   └── schemas.py
│   ├── api/
│   │   ├── telegram_webhook.py
│   │   ├── dashboard.py
│   │   ├── admin.py
│   │   └── auth.py
│   ├── services/
│   │   ├── db_service.py
│   │   ├── openai_service.py
│   │   ├── state_machine.py
│   │   ├── telegram_service.py
│   │   ├── call_service.py
│   │   └── prompts.py
│   ├── templates/
│   │   ├── base.html
│   │   ├── landing.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   ├── building.html
│   │   ├── codes.html
│   │   ├── flyer.html
│   │   └── admin/
│   └── static/
│
├── scripts/
│   ├── init_database.py
│   ├── setup_webhook.py
│   └── test_api.py
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── GETTING_STARTED.md
│   ├── QUICKSTART.md
│   ├── PROJECT_SUMMARY.md
│   └── FILE_STRUCTURE.md
│
├── run_bot.py
├── requirements.txt
├── .env.example
├── Procfile
├── nixpacks.toml
└── README.md
```
