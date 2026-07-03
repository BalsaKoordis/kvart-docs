# Kvart by Koordis — Project Summary

> **Brand:** Kvart by Koordis | **Domain:** kvart.koordis.com | **Updated:** July 2026 (Kvart 2.0)

---

## What Is Kvart?

Kvart is a SaaS platform for residential building management in Montenegro and the Balkans. It serves two audiences: management **agencies** (B2B) and **self-managed buildings** run by their elected assembly (B2C). It replaces the phone/Viber-group chaos of tenant maintenance requests with an AI-powered Telegram bot that classifies, routes, and tracks every issue — while giving managers a clean web dashboard for oversight, tenant billing, and work-order dispatch.

---

## Core Problem & Solution

**Problem:** Building managers receive dozens of ad-hoc maintenance requests per day via phone, SMS, and messaging apps. There is no unified intake, no triage, no dispatch tracking, no financial ledger, and no legal compliance record.

**Solution:**
1. Tenants report issues through Telegram (no app install — QR scan onboarding), in any of 6 languages
2. GPT-4o classifies the issue into legal priority tiers (P1–P4, per Montenegrin Housing Law), detects duplicates, and separates common-area issues from private ones
3. The system creates a ticket and instantly alerts the responsible manager on Telegram
4. Managers dispatch work orders to their majstor pool via Viber/SMS/WhatsApp deep links and track assignment
5. P1 emergencies auto-dial the building manager via Twilio with retries
6. Tenant finances are tracked in an append-only ledger with typed transactions, reversible storno entries, exact-sum installment plans, and PDF statements

---

## Feature Summary

| Feature | Status | Tier |
|---------|--------|------|
| Telegram webhook intake with secret-token verification | ✅ | All |
| Multi-language bot onboarding (sr / en / sq / tr / ru / de) | ✅ | All |
| `/LANG` command to reset language, `/id` to fetch chat ID | ✅ | All |
| QR deep-link onboarding (language → one-time apartment code) | ✅ | All |
| AI conversational replies (GPT-4o-mini, AsyncOpenAI) | ✅ | All |
| AI ticket classification P1–P4 + duplicate detection (GPT-4o) | ✅ | All |
| Instant manager Telegram alerts on new tickets | ✅ | All |
| Twilio P1 emergency voice calls with retry logic | ✅ | All |
| Manager web dashboard (building overview with urgency scoring) | ✅ | All |
| Per-building ticket management (status, close-with-notification) | ✅ | All |
| Majstor pool per agency (specialties, E.164 phone normalization) | ✅ | All |
| Work-order dispatch via Viber / SMS / WhatsApp deep links | ✅ | All |
| Ticket assignment tracking (majstor on ticket, open → in progress) | ✅ | All |
| Printable QR code registration flyers | ✅ | All |
| Apartment code bulk generation + CSV/Excel import (m², phones, debt) | ✅ | All |
| Maintenance scheduling + overdue alerts + maintenance log | ✅ | All |
| Multi-tenant agency accounts with per-request tier refresh | ✅ | All |
| Login rate limiting (lockout after repeated failures) | ✅ | All |
| Monthly billing / charges to all tenants | ✅ | Kvart+ |
| One-time charges + exact-sum installment plans | ✅ | Kvart+ |
| Payment recording per tenant (reference numbers) | ✅ | Kvart+ |
| Storno — reversible ledger entries via compensating transactions | ✅ | Kvart+ |
| Tenant financial analytics card (ledger + chart + PDF export) | ✅ | Kvart+ |
| Scheduled monthly debt reminders with PDF statements (APScheduler) | ✅ | Kvart+ |
| Maintenance broadcast notification on completion (per-language batched) | ✅ | Kvart+ |
| Mass text broadcast to all tenants (auto-translated) | ✅ | Kvart+ |
| Yes/No polls with double-confirmation + live results | ✅ | Grad |
| Sub-agency accounts (GRAD parent creates children, family billing) | ✅ | Grad |
| Tier badge + building limit UI + upgrade modals | ✅ | All |
| Audience-aware public site (agency / resident) with SEO + i18n | ✅ | — |
| Demo/contact form (lead capture → Telegram + email alert) | ✅ | — |
| Admin panel: agency CRUD, subscriptions, invoicing (unique per period) | ✅ | — |
| pytest suite: money math, tier gates, ledger storno, phone normalization | ✅ | — |
| Railway deployment with self-applying idempotent migrations | ✅ | — |
| Viber bot channel | 🔜 planned | — |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI |
| Server | Uvicorn (ASGI) |
| Database | PostgreSQL 13+ |
| ORM | SQLAlchemy 2.0 async + asyncpg |
| AI | OpenAI GPT-4o (classification) + GPT-4o-mini (chat) via AsyncOpenAI |
| Messaging | Telegram Bot API over httpx (webhook mode) |
| Emergency calls | Twilio |
| Scheduler | APScheduler (AsyncIOScheduler, monthly cron) |
| PDF | ReportLab |
| Templates | Jinja2 + Tailwind CSS |
| Sessions | Starlette SessionMiddleware (signed, https-only) |
| Tests | pytest + pytest-asyncio |
| Python | 3.11+ |

