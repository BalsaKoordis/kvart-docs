# File Structure

```
kvart/
│
├── app/                                  # Main application package
│   ├── main.py                           # FastAPI entry: lifespan (migrations, webhook w/ secret,
│   │                                     # monthly scheduler), middleware stack, marketing routes,
│   │                                     # SEO endpoints (/robots.txt, /sitemap.xml), /kontakt leads
│   ├── marketing_copy.py                 # Public-site copy per audience (agency / resident), sr + en
│   ├── i18n.py                           # Language resolution (sr/en) for the public site
│   │
│   ├── core/
│   │   ├── config.py                     # Pydantic Settings — env vars, DB URL builder,
│   │   │                                 # derived Telegram webhook secret
│   │   ├── database.py                   # Async engine, session factory, idempotent per-statement
│   │   │                                 # migrations (columns, enums, backfills, unique indexes)
│   │   ├── tiers.py                      # SINGLE SOURCE OF TRUTH: tier limits/prices/feature gates
│   │   │                                 # + exact-sum installment math (split_installments)
│   │   └── phone.py                      # E.164 normalization for Viber/SMS/WhatsApp deep links
│   │
│   ├── models/
│   │   └── models.py                     # ORM models + enums:
│   │                                     #   Agency (multi-tenant root, sub-accounts, notify chat),
│   │                                     #   Building, User, Worker (agency-level majstor pool),
│   │                                     #   Ticket (closed_at), ApartmentCode, ConversationMessage,
│   │                                     #   Poll, PollVote, AgencyBilling (unique per period),
│   │                                     #   TenantTransaction (tx_type, reverses_tx_id, building_id),
│   │                                     #   InstallmentPlan, MaintenanceLog
│   │
│   ├── api/
│   │   ├── telegram_webhook.py           # POST /webhook/telegram — secret-token verified,
│   │   │                                 # background processing, poll-vote callbacks
│   │   ├── dashboard.py                  # /dashboard/** — agency-scoped: buildings, tickets
│   │   │                                 # (status/assign), codes (+CSV import), billing, charges,
│   │   │                                 # payments, storno, reminders, analytics, polls, broadcast
│   │   ├── workers.py                    # /dashboard/majstori — majstor pool CRUD + deep-link
│   │   │                                 # dispatch page (Viber/SMS/WhatsApp)
│   │   ├── admin.py                      # /admin/** — agency CRUD, subscriptions, invoicing
│   │   └── auth.py                       # /login (rate-limited, lockout), /logout
│   │
│   ├── services/
│   │   ├── db_service.py                 # CRUD service classes: Agency, User, Building, Ticket,
│   │   │                                 # Worker, ApartmentCode, Message, Poll, Billing,
│   │   │                                 # Transaction (ledger + storno), InstallmentPlan, …
│   │   ├── openai_service.py             # AsyncOpenAI: classify (GPT-4o JSON), reply (GPT-4o-mini),
│   │   │                                 # translate, notification polish
│   │   ├── state_machine.py              # Tenant flow: language → one-time apartment code → active;
│   │   │                                 # /LANG, /id commands; ticket creation + manager alerts
│   │   ├── notify_service.py             # Manager Telegram alerts for new tickets
│   │   │                                 # (building override → agency fallback)
│   │   ├── telegram_service.py           # sendMessage / editMessageText / sendDocument via httpx
│   │   ├── call_service.py               # Twilio P1 emergency calls (3 attempts, status polling)
│   │   ├── pdf_service.py                # Tenant ledger PDF (Analitička kartica, ReportLab)
│   │   ├── reminder_service.py           # Debt reminder composition + dispatch with PDF
│   │   ├── scheduler.py                  # APScheduler — monthly reminders (1st, 12:00)
│   │   └── prompts.py                    # System prompts (multi-language)
│   │
│   ├── templates/                        # Jinja2 + Tailwind CSS
│   │   ├── marketing/                    # Public site, audience-aware (agency / resident)
│   │   │   ├── intro.html                # Homepage: brand entrance + audience chooser
│   │   │   ├── landing.html              # /agencije and /stanari (one template, copy per audience)
│   │   │   ├── base.html, _head.html     # Shared marketing layout + SEO <head>
│   │   │   └── funkcionalnosti.html, cijene.html, o_nama.html
│   │   ├── base.html                     # Dashboard shell (sidebar, tier badge, mobile nav)
│   │   ├── login.html
│   │   ├── dashboard.html                # Portfolio overview, urgency-sorted
│   │   ├── building.html                 # Tickets, tenants + balances, billing modals,
│   │   │                                 # work-order modal, polls, installment plans
│   │   ├── majstori.html                 # Majstor pool + compose-and-dispatch UI
│   │   ├── codes.html                    # Apartment code management (bulk, CSV import)
│   │   ├── analytics_card.html           # Tenant ledger: chart, running balance, storno, PDF export
│   │   ├── flyer.html                    # Printable per-apartment QR onboarding flyer
│   │   └── admin/                        # Admin panel (overview, agency list, agency detail)
│   │
│   └── static/
│       ├── css/tokens.css                # Design tokens (two surface palettes)
│       ├── og-image.png, favicons, brand SVGs
│       └── BingSiteAuth.xml, sitemap.xml
│
├── tests/                                # pytest + pytest-asyncio
│   ├── conftest.py                       # Forces throwaway SQLite + dummy keys — tests can never
│   │                                     # touch production services
│   ├── test_tiers.py                     # Installment splits sum exactly; gates/limits/prices
│   │                                     # match the public pricing page
│   ├── test_ledger.py                    # Storno restores ledger + balance; double-reversal refused
│   └── test_workers.py                   # E.164 normalization; agency scoping; majstor deletion
│                                         # detaches (never deletes) tickets
│
├── scripts/
│   ├── setup_webhook.py                  # Manually (re)register Telegram webhook with secret
│   └── seed_cortex_demo.py               # Demo-environment seeder
│
├── docs/                                 # This documentation set
│
├── requirements.txt                      # Runtime dependencies
├── requirements-dev.txt                  # pytest tooling (not installed in production)
├── pytest.ini
├── .env.example                          # All environment variables, commented
├── Procfile                              # web: uvicorn app.main:app --host 0.0.0.0 --port $PORT
├── nixpacks.toml                         # Nix-based build (Railway)
├── .python-version                       # 3.11
└── README.md
```

