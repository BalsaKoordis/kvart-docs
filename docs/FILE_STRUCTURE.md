# File Structure

```
E-Upravnik/
│
├── app/                                  # Main application package
│   ├── main.py                           # FastAPI entry: lifespan, middleware, root + SEO routes
│   │                                     # (/, /funkcionalnosti, /cijene, /o-nama, /kontakt,
│   │                                     #  /health, /robots.txt, /sitemap.xml, /favicon.ico)
│   │
│   ├── core/
│   │   ├── config.py                     # Pydantic Settings — env vars, DB_URL builder
│   │   └── database.py                   # Async SQLAlchemy engine, async_session, init_db, close_db
│   │
│   ├── models/
│   │   └── models.py                     # ORM models + enums:
│   │                                     #   Agency, Building, User, Worker, Ticket,
│   │                                     #   ApartmentCode, ConversationMessage,
│   │                                     #   Poll, PollVote,
│   │                                     #   AgencyBilling, TenantTransaction, InstallmentPlan,
│   │                                     #   MaintenanceLog
│   │                                     #   Enums: PackageTier, UserStatus, TicketStatus,
│   │                                     #   TicketCategory, TicketPriority, WorkerSpecialty
│   │
│   ├── schemas/
│   │   └── schemas.py                    # Pydantic request/response schemas
│   │
│   ├── api/
│   │   ├── telegram_webhook.py           # POST /webhook/telegram → state_machine
│   │   ├── dashboard.py                  # /dashboard/** — auth-guarded agency routes:
│   │   │                                 #   buildings, tickets, codes, billing, debt reminders,
│   │   │                                 #   tenant analytics, installments, maintenance log
│   │   ├── admin.py                      # /admin/** — multi-tenant agency management
│   │   │                                 #   (create/edit agencies, subscriptions, billing)
│   │   └── auth.py                       # /login, /logout
│   │
│   ├── services/
│   │   ├── db_service.py                 # CRUD service classes:
│   │   │                                 #   UserService, BuildingService, TicketService,
│   │   │                                 #   WorkerService, AgencyService, etc.
│   │   ├── openai_service.py             # AI replies + ticket classification (GPT-4o family)
│   │   ├── state_machine.py              # Tenant message routing by UserStatus
│   │   ├── telegram_service.py           # sendMessage / sendDocument helpers
│   │   ├── call_service.py               # Twilio P1 emergency voice calls
│   │   ├── pdf_service.py                # Debt analytics card PDF generation
│   │   ├── reminder_service.py           # Manual + scheduled debt reminders
│   │   ├── scheduler.py                  # APScheduler — daily run at 12:00
│   │   └── prompts.py                    # System prompts (sr/me)
│   │
│   ├── templates/                        # Jinja2 + Tailwind CSS
│   │   ├── base.html                     # Dashboard shell (sidebar + header)
│   │   ├── landing.html                  # Public homepage
│   │   ├── funkcionalnosti.html          # Public: features
│   │   ├── cijene.html                   # Public: pricing
│   │   ├── o_nama.html                   # Public: about
│   │   ├── login.html
│   │   ├── dashboard.html                # Buildings overview
│   │   ├── building.html                 # Per-building tickets, codes, billing
│   │   ├── codes.html                    # Apartment code management
│   │   ├── analytics_card.html           # Tenant debt analytics
│   │   ├── flyer.html                    # Printable QR onboarding flyer
│   │   └── admin/
│   │       ├── base.html                 # Admin shell
│   │       ├── dashboard.html            # Admin overview
│   │       ├── agencies.html             # Agency list
│   │       └── agency.html               # Per-agency detail
│   │
│   └── static/
│       ├── og-image.png                  # 1200×630 social share cover
│       ├── favicon.ico                   # Multi-resolution legacy favicon
│       ├── favicon-{16,32,192,512}.png   # PNG favicons
│       ├── apple-touch-icon.png          # 180×180 iOS home-screen icon
│       ├── naslovna.svg                  # Source SVG for og-image (Koordis cover)
│       ├── profilna.svg                  # Source SVG favicon (modern browsers + brand logo)
│       ├── BingSiteAuth.xml              # Bing Webmaster verification
│       └── sitemap.xml
│
├── scripts/
│   ├── init_database.py                  # Seed sample buildings + workers
│   ├── setup_webhook.py                  # Manually register Telegram webhook
│   └── test_api.py                       # Functional tests
│
├── docs/
│   ├── ARCHITECTURE.md                   # System design, data flow
│   ├── GETTING_STARTED.md                # Detailed setup + troubleshooting
│   ├── QUICKSTART.md                     # 10-minute fast path
│   ├── PROJECT_SUMMARY.md                # Executive overview
│   └── FILE_STRUCTURE.md                 # This file
│
├── business/                             # Local-only (gitignored): plans, LoIs, izjave + .docx generators
│
├── run_bot.py                            # Local polling-mode bot runner (no webhook needed)
├── requirements.txt
├── .env.example
├── .env                                  # Local config (gitignored)
├── Procfile                              # web: uvicorn app.main:app --host 0.0.0.0 --port $PORT
├── nixpacks.toml                         # Nix-based build (Railway)
├── .python-version                       # 3.11
├── .gitignore
└── README.md
```