---

## Project Files

```
app/main.py                       FastAPI entry: lifespan (webhook + scheduler), middleware, marketing routes, SEO
app/marketing_copy.py             Public-site copy per audience (agency / resident), sr + en
app/i18n.py                       Language resolution (sr/en) for the public site
app/core/config.py                Pydantic Settings, DB URL builder, derived webhook secret
app/core/database.py              Async engine, session factory, idempotent per-statement migrations
app/core/tiers.py                 Single source of truth: tier limits, prices, feature gates, installment math
app/core/phone.py                 E.164 phone normalization for Viber/SMS/WhatsApp deep links
app/models/models.py              ORM: 13 models + 6 enums (see Database Models)
app/api/telegram_webhook.py       POST /webhook/telegram (secret-token verified) + callback routing
app/api/dashboard.py              /dashboard/** — agency-scoped: tickets, codes, billing, storno, analytics
app/api/workers.py                /dashboard/majstori — majstor pool + deep-link dispatch
app/api/auth.py                   /login + /logout with rate limiting / lockout
app/api/admin.py                  /admin/** — agency CRUD, subscriptions, invoicing
app/services/db_service.py        CRUD service classes (Agency, User, Building, Ticket, Worker,
                                  ApartmentCode, Poll, Transaction, InstallmentPlan, Billing…)
app/services/openai_service.py    AsyncOpenAI: replies, classification, translation, notification polish
app/services/state_machine.py     Tenant conversation flow (language → apartment code → active)
app/services/notify_service.py    Manager Telegram alerts for new tickets
app/services/telegram_service.py  Telegram send/edit/document helpers
app/services/call_service.py      Twilio P1 emergency calls (retry + status polling)
app/services/pdf_service.py       Tenant ledger PDF (Analitička kartica)
app/services/reminder_service.py  Debt reminder composition + dispatch with PDF attachment
app/services/scheduler.py         APScheduler — monthly debt reminders (1st, 12:00)
app/services/prompts.py           System prompts (multi-language)
app/templates/marketing/          Audience-aware public site (intro, landing, cijene, funkcionalnosti, o-nama)
app/templates/…                   Dashboard: dashboard, building, majstori, codes, analytics_card, flyer, admin/
tests/                            pytest: installment math, tier gates, ledger storno, phone normalization,
                                  worker scoping (SQLite integration fixtures)
requirements.txt / requirements-dev.txt
Procfile / nixpacks.toml          Railway deployment
```

---

## Database Models

### Agency (multi-tenancy root)
```
id, name, username, hashed_password (PBKDF2), email, billing_email
notify_telegram_id                   — chat that receives new-ticket alerts
package_type: temelj | kvart | grad
is_admin: bool                       — platform-operator flag (access to /admin)
parent_agency_id (FK, nullable)      — self-referential FK for GRAD sub-accounts
extra_buildings_allowed: int         — overage slots granted by admin
subscription_start_date, created_at
```