---

## Key files

### app/main.py
FastAPI entry point. `lifespan` applies migrations, registers the Telegram webhook **with a secret token**, and starts the monthly APScheduler job. Middleware stack: `SessionMiddleware` (signed, https-only) → domain redirect → dashboard auth guard (which also re-resolves the agency's tier from the DB on every request, so admin-side tier changes apply without re-login) → admin guard → request logging.

### app/core/tiers.py
The one place tier truth lives: building limits (25/60/150), monthly prices (180/400/900 €), overage prices (7/6/5 €), cumulative feature sets, and `split_installments()` — the exact-sum installment math used by the billing routes. Dashboard, admin, and billing all import from here; tests assert the values match the public pricing page.

### app/core/database.py
Async SQLAlchemy engine over asyncpg. `init_db()` runs idempotent migrations **one statement at a time** (each in its own try/except), covering column additions, PostgreSQL enum value patches, data backfills, and unique indexes — so a single failed statement is logged and skipped instead of silently aborting the rest.

### app/api/dashboard.py
Agency-scoped routes. Every route that takes an ID resolves it through an ownership-filtered query (tickets join through Building; tenants are verified against their building; forged form IDs are filtered at the service layer). Money routes write both the append-only ledger (typed transactions) and the cached balance; the storno route creates compensating reversal entries.

### app/api/workers.py + app/services/notify_service.py
The majstori module. Agency-level pool with E.164-normalized phones; the dispatch UI composes work orders and sends them via deep links (SMS/WhatsApp pre-fill text; Viber can't, so the order is copied to the clipboard before the chat opens). `notify_service` pushes new-ticket alerts to the building's manager chat, falling back to the agency-level chat.

### app/services/state_machine.py
Single public entry `handle_user_message()`. Routes by `UserStatus`: language selection (inline keyboard, 6 languages) → one-time apartment code (QR deep-link payloads auto-process after language pick) → active. Active messages run the classifier-first AI pipeline, create tickets, alert the manager, and trigger Twilio for P1.

### app/services/openai_service.py
All LLM calls through **AsyncOpenAI** (a synchronous client would stall the entire event loop for the duration of each call). Four capabilities: JSON classification (GPT-4o), conversational replies (GPT-4o-mini), message translation for broadcasts, and notification polishing — batched one call per language group.

---

## Import conventions

```python
from app.core.config import settings
from app.core.tiers import can, split_installments, TIER_BUILDING_LIMITS
from app.core.database import async_session, get_db
from app.models.models import Agency, Building, User, Ticket, Worker
from app.services.db_service import UserService, TicketService, TransactionService
```

---

## Common commands

```bash
# Run the server (local)
uvicorn app.main:app --reload

# Test suite (throwaway SQLite — never touches production)
python -m pytest

# Manually re-register the Telegram webhook (startup does this automatically)
python scripts/setup_webhook.py
```
