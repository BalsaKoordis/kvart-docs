# Architecture & Data Flow

## System Overview

```
                        TENANTS
                      (Telegram)
                           │
              Telegram Bot API  HTTPS Webhook
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│                    FASTAPI SERVER                         │
│                                                          │
│  Middleware                                              │
│  ├─ SessionMiddleware (auth cookies)                     │
│  ├─ require_dashboard_auth (guards /dashboard/*)         │
│  └─ log_requests (debug logging)                         │
│                                                          │
│  Routes                                                  │
│  ├─ GET  /                   landing.html (Jinja2)       │
│  ├─ POST /kontakt             lead capture               │
│  ├─ GET  /robots.txt          SEO                        │
│  ├─ GET  /sitemap.xml         SEO                        │
│  ├─ GET|POST /login           auth.py                    │
│  ├─ GET  /logout              auth.py                    │
│  ├─ POST /webhook/telegram    telegram_webhook.py        │
│  ├─ GET|POST /dashboard/**    dashboard.py (agency auth) │
│  └─ GET|POST /admin/**        admin.py (is_admin only)   │
│                                                          │
│  Services                                                │
│  ├─ StateMachine    (tenant registration + language)     │
│  ├─ OpenAIService   (GPT-4o-mini chat + GPT-4o classify) │
│  ├─ TelegramService (send messages / inline keyboards)   │
│  ├─ CallService     (Twilio P1 emergency calls)          │
│  └─ DBService       (UserService, Building, Ticket,      │
│                       PollService, AgencyBillingService) │
└──────────┬──────────────────────┬───────────────────────┘
           │                      │
           ▼                      ▼
    ┌──────────────┐      ┌───────────────┐
    │  PostgreSQL  │      │  OpenAI API   │
    │  (asyncpg)   │      │  GPT-4o-mini  │
    └──────────────┘      │  GPT-4o       │
                          └───────────────┘
                                 │
                          ┌──────▼──────┐
                          │  Twilio API │
                          │  (P1 calls) │
                          └─────────────┘

    AGENCY MANAGERS
    (Browser → /dashboard)
    ├─ Login form → session cookie (agency_id, agency_name, package_type)
    ├─ Building overview (priority counts, overdue alerts, tier badge)
    ├─ Ticket list per building (assign / close)
    ├─ Mass text broadcast (Kvart+)
    ├─ Yes/No polls with live results (Grad only)
    └─ Maintenance completion modal

    KOORDIS ADMINS
    (Browser → /admin)
    ├─ Overview: total agencies, buildings, revenue, outstanding
    ├─ Agency list: tier, building count, monthly cost
    ├─ Agency detail: edit profile, change tier, set extra buildings
    └─ Billing: generate invoices, mark paid, delete
```

---

## Message Processing Flow

### 1. Telegram webhook delivery
```
POST /webhook/telegram
  → Parse update (message.text, message.from.id)
  → Lookup or create User by telegram_id
```

### 2. State machine routing
```
User.status?
  unregistered          → show language selection inline keyboard (6 langs)
  awaiting_language     → /LANG callback or text
                            valid lang code → save preferred_language, ask for building code
  awaiting_apartment_code → validate code against DB
                            invalid → ask again (in chosen language)
                            valid   → link user to building, advance state
  awaiting_apt_number   → validate integer
                            invalid → ask again
                            valid   → save apartment_number, set active
  active                → pass to OpenAI (uses preferred_language in system prompt)
                        → /LANG text → reset to awaiting_language
```

### 3. Active user path (AI dispatch)
```
User message
  ├─ OpenAIService.get_ai_response()   (GPT-4o-mini — conversational reply)
  │     └─→ Sent back to tenant via Telegram
  │
  └─ OpenAIService.classify_message()  (GPT-4o — silent background call)
        └─→ Returns { category, priority, scope }
              └─→ TicketService.create_ticket()
                    └─→ if priority == P1:
                          CallService.call_manager()  (Twilio voice call)
```

---

## State Transitions

```
START
  └─ User.status = unregistered
       │ /start or any message
       ▼
  Inline keyboard: "Izaberite jezik / Choose your language"
  (6 buttons: Crnogorski, English, Shqip, Türkçe, Deutsch, Italiano)
  User.status = awaiting_language
       │ receives callback_data "lang:<code>"
       ▼
  User.preferred_language = "<code>"
  "Unesite šifru vaše zgrade" (in chosen language)
  User.status = awaiting_apartment_code
       │ receives text
       ├─ invalid code → re-ask (in chosen language)
       ▼
  BuildingService.get_building_by_code(code)
  User linked to Building
  User.status = awaiting_apt_number
       │ receives text
       ├─ non-integer → re-ask
       ▼
  User.apartment_number = N
  User.status = active
       │ subsequent messages
       ▼
  OpenAI chat + classify → Ticket created
       │ /LANG command (any status)
       ▼
  User.preferred_language = None → back to awaiting_language
```

---

## Dashboard Flow

```
GET /login  →  login.html form
POST /login →  AgencyService.get_by_username() + verify_password()
               match  → session["agency_id"], session["agency_name"],
                         session["package_type"], session["is_admin"]
                         redirect to /dashboard (or /admin if is_admin)
               no match → login.html with error

GET /dashboard →  BuildingService.get_buildings_for_agency(agency_id)
                  TicketService.get_building_ticket_stats() per building
                  Renders dashboard.html with urgency scores + tier badge

GET /dashboard/building/{id}
               →  All open tickets for building (scoped to agency)
                  Workers list, active polls, mass-text form
                  Renders building.html

POST /dashboard/building/{id}/assign      →  assign ticket to worker
POST /dashboard/building/{id}/close       →  mark ticket closed
POST /dashboard/building/{id}/maintenance →  record last_maintenance_at
POST /dashboard/building/{id}/debt        →  update tenant debt
POST /dashboard/building/{id}/broadcast   →  mass text to all tenants (Kvart+)
POST /dashboard/building/{id}/poll        →  create yes/no poll, broadcast (Grad)
POST /dashboard/building/{id}/poll/{id}/close →  close poll (Grad)
```

