# Kvart — Property Management SaaS

> **Documentation-only public mirror.** The source code lives in a private repository; this repo publishes the architecture and design documents so the technical work behind the product can be reviewed without exposing the implementation.

**Kvart** is a SaaS platform for residential building management in Montenegro, serving both management **agencies** (B2B) and **self-managed buildings** (B2C). It automates tenant maintenance requests through a Telegram bot, classifies them by legal priority (P1–P4 per Montenegrin Housing Law), keeps a full per-tenant financial ledger, and gives managers a web dashboard for oversight, billing, and dispatch.

---

## What It Does

Tenants report issues via Telegram in any of 6 languages. An LLM classifier (GPT-4o) assigns a category and legal priority tier and creates a ticket; a second model (GPT-4o-mini) writes the conversational reply the tenant sees. The responsible manager gets an instant Telegram alert, reviews everything in a web dashboard, dispatches work orders to the majstor pool, and manages tenant billing with a reversible double-entry-style ledger.

**Key capabilities:**

- Telegram webhook intake with secret-token verification (not polling); Viber planned — work orders bridge to Viber/SMS/WhatsApp via deep links today
- AI triage into P1–P4 priority levels with legal response deadlines and overdue tracking
- Instant Telegram alerts to managers on new tickets; auto voice calls via Twilio for P1 emergencies
- Multi-tenant agency platform with subscription tiers (TEMELJ / KVART / GRAD) enforced by per-request feature gates
- Per-tenant financial ledger: monthly billing, one-time charges with exact-sum installment plans, payment recording, PDF statements, and storno (compensating reversal) entries
- Majstor (handyman) pool per agency with one-click work-order dispatch and assignment tracking
- Digital polls, mass broadcast messages, and scheduled monthly debt reminders — all translated per tenant
- QR-code tenant onboarding (scan → chat opens → one-time apartment code)
- Audience-aware public marketing site (agency vs. resident) with SEO, i18n (sr/en), and lead capture
- PostgreSQL + async SQLAlchemy end-to-end; pytest suite covering the money paths

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI |
| Server | Uvicorn (ASGI) |
| Database | PostgreSQL 13+ (asyncpg) |
| ORM | SQLAlchemy 2.0 (async) |
| AI | OpenAI GPT-4o (classifier) + GPT-4o-mini (chat), AsyncOpenAI client |
| Messaging | Telegram Bot API (webhook, httpx) |
| Emergency calls | Twilio |
| Scheduling | APScheduler (monthly jobs) |
| PDF | ReportLab (tenant ledger statements) |
| Templates | Jinja2 + Tailwind CSS |
| Sessions | Signed cookies (Starlette SessionMiddleware, https-only) |
| Tests | pytest + pytest-asyncio (SQLite integration fixtures) |
| Deployment | Railway (Procfile + nixpacks.toml), migrations self-apply at startup |
| Python | 3.11+ |

---

## Documentation

The [`docs/`](./docs) folder contains the full technical documentation:

| Document | What's inside |
|----------|---------------|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System design, request flow, AI classification pipeline, security model, data model |
| [PROJECT_SUMMARY.md](./docs/PROJECT_SUMMARY.md) | Executive overview, feature catalogue, multi-tenant model, endpoint inventory |
| [FILE_STRUCTURE.md](./docs/FILE_STRUCTURE.md) | File-by-file walkthrough of the codebase |
| [GETTING_STARTED.md](./docs/GETTING_STARTED.md) | Detailed setup, environment variables, troubleshooting |
| [QUICKSTART.md](./docs/QUICKSTART.md) | 10-minute fast path for local development |

---

## Highlights for Reviewers

A few things worth noting for anyone evaluating the technical work:

- **Async end-to-end, verified.** FastAPI + asyncpg + SQLAlchemy 2.0 async sessions + AsyncOpenAI. LLM calls, Telegram sends, and PDF delivery never block the event loop.
- **Classifier-first AI pipeline.** Every active-tenant message goes through a GPT-4o JSON classifier (category, P1–P4 priority, common-area vs. private scope, duplicate detection against open tickets, clarification-loop breaking) before GPT-4o-mini writes the reply. The tenant never sees the classification step.
- **Priority levels are tied to a real legal framework** (Montenegrin Housing Law on Maintenance of Residential Buildings), not an arbitrary severity scale. Overdue tickets are tracked against the statutory deadlines; P1 incidents trigger an automatic Twilio voice call with retry logic.
- **Money is treated as money.** The tenant ledger is append-only with typed transactions (charge / payment / adjustment / reversal); mistakes are corrected by compensating storno entries, never edits. Installment splits sum exactly to the cent (the last installment absorbs the rounding remainder), invoices are unique per agency-period at the database level, and all of it is covered by tests.
- **Defense in depth on a multi-tenant system.** Every route that takes an ID verifies agency ownership at the query level (no cross-tenant reads or writes), the Telegram webhook rejects requests without its registered secret token, login is rate-limited with lockout, and session cookies are https-only and signed.
- **Tier limits, prices, and feature gates live in one module** (`core/tiers.py`) shared by the dashboard, the admin panel, and the billing engine — and asserted by tests to match the public pricing page.
- **Conversation state lives in the database.** Tenant onboarding (QR deep link → language selection → one-time apartment code → active) is a finite state machine persisted on the `User` row, so any worker process can pick up any conversation.
- **Pragmatic messaging bridge.** Viber's deep links can't carry message text, so work-order dispatch copies the composed order to the clipboard and opens the majstor's chat — while SMS and WhatsApp links pre-fill the text. A deliberate, documented stopgap until the Viber API integration.
- **Migrations are idempotent and self-applying** — each statement runs isolated so a single failure can't half-apply a schema change, and deploys are a plain `git push`.

---

## About

Built and maintained by **Koordis**. Deployed in production for building management in Montenegro.

This repository exists as a public technical reference. The implementation, business documents, and operational scripts remain in a separate private repository.