### Building
```
id, name, address, building_code (UNIQUE), agency_id (FK)
manager_phone                        — Twilio P1 call target
manager_telegram_id                  — per-building ticket alert override
maintenance_interval_days, last_maintenance_at, created_at
```

### User (Tenant / Stanar)
```
id, telegram_id (UNIQUE), phone_number
building_id (FK), apartment_number, floor, debt (Numeric)
preferred_language: sr | en | sq | tr | ru | de
pending_code (nullable)              — QR deep-link payload awaiting language selection
status: unregistered | awaiting_language | awaiting_apartment_code | active
created_at, updated_at
```

### Ticket (Kvar)
```
id, user_id (FK), building_id (FK), worker_id (FK, nullable)
description, category, priority, status, complaint_count
closed_at                            — stamped on close (monthly reports don't drift)
category: electrical | plumbing | heating | general | other
priority: p1_hitno | p2_visoko | p3_srednje | p4_redovno
status:   open | in_progress | closed
created_at, updated_at
```

### Worker (Majstor)
```
id, agency_id (FK)                   — agency-level pool, shared across buildings
building_id (FK, nullable), telegram_id (UNIQUE, nullable)
name, specialty (electrician | plumber | heating | general | other)
contact_phone                        — normalized to E.164 for deep links
created_at, updated_at
— Deleting a majstor detaches their tickets (worker_id → NULL), never deletes them
```

### TenantTransaction (append-only ledger)
```
id, user_id (FK), building_id (FK)   — history survives tenant moves
amount (Numeric)                     — negative = charge, positive = payment
tx_type: charge | payment | adjustment | reversal
reverses_tx_id (FK, nullable)        — storno entries point at the voided transaction
description, reference_number, created_at
```

### InstallmentPlan
```
id, building_id (FK), agency_id (FK), description, total_amount, installment_count
installments_charged, is_complete, created_at
— Splits sum exactly: equal installments, last one absorbs the rounding remainder
```

### AgencyBilling
```
id, agency_id (FK), billing_period ("YYYY-MM")   — UNIQUE (agency, period)
package_type, building_count, included_buildings, extra_buildings
base_amount, extra_amount, total_amount, is_paid, paid_at, notes, created_at
```

### ApartmentCode
```
id, code (UNIQUE), building_id (FK), apartment_number, floor, debt, phone_number
area_m2, garage_m2, storage_m2       — per-m² billing / CSV import
is_used, used_by_user_id (FK), used_at, created_at
— Partial unique index: one unused code per apartment per building
```

### Poll / PollVote (Grad)
```
Poll:     id, building_id (FK), agency_id (FK), question, is_active, created_at
PollVote: id, poll_id (FK), user_id (FK), vote: bool, created_at
          UniqueConstraint: one vote per user per poll; votes restricted to own building
```

### ConversationMessage / MaintenanceLog
```
ConversationMessage: per-tenant chat history for the LLM context window (pruned)
MaintenanceLog:      one row per cleaning event; counted into monthly reminders
```

---

## Subscription Tiers

Limits, prices, and feature gates live in **one module** (`app/core/tiers.py`) shared by the dashboard, admin panel, and billing engine — and asserted by tests to match the public pricing page.

| Tier | Price | Building Limit | Features |
|------|-------|---------------|----------|
| Temelj | 180 €/mo | 25 | Core ticketing, AI dispatch, QR codes, majstor pool |
| Kvart | 400 €/mo | 60 | + billing, payments, installments, storno, analytics, reminders, broadcast |
| Grad | 900 €/mo | 150 | + polls, sub-agency accounts, subcontractor routing |

Overage buildings are billed per-building per month: Temelj 7 €, Kvart 6 €, Grad 5 €.

