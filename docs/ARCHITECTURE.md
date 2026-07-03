# Architecture & Data Flow

## System Overview

```
                        TENANTS                         MAJSTORI
                      (Telegram)                  (Viber / SMS / WhatsApp
                           │                        via deep links)
              Telegram Bot API  HTTPS Webhook              ▲
              + X-Telegram-Bot-Api-Secret-Token            │ work orders
                           │                               │ (composed in dashboard)
                           ▼                               │
┌──────────────────────────────────────────────────────────┴───────────┐
│                          FASTAPI SERVER                              │
│                                                                      │
│  Middleware (outermost → innermost)                                  │
│  ├─ SessionMiddleware (signed cookies, https-only, SameSite=Lax)     │
│  ├─ redirect_old_domain (301 legacy domain → kvart.koordis.com)      │
│  ├─ require_dashboard_auth (guards /dashboard/* + refreshes the      │
│  │    agency's effective tier from the DB on every request)          │
│  ├─ require_admin_auth (guards /admin/*)                             │
│  └─ log_requests (debug logging)                                     │
│                                                                      │
│  Routes                                                              │
│  ├─ GET  /                    audience chooser (agency / resident)   │
│  ├─ GET  /agencije /stanari   audience-specific marketing landing    │
│  ├─ GET  /cijene /funkcionalnosti /o-nama   marketing sub-pages      │
│  ├─ POST /kontakt             lead capture → Telegram + email alert  │
│  ├─ GET  /robots.txt /sitemap.xml    SEO                             │
│  ├─ GET|POST /login           auth.py (rate-limited, lockout)        │
│  ├─ POST /webhook/telegram    telegram_webhook.py (secret verified)  │
│  ├─ GET|POST /dashboard/**    dashboard.py (agency-scoped)           │
│  ├─ GET|POST /dashboard/majstori/**  workers.py (majstor pool)       │
│  └─ GET|POST /admin/**        admin.py (is_admin only)               │
│                                                                      │
│  Services                                                            │
│  ├─ StateMachine     (tenant onboarding + message routing)           │
│  ├─ OpenAIService    (AsyncOpenAI: classify, reply, translate)       │
│  ├─ NotifyService    (manager Telegram alerts for new tickets)       │
│  ├─ TelegramService  (send / edit / documents via httpx)             │
│  ├─ CallService      (Twilio P1 emergency calls, retry loop)         │
│  ├─ ReminderService  (debt reminders + PDF ledger statements)        │
│  ├─ Scheduler        (APScheduler — monthly reminders)               │
│  └─ DBService        (CRUD services for every domain model)          │
└──────────┬──────────────────────┬────────────────────────────────────┘
           │                      │
           ▼                      ▼
    ┌──────────────┐      ┌───────────────┐      ┌─────────────┐
    │  PostgreSQL  │      │  OpenAI API   │      │  Twilio API │
    │  (asyncpg)   │      │  GPT-4o (cls) │      │  (P1 calls) │
    └──────────────┘      │  GPT-4o-mini  │      └─────────────┘
                          └───────────────┘

    AGENCY MANAGERS (Browser → /dashboard)
    ├─ Building overview (urgency scoring, overdue + maintenance alerts)
    ├─ Per-building: tickets, tenants + balances, polls, installment plans
    ├─ Majstori: pool management + work-order dispatch + assignment
    ├─ Billing: charges, payments, storno, analytics card with PDF export
    └─ New-ticket alerts arrive in the manager's own Telegram chat

    KOORDIS ADMINS (Browser → /admin)
    ├─ Overview: agencies, buildings, revenue, outstanding
    ├─ Agency detail: profile, tier, extra buildings, sub-accounts
    └─ Invoicing: generate (unique per period), mark paid, delete
```

---

## Message Processing Flow

### 1. Telegram webhook delivery
```
POST /webhook/telegram
  → Reject unless X-Telegram-Bot-Api-Secret-Token matches the secret
    registered with setWebhook at startup (derived from the bot token
    or set explicitly via TELEGRAM_WEBHOOK_SECRET)
  → Return 200 immediately; processing continues in a background task
  → Lookup or create User by telegram_id
```

### 2. State machine routing
```
User.status?
  unregistered            → show language-selection inline keyboard
                            (QR deep-link payload, if any, is parked in pending_code)
  awaiting_language       → callback "lang:<code>" → save preferred_language
                            → auto-process pending QR code, or ask for the code
  awaiting_apartment_code → validate one-time code
                            invalid/used → localized error, ask again
                            valid → copy apartment data to User, mark code used,
                                    open ledger with the starting balance, activate
  active                  → AI pipeline (below)

Commands at any point: /LANG (re-pick language), /id (returns the chat ID —
used to configure manager notifications)
```