---

## Key files

### app/main.py
FastAPI entry point. `lifespan` initializes the database, registers the Telegram webhook, and starts the APScheduler for daily debt reminders. Adds `SessionMiddleware` and three HTTP middlewares: `redirect_old_domain`, `require_dashboard_auth`, `require_admin_auth`. Hosts SEO endpoints (`/robots.txt`, `/sitemap.xml`, `/favicon.ico`, `/BingSiteAuth.xml`) directly. Public root pages render Jinja2 templates; `/kontakt` form notifies admin via Telegram + SMTP email.

### app/core/config.py
Pydantic `Settings`. `DB_URL` priority: `DATABASE_URL_OVERRIDE` → `DATABASE_URL` (Railway) → constructed from `POSTGRES_*` vars. Rewrites `postgres://` → `postgresql+asyncpg://` for Railway compatibility.

### app/core/database.py
Async SQLAlchemy engine over `asyncpg`. Exports `async_session` context manager, `get_db` FastAPI dependency, and `init_db()` / `close_db()`.

### app/models/models.py
All ORM models. Multi-tenant via `Agency` (PackageTier: TEMELJ / KVART / GRAD). Buildings, users, tickets, workers belong to an agency. Financial models: `AgencyBilling`, `TenantTransaction`, `InstallmentPlan`. Engagement: `Poll`, `PollVote`, `BroadcastMessage` (where present), `MaintenanceLog`.

### app/api/telegram_webhook.py
Receives Telegram updates, extracts message + callback_query, delegates to `StateMachine.handle_user_message()`. Always returns 200 OK to suppress Telegram retries.

### app/api/dashboard.py
Auth-guarded `/dashboard/**` routes for agency users. Buildings overview, ticket assign/close/status, codes (with bulk + flyer generation), billing & charges, debt reminders, installment plans, tenant analytics, maintenance log entries.

### app/api/admin.py
Auth-guarded `/admin/**` routes for the platform owner. Manages agencies (create, subscription tier, extra buildings, sub-accounts, password reset, billing generation, deletion). `/admin/reset-all` for full demo reset.

### app/api/auth.py
Form-based login. Compares against `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` for the default admin account; agency users authenticate against `Agency` records. Sets `session["authenticated"]` (and `session["is_admin"]` for the platform owner).

### app/services/state_machine.py
Single public method `handle_user_message(session, telegram_id, message_text)`. Routes by `UserStatus`: unregistered → building code → apartment number → active. Active messages call `OpenAIService` for reply + classification, then create the ticket and trigger Twilio for P1.

### app/services/openai_service.py
Two OpenAI calls per active tenant message:
- `get_ai_response()` — conversational reply
- `classify_message()` — `{category, priority, scope}` JSON

System prompts loaded from `prompts.py`.

### app/services/scheduler.py
APScheduler started in `lifespan`. Runs `reminder_service.send_daily_debt_reminders()` daily at 12:00 (currently configured for testing cadence — see `project_debt_reminders.md` notes).

### app/services/pdf_service.py
Generates per-tenant debt analytics card PDFs (transactions, charges, payments) used by both manual and scheduled reminders.

### app/templates/landing.html
Public homepage. JSON-LD (Organization + SoftwareApplication + FAQPage), Open Graph, Twitter Card, full SEO. Sections: hero, social proof, problem/solution, features grid, FAQ, pricing, contact form.

---

## Import conventions

```python
from app.core.config import settings
from app.core.database import async_session, get_db
from app.models.models import Agency, Building, User, Ticket, Worker, MaintenanceLog
from app.services.db_service import UserService, BuildingService, TicketService
from app.services.openai_service import OpenAIService
```

---

## Common commands

```bash
# Webhook mode (production / staging)
python app/main.py

# Polling mode (no webhook needed, local dev)
python run_bot.py

# One-off operations
python scripts/init_database.py     # seed sample data
python scripts/setup_webhook.py     # manually re-register webhook
python scripts/test_api.py          # functional tests
```