```python
TIER_FEATURES = {
    "temelj": {"qr_codes"},
    "kvart":  {"qr_codes", "billing", "payments", "notifications", "mass_text"},
    "grad":   {"qr_codes", "billing", "payments", "notifications", "mass_text",
               "polls", "subcontractors"},
}
```

Tier changes made in the admin panel apply on the agency's next request — the auth middleware re-resolves the effective package (sub-accounts inherit their parent's) on every dashboard hit, so no re-login is needed.

---

## Priority Tiers (Zakon o Stanovanju CG)

| Priority | Trigger | Required Response |
|----------|---------|------------------|
| P1 Hitno | Burst pipe, elevator stuck, flooding, gas | Immediate + auto phone call + manager alert |
| P2 Visoko | Critical shared systems | ≤ 10 days |
| P3 Srednje | Regular maintenance | 15–30 days |
| P4 Redovno | Scheduled service | Periodic |

Open tickets past their statutory deadline are flagged as overdue and raise the building's urgency score on the dashboard.

---

## API Surface

**Public:** `GET /` (audience chooser), `/agencije`, `/stanari`, `/funkcionalnosti`, `/cijene`, `/o-nama`, `POST /kontakt`, `GET /health`, `/robots.txt`, `/sitemap.xml`

**Auth:** `GET|POST /login` (rate-limited), `GET /logout`

**Telegram:** `POST /webhook/telegram` (requires `X-Telegram-Bot-Api-Secret-Token`), `GET /webhook/telegram/health`

**Dashboard (agency auth; every route ownership-scoped):**
```
GET  /dashboard
GET  /dashboard/building/{id}
POST /dashboard/buildings/new
POST /dashboard/ticket/{id}/status
POST /dashboard/ticket/{id}/assign                 (majstor → ticket, open → in_progress)

GET  /dashboard/majstori                           (pool + Viber/SMS/WhatsApp dispatch)
POST /dashboard/majstori/new
POST /dashboard/majstori/{id}/delete

GET|POST /dashboard/building/{id}/codes            (+ bulk, CSV import, template, flyer)

POST /dashboard/building/{id}/maintenance          (per-language batched notification, Kvart+)
POST /dashboard/building/{id}/billing              (Kvart+)
POST /dashboard/building/{id}/user/{uid}/payment   (Kvart+)
POST /dashboard/building/{id}/charge               (Kvart+ — one-time or installments)
POST /dashboard/building/{id}/installment/{pid}/next
POST /dashboard/building/{id}/debt-reminder        (Kvart+ — manual trigger with PDF)
POST /dashboard/building/{bid}/tenant/{uid}/transaction/{txid}/reverse   (storno)
GET  /dashboard/building/{id}/tenant/{uid}/analytics        (+ /data JSON)

POST /dashboard/building/{id}/broadcast            (Kvart+)
POST /dashboard/building/{id}/poll                 (Grad)
POST /dashboard/building/{id}/poll/{pid}/close     (Grad)
```

**Admin (is_admin required):** agency CRUD, subscription changes, extra-building grants,
password resets, sub-account creation, invoice generation (unique per period) / payment / deletion.

---

## Automated Debt Reminders (APScheduler)

Runs monthly — 1st of the month at 12:00. For every active tenant of every KVART+ agency:
- Current debt or credit balance from the ledger
- Closed tickets this month (stamped `closed_at`) and cleaning count
- Message translated to the tenant's preferred language
- PDF ledger statement (Analitička kartica) attached via Telegram

---

## Testing & Operations

- **pytest suite** on the paths where bugs cost trust: installment splits sum exactly to the cent across awkward divisions, tier gates/limits/prices match the public pricing page, storno restores both the ledger and the cached balance and refuses double-reversal, phone normalization produces valid E.164, majstor operations are agency-scoped.
- **Migrations self-apply at deploy**, each statement isolated so one failure can't half-apply a schema change. Deploy = `git push`.
- ~1–2 s message-to-reply including LLM calls; 20 pooled DB connections; stateless app (signed-cookie sessions) — scales horizontally.