### 3. Active tenant path — classifier-first AI pipeline
```
Tenant message
  │
  ├─ 1. OpenAIService.classify_message()      GPT-4o, JSON mode
  │       context: last 8 messages + open tickets of the building
  │       returns: { is_maintenance_request, is_common_area,
  │                  needs_clarification, tickets[] (category, priority,
  │                  is_duplicate → duplicate_ticket_id), out_of_scope }
  │       loop-breaker: if the tenant says "ne znam" or the bot has asked
  │       twice already, clarification is forcibly disabled
  │
  ├─ 2a. duplicate      → increment complaint_count on the open ticket
  ├─ 2b. private issue  → empathetic decline citing scope, no ticket
  ├─ 2c. common area    → TicketService.create_ticket() per issue
  │         ├─ NotifyService.notify_new_tickets()  → manager's Telegram
  │         └─ if P1 and manager_phone set → CallService.call_manager()
  │                                          (Twilio, 3 attempts, status polling)
  │
  └─ 3. OpenAIService.get_ai_response()       GPT-4o-mini
          reply in the tenant's language, aware of context
          (building, apartment, open tickets, current balance)
```

---

## Work-Order Dispatch (Viber API stopgap)

Majstori are an **agency-level pool** (name, specialty, phone normalized to
E.164). From any open ticket the manager opens a work-order modal that
composes the order (ticket #, building, address, apartment, priority,
description) and dispatches it client-side:

```
SMS       sms:+382...?body=<order>          text pre-filled
WhatsApp  https://wa.me/382...?text=<order> text pre-filled
Viber     viber://chat?number=%2B382...     Viber deep links cannot carry
                                            text → the order is copied to the
                                            clipboard first, manager pastes it
```

"Zaduži majstora" records the assignment (ticket.worker_id, open →
in_progress) — ownership-checked on both the ticket and the majstor.
Deleting a majstor detaches their tickets (worker_id → NULL), never deletes.

---

## Security Model

```
Multi-tenant isolation   every /dashboard route that takes an ID resolves it
                         through a query filtered by the session's agency_id —
                         tickets join through Building, tenants are checked
                         against their building, majstori against the agency.
                         Cross-tenant reads and writes are structurally impossible.

Webhook authenticity     Telegram calls carry a secret token registered at
                         startup; requests without it are rejected (403).

Login protection         5 failed attempts per username → 15-minute lockout.
                         Passwords hashed with PBKDF2-HMAC-SHA256 (100k rounds,
                         per-user salt).

Sessions                 signed cookies (itsdangerous), https_only in
                         production, SameSite=Lax. The dashboard middleware
                         re-resolves the agency's tier from the DB per request,
                         so entitlement changes apply instantly.

Money integrity          append-only ledger with typed transactions; mistakes
                         are voided by compensating storno entries (double
                         reversal refused); invoices unique per agency-period
                         at the DB level; installment splits sum exactly.

No raw SQL               SQLAlchemy ORM throughout the app boundary.
```

---

## Dashboard Flow

```
POST /login  →  verify against Agency records (PBKDF2)
                → session: agency_id, name, effective tier, is_admin
                → /admin for operators, /dashboard for agencies

GET /dashboard
  single-building account → redirected straight to its building page
  multi-building agency   → portfolio list sorted by urgency score
                            (priority-weighted open tickets + overdue
                             tickets + missed maintenance intervals)

GET /dashboard/building/{id}      (ownership-checked, like every route below)
  tickets (status-sorted, majstor chips) · tenants with ledger balances
  installment plans · polls with live results · work-order modal

Money paths (Kvart+):
  /billing               charge all tenants (ledger + cached balance in sync)
  /charge                one-time or installments (exact-sum split)
  /user/{uid}/payment    record payment with reference number
  /…/transaction/{tx}/reverse   storno — compensating entry, tenant ledger
                                and balance restored, audit trail preserved
  /tenant/{uid}/analytics       ledger card: chart, running balance, PDF export

Comms:
  /maintenance           mark done + notify all tenants (one LLM call per
                         language, not per tenant)
  /broadcast             mass message, auto-translated per language group
  /debt-reminder         manual reminders with attached PDF statements
  /poll                  push yes/no poll with double-confirmation buttons
```

---

## Database

### Relationships
```
Agency   (1) ── (many) Building · AgencyBilling · Worker (majstor pool)
         (1) ── (many) Agency               [GRAD sub-accounts, self-FK]

Building (1) ── (many) User · Ticket · ApartmentCode · Poll ·
                       MaintenanceLog · TenantTransaction (denormalized FK)

User     (1) ── (many) Ticket · PollVote · TenantTransaction · ConversationMessage
Worker   (1) ── (many) Ticket               [worker_id FK, detach-on-delete]
TenantTransaction (1) ── (0..1) TenantTransaction   [reverses_tx_id — storno]
```

