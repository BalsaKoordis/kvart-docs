# Kvart by Koordis — Project Summary

> **Brand:** Kvart by Koordis | **Domain:** kvart.koordis.com | **Updated:** April 2026

---

## What Is Kvart?

Kvart is a B2B SaaS platform for residential building management agencies in Montenegro and the Balkans. It replaces the phone/WhatsApp chaos of tenant maintenance requests with an AI-powered Telegram bot that classifies, routes, and tracks every issue — while giving managers a clean web dashboard to oversee everything.

---

## Core Problem & Solution

**Problem:** Building management agencies receive dozens of ad-hoc maintenance requests per day via phone, SMS, and messaging apps. There is no unified intake, no triage, no dispatch tracking, no financial ledger, and no legal compliance record.

**Solution:**
1. Tenants report issues through Telegram (the channel they already use)
2. GPT-4o classifies the issue into legal priority tiers (P1–P4, per Montenegrin Housing Law)
3. The system creates a ticket and routes it to the right worker
4. Managers see everything in a web dashboard with overdue alerts and urgency scoring
5. P1 emergencies auto-dial the building manager via Twilio
6. Tenant finances are tracked per-apartment with full transaction ledger and installment billing

---

## Feature Summary

| Feature | Status | Tier |
|---------|--------|------|
| Telegram webhook intake (not polling) | ✅ | All |
| Multi-language bot onboarding (6 languages) | ✅ | All |
| `/LANG` command to reset language at any time | ✅ | All |
| 4-state tenant onboarding (language → building code → apartment) | ✅ | All |
| AI conversational replies (GPT-4o-mini) | ✅ | All |
| AI ticket classification P1–P4 (GPT-4o) | ✅ | All |
| Twilio P1 emergency voice calls to manager | ✅ | All |
| Manager web dashboard (building overview with urgency scoring) | ✅ | All |
| Per-building ticket management (assign/close/notify) | ✅ | All |
| Printable QR code registration flyers | ✅ | All |
| Apartment code bulk generation (e.g. 1–100) | ✅ | All |
| Maintenance scheduling + overdue alerts | ✅ | All |
| Multi-tenant agency accounts (session-based auth) | ✅ | All |
| Subscription tiers (Temelj / Kvart / Grad) | ✅ | All |
| Feature gates per tier | ✅ | All |
| Tenant debt tracking + manual debt updates | ✅ | Temelj+ |
| Debt reminders (manual button, Kvart+) | ✅ | Kvart+ |
| Automated monthly debt reminders (APScheduler) | ✅ | Kvart+ |
| Monthly billing / rent charge to tenants | ✅ | Kvart+ |
| One-time charges + installment plans | ✅ | Kvart+ |
| Payment recording per tenant | ✅ | Kvart+ |
| Tenant financial analytics card (ledger + date range) | ✅ | Kvart+ |
| Maintenance broadcast notification on completion | ✅ | Kvart+ |
| Mass text broadcast to all tenants | ✅ | Grad |
| Yes/No polls with inline keyboard + results | ✅ | Grad |
| Sub-agency accounts (GRAD parent creates children) | ✅ | Grad |
| Tier badge + building limit UI + upgrade modals | ✅ | All |
| Public landing page with SEO + pricing | ✅ | — |
| Demo/contact form (lead capture) | ✅ | — |
| Worker management (specialties, contact) | ✅ | All |
| Admin dashboard for Koordis operators | ✅ | — |
| Agency CRUD + subscription management from admin | ✅ | — |
| Monthly invoice generation + payment tracking | ✅ | — |
| Railway + Heroku deployment configs | ✅ | — |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI 0.104.1 |
| Server | Uvicorn (ASGI) |
| Database | PostgreSQL 13+ |
| ORM | SQLAlchemy 2.0 async + asyncpg 0.29.0 |
| AI | OpenAI GPT-4o-mini (chat) + GPT-4o (classification) |
| Messaging | Telegram Bot API (python-telegram-bot 20.3) |
| Emergency calls | Twilio 9.10.4 |
| Scheduler | APScheduler ≥3.10.4 (AsyncIOScheduler) |
| Templates | Jinja2 3.1.6 + Tailwind CSS |
| Sessions | Starlette SessionMiddleware (itsdangerous) |
| Python | 3.11+ |

---

## Project Files