## Admin Flow (Koordis operators only)

```
POST /login →  same as above, but Agency.is_admin = True
               → session["is_admin"] = True
               → redirect to /admin

GET  /admin               →  overview: agency count, buildings, revenue, outstanding
GET  /admin/agencies      →  all agencies with tier, building count, monthly cost
POST /admin/agencies/new  →  create new agency account
GET  /admin/agencies/{id} →  agency detail: profile, subscription, billing history
POST /admin/agencies/{id}/update           →  edit name/email/billing_email
POST /admin/agencies/{id}/subscription     →  change tier (temelj/kvart/grad)
POST /admin/agencies/{id}/extra-buildings  →  grant overage building slots
POST /admin/agencies/{id}/reset-password   →  set new hashed password
POST /admin/agencies/{id}/billing/generate →  create AgencyBilling record for period
POST /admin/agencies/{id}/billing/{bid}/pay    →  mark invoice paid
POST /admin/agencies/{id}/billing/{bid}/delete →  remove invoice
```

---

## Database

### Relationships
```
Agency   (1) ──── (many) Building
         (1) ──── (many) AgencyBilling

Building (1) ──── (many) User
         (1) ──── (many) Ticket
         (1) ──── (many) Worker
         (1) ──── (many) ApartmentCode
         (1) ──── (many) Poll

User    (1) ──── (many) Ticket
        (1) ──── (many) PollVote
Worker  (1) ──── (many) Ticket   [via worker_id FK]
Poll    (1) ──── (many) PollVote  [UniqueConstraint: one vote per user]
```

### Key SQL patterns (all via SQLAlchemy ORM, no raw SQL)
```
# Registration
SELECT * FROM users WHERE telegram_id = ?
INSERT INTO users (telegram_id, status) ...
SELECT * FROM buildings WHERE building_code = ?
UPDATE users SET building_id = ?, status = 'awaiting_apt_number' ...
UPDATE users SET apartment_number = ?, status = 'active' ...

# Active message
SELECT * FROM users JOIN buildings ON ... WHERE telegram_id = ?
INSERT INTO tickets (user_id, building_id, description, category, priority, status) ...

# Dashboard
SELECT COUNT(*) FROM tickets WHERE building_id = ? AND priority = ? AND status != 'closed'
SELECT * FROM tickets WHERE building_id = ? ORDER BY created_at DESC
```

---

## Configuration & Environment

```ini
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=...
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=kvart

# Telegram
TELEGRAM_BOT_TOKEN=...
TELEGRAM_WEBHOOK_URL=https://your-domain.com
TELEGRAM_WEBHOOK_PATH=/webhook/telegram

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini             # conversational replies
OPENAI_CLASSIFIER_MODEL=gpt-4o       # ticket classification
OPENAI_TEMPERATURE=0.7

# Server
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=False

# Dashboard auth
SECRET_KEY=long-random-string
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=admin

# Twilio (P1 emergency calls — optional)
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_FROM_NUMBER=+12015551234
TWILIO_VOICE_MESSAGE_URL=https://example.com/message.mp3
```

---

## Error Handling

```
POST /webhook/telegram
  ├─ Pydantic validation error  → 200 OK (don't trigger Telegram retry)
  ├─ Database error             → log + send "Greška u sustavu..." to user
  ├─ OpenAI API error           → log + send fallback response to user
  └─ Unhandled exception        → global handler → 500 JSON
                                  (stack trace only if DEBUG=True)
```

---

## Performance

| Metric | Value |
|--------|-------|
| Message → response time | ~1–2 s (includes OpenAI call) |
| DB connection pool | 20 connections (asyncpg) |
| Concurrency | 100+ simultaneous users |
| I/O model | Fully async (no blocking operations) |

---

## Deployment Architecture

```
              Internet
                 │
                 ▼
       ┌─────────────────┐
       │  Railway / Heroku│
       │  (auto HTTPS +  │
       │   load balance) │
       └────────┬────────┘
                │
       ┌────────▼────────┐
       │   FastAPI app   │
       │  (uvicorn ASGI) │
       └────────┬────────┘
                │
       ┌────────▼────────┐
       │   PostgreSQL    │
       │  (managed add-on│
       │   DATABASE_URL) │
       └─────────────────┘
```

The app is stateless — scale horizontally by adding more instances behind the load balancer. Sessions are stored in signed cookies (no server-side session store needed).

---

## Key Design Decisions

1. **Webhook over polling** — real-time delivery, no wasted API calls
2. **Fully async** — asyncpg + httpx + asyncio throughout, no blocking I/O
3. **State machine** — clean separation of registration logic, easy to extend
4. **Two OpenAI models** — fast `gpt-4o-mini` for chat, accurate `gpt-4o` for classification
5. **P1 Twilio calls** — ensures managers are notified even if they miss Telegram
6. **Server-rendered HTML** — Jinja2 + Tailwind, no frontend build step required
7. **SQLAlchemy ORM** — prevents SQL injection, type-safe queries
8. **Cookie sessions** — stateless; `SECRET_KEY` is the only shared secret

<!-- may3: page forwarding behaviour fixed in middleware -->