### Integrity constraints that matter
```
UNIQUE (agency_id, billing_period)  on agency_billing      one invoice per month
UNIQUE (building_id, apartment_number) WHERE NOT is_used   one live code per apartment
UNIQUE (poll_id, user_id)           on poll_votes          one vote per tenant
tickets.closed_at                   stamped on close — monthly reports don't
                                    drift when a closed ticket is later touched
```

### Migrations
Idempotent, self-applying at startup (`IF NOT EXISTS` / enum patches /
backfills), each statement executed in isolation so a single failure is
logged and skipped without aborting the rest. Deploy is a plain `git push`.

---

## Configuration & Environment

```ini
# Database — Railway injects DATABASE_URL; local dev can override to SQLite
DATABASE_URL=postgres://...          # rewritten to postgresql+asyncpg://
# DATABASE_URL_OVERRIDE=sqlite+aiosqlite:///./kvart.db

# Telegram
TELEGRAM_BOT_TOKEN=...
TELEGRAM_BOT_USERNAME=...            # QR deep links (t.me/<bot>?start=<code>)
TELEGRAM_WEBHOOK_URL=https://your-domain.com
TELEGRAM_WEBHOOK_PATH=/webhook/telegram
# TELEGRAM_WEBHOOK_SECRET=           # optional; derived from token if unset

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini             # conversational replies
OPENAI_CLASSIFIER_MODEL=gpt-4o       # ticket classification
OPENAI_TEMPERATURE=0.7

# Server & auth
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=False
SECRET_KEY=long-random-string        # startup warns if left at the default

# Notifications
ADMIN_TELEGRAM_CHAT_ID=...           # demo-lead alerts
SMTP_HOST / SMTP_USER / SMTP_PASS    # demo-lead email alerts (optional)

# Twilio (optional — P1 emergency calls)
TWILIO_ACCOUNT_SID= / TWILIO_AUTH_TOKEN= / TWILIO_FROM_NUMBER=
```

---

## Error Handling

```
POST /webhook/telegram
  ├─ Missing/invalid secret token → 403 (logged)
  ├─ Malformed update             → 200 OK (don't trigger Telegram retry)
  ├─ Processing errors            → logged; localized apology sent to tenant
  └─ Unhandled exception          → global handler → 500 JSON
                                    (detail only when DEBUG=True)

Background sends (broadcasts, reminders, alerts) are fire-and-forget tasks
with their own DB sessions and per-recipient error isolation — one blocked
tenant never aborts a building-wide send.
```

---

## Performance

| Metric | Value |
|--------|-------|
| Message → reply | ~1–2 s (classifier + reply LLM calls) |
| Event loop | fully async — AsyncOpenAI, httpx, asyncpg; no blocking I/O |
| Broadcast LLM cost | one call per language group, not per tenant |
| DB pool | 20 connections (asyncpg, pre-ping) |
| Scaling | stateless app, signed-cookie sessions — horizontal |

---

## Deployment Architecture

```
              Internet
                 │
                 ▼
       ┌─────────────────┐
       │     Railway     │
       │  (auto HTTPS)   │
       └────────┬────────┘
                │
       ┌────────▼────────┐
       │   FastAPI app   │──▶ startup: migrations self-apply,
       │  (uvicorn ASGI) │            webhook re-registers with secret,
       └────────┬────────┘            scheduler starts (monthly)
                │
       ┌────────▼────────┐
       │   PostgreSQL    │
       │ (managed add-on)│
       └─────────────────┘
```

---

## Key Design Decisions

1. **Webhook over polling** — real-time delivery, no wasted API calls; authenticity via secret token
2. **Classifier-first pipeline** — the ticket decision (GPT-4o, JSON mode) is separated from the conversational reply (GPT-4o-mini); each model does what it's best at
3. **Ownership checks at the query level** — multi-tenant isolation is enforced where data is fetched, not by trusting route parameters
4. **Append-only ledger with storno** — financial corrections leave an audit trail; nothing is edited or deleted
5. **One tiers module** — limits, prices, and gates can't drift between dashboard, admin, billing, and the public pricing page (tests assert it)
6. **Deep-link dispatch as a bridge** — ship majstor work orders today on Viber/SMS/WhatsApp without waiting for API partnerships; the honest UX limitation (Viber can't pre-fill text) is handled with clipboard + toast
7. **P1 Twilio calls** — managers are reached even if they miss Telegram
8. **Server-rendered HTML** — Jinja2 + Tailwind, no frontend build step
9. **State machine in the DB** — any process can pick up any conversation