```
app/main.py                       FastAPI entry point, lifespan (scheduler start/stop), middleware
app/core/config.py                Pydantic Settings + DB URL construction
app/core/database.py              Async engine, session factory, init_db
app/models/models.py              ORM: 13 models (see Database Models section)
app/schemas/schemas.py            Pydantic request/response schemas
app/api/telegram_webhook.py       POST /webhook/telegram handler + callback_query routing
app/api/dashboard.py              /dashboard/** routes (agency auth-guarded, ~860 lines)
app/api/auth.py                   /login + /logout
app/api/admin.py                  /admin/** routes (admin-only, full agency CRUD)
app/services/db_service.py        All CRUD services (~1450 lines)
app/services/openai_service.py    AI chat responses + classification
app/services/state_machine.py     Tenant registration state machine incl. language step (~560 lines)
app/services/telegram_service.py  Send messages / keyboards via Telegram Bot API
app/services/call_service.py      Twilio P1 emergency calls
app/services/reminder_service.py  format_debt_reminder() + send_building_reminders()
app/services/scheduler.py         APScheduler config — daily debt reminders job
app/services/prompts.py           System prompts (multi-language, ~260 lines)
app/templates/landing.html        Public homepage + pricing + SEO
app/templates/base.html           Shared nav/layout (agency dashboard) with tier badge
app/templates/login.html          Manager login form
app/templates/dashboard.html      Building overview with urgency cards + building limit
app/templates/building.html       Per-building: tickets, debt table, installment plans, polls, mass text
app/templates/codes.html          QR code management: create/delete/edit floor/debt
app/templates/flyer.html          Printable apartment registration flyer with QR deep link
app/templates/analytics_card.html Tenant financial ledger (opening balance, transactions, closing)
app/templates/admin/base.html     Shared admin layout
app/templates/admin/dashboard.html Admin overview: revenue, outstanding, agency list
app/templates/admin/agencies.html Full agency list with tier + billing summary
app/templates/admin/agency.html   Agency detail: profile, subscription, billing history, sub-accounts
app/static/                       og-image.png, BingSiteAuth.xml, sitemap.xml
scripts/init_database.py          Seed 3 sample buildings + workers
scripts/setup_webhook.py          Register Telegram webhook
scripts/test_api.py               Functional tests (full registration flow)
requirements.txt                  Python dependencies
.env.example                      All environment variables with comments
Procfile                          Railway / Heroku process
nixpacks.toml                     Nix-based build config
```

---

## Database Models

### Agency (multi-tenancy root)
```
id, name, username, hashed_password, email, billing_email
package_type: temelj | kvart | grad
is_admin: bool                       — Koordis operator flag (access to /admin)
parent_agency_id (FK, nullable)      — self-referential FK for GRAD sub-accounts
extra_buildings_allowed: int         — overage slots granted by admin
subscription_start_date, created_at
```

### Building
```
id, name, address, building_code (UNIQUE), agency_id (FK)
manager_phone, maintenance_interval_days, last_maintenance_at, created_at
```

### User (Tenant / Stanar)
```
id, telegram_id (UNIQUE), phone_number
building_id (FK), apartment_number, floor, debt (Numeric)
preferred_language: sr | en | sq | tr | de | it
pending_code (nullable)
status: unregistered | awaiting_language | awaiting_apartment_code | active
created_at, updated_at
```

### Ticket (Kvar)
```
id, user_id (FK), building_id (FK), worker_id (FK, nullable)
description, category, priority, status, complaint_count
category: electrical | plumbing | heating | general | other
priority: p1_hitno | p2_visoko | p3_srednje | p4_redovno
status:   open | in_progress | closed
created_at, updated_at
```

### Worker (Majstor)
```
id, name, specialty (electrician | plumber | general), contact_phone
telegram_id (UNIQUE, nullable), building_id (FK)
created_at, updated_at
```

### ConversationMessage
```
id, user_id (FK), role, content, created_at
— Stores per-tenant chat history for OpenAI context window (pruned at HISTORY_LIMIT)
```

### ApartmentCode
```
id, code (UNIQUE), building_id (FK), apartment_number, floor, debt, phone_number
is_used, used_by_user_id (FK, nullable), used_at, created_at
```

### Poll (Grad only)
```
id, building_id (FK), agency_id (FK), question (text), is_active, created_at
→ votes: PollVote[]
```

### PollVote (Grad only)
```
id, poll_id (FK), user_id (FK), vote: bool (True=Yes/False=No), created_at
UniqueConstraint: one vote per user per poll
```

### TenantTransaction
```
id, user_id (FK), amount (Numeric), description, reference_number, created_at
— Full financial ledger per tenant: negative = debt charge, positive = payment received
```

### InstallmentPlan
```
id, building_id (FK), agency_id (FK), description, total_amount, installment_count
installments_charged (default=1), is_complete, created_at
— Split large charges (e.g. roof repair) into monthly installments
```

### AgencyBilling
```
id, agency_id (FK), billing_period ("YYYY-MM"), package_type
building_count, included_buildings, extra_buildings
base_amount, extra_amount, total_amount
is_paid, paid_at, notes, created_at
```

### MaintenanceLog
```
id, building_id (FK), created_at (indexed)
— One row per cleaning event; counted for monthly debt reminder messages
```

---

## Subscription Tiers

| Tier | Price | Building Limit | Features |
|------|-------|---------------|----------|
| Temelj | 180 €/mj | 30 | Core ticketing, AI dispatch, QR codes, debt tracking |
| Kvart | 400 €/mj | 30 + overages | + billing, payments, installment plans, analytics, notifications, debt reminders |
| Grad | 900 €+/mj | 200 + overages | + polls, mass text, sub-agency accounts, subcontractor routing |

Overage buildings are billed per-building per month:
- Temelj: 6.00 €/building
- Kvart: 5.00 €/building
- Grad: 4.00 €/building

Feature gates are enforced at the API level via `_can(package, feature)` in `dashboard.py`:
```python
TIER_FEATURES = {
    "temelj": {"debt_management", "qr_codes"},
    "kvart":  {"debt_management", "qr_codes", "billing", "payments", "notifications"},
    "grad":   {"debt_management", "qr_codes", "billing", "payments", "notifications", "mass_text", "polls", "subcontractors"},
}
```

---

## Priority Tiers (Zakon o Stanovanju CG)

| Priority | Trigger | Required Response |
|----------|---------|------------------|
| P1 Hitno | Burst pipe, elevator stuck, flooding | Immediate + auto phone call |
| P2 Visoko | Critical shared systems | ≤ 10 days |
| P3 Srednje | Regular maintenance | 15–30 days |
| P4 Redovno | Scheduled service | Periodic |

---

## API Surface

**Public:** `GET /`, `POST /kontakt`, `GET /health`, `GET /robots.txt`, `GET /sitemap.xml`

**Auth:** `GET|POST /login`, `GET /logout`

**Telegram:** `POST /webhook/telegram`, `/webhook/telegram/setup`, `/webhook/telegram/remove`, `/webhook/telegram/health`

**Dashboard (agency auth required):**
```
GET  /dashboard
GET  /dashboard/building/{id}
POST /dashboard/buildings/new
POST /dashboard/ticket/{id}/status

GET  /dashboard/building/{id}/codes
POST /dashboard/building/{id}/codes
POST /dashboard/building/{id}/codes/{code_id}/delete
POST /dashboard/building/{id}/codes/{code_id}/floor
POST /dashboard/building/{id}/codes/save
POST /dashboard/building/{id}/codes/bulk
GET  /dashboard/building/{id}/codes/{code_id}/flyer

POST /dashboard/building/{id}/maintenance          (broadcast notification if Kvart+)
POST /dashboard/building/{id}/billing              (Kvart+)
POST /dashboard/building/{id}/user/{uid}/payment   (Kvart+)
POST /dashboard/building/{id}/charge               (Kvart+ — one-time or installment)
POST /dashboard/building/{id}/installment/{pid}/next  (Kvart+)
POST /dashboard/building/{id}/debt-reminder        (Kvart+ — manual trigger)
GET  /dashboard/building/{id}/tenant/{uid}/analytics      (Kvart+)
GET  /dashboard/building/{id}/tenant/{uid}/analytics/data (Kvart+ — JSON)

POST /dashboard/building/{id}/broadcast            (Grad only)
POST /dashboard/building/{id}/poll                 (Grad only)
POST /dashboard/building/{id}/poll/{pid}/close     (Grad only)
```

**Admin (is_admin required):**
```
GET  /admin
GET  /admin/agencies
POST /admin/agencies/new
GET  /admin/agencies/{id}
POST /admin/agencies/{id}/update
POST /admin/agencies/{id}/subscription
POST /admin/agencies/{id}/extra-buildings
POST /admin/agencies/{id}/reset-password
POST /admin/agencies/{id}/delete
POST /admin/agencies/{id}/sub-accounts/new
POST /admin/agencies/{id}/billing/generate
POST /admin/agencies/{id}/billing/{bid}/pay
POST /admin/agencies/{id}/billing/{bid}/delete
POST /admin/reset-all
```

**Dev:** `GET /docs`, `GET /redoc`, `GET /config` (DEBUG only)

---

## Automated Debt Reminders (APScheduler)

Configured in `app/services/scheduler.py`:
- **Current:** Daily at 12:00 UTC (for testing)
- **Production:** Change to `day=1, hour=12, minute=0` for monthly on the 1st

Each reminder message contains:
- Tenant's current debt or credit balance
- Closed tickets this month (max 5, with category labels)
- Number of cleaning/maintenance events this month
- Translated to tenant's preferred language (sr/en/sq/tr/de/it)

---

## Performance

- ~1–2 s message-to-reply (including OpenAI call)
- 20 pooled DB connections (asyncpg)
- 100+ concurrent users
- Stateless — scales horizontally
