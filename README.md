# Kvart — Property Management SaaS

> **Documentation-only public mirror.** The source code lives in a private repository; this repo publishes the architecture and design documents so the technical work behind the product can be reviewed without exposing the implementation.

**Kvart** is a B2B SaaS platform for residential building management agencies. It automates tenant maintenance requests through Telegram/Viber bots, classifies them by legal priority (P1–P4 per Montenegrin Housing Law), and provides a manager web dashboard for oversight and dispatch.

---

## What It Does

Tenants report issues via Telegram or Viber. An LLM (OpenAI GPT-4o) classifies the request, creates a ticket, and routes it to the right worker. Managers review everything in a web dashboard and can complete maintenance, assign workers, and track overdue items.

**Key capabilities:**

- Telegram webhook intake (not polling) + Viber support
- AI triage into P1–P4 priority levels with legal response times
- Auto-emergency calls via Twilio for P1 incidents
- Manager dashboard with building overview, ticket management, maintenance scheduling
- Multi-tenant agency platform with subscription tiers (TEMELJ / KVART / GRAD)
- Public landing page with SEO + contact/demo request form
- Session-based manager authentication
- PostgreSQL + async SQLAlchemy throughout
- Scheduled debt reminders (APScheduler)
- Digital polls and mass broadcast messages to tenants

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI 0.104.1 |
| Server | Uvicorn (ASGI) |
| Database | PostgreSQL 13+ (asyncpg) |
| ORM | SQLAlchemy 2.0 (async) |
| AI | OpenAI GPT-4o-mini (chat) + GPT-4o (classifier) |
| Messaging | Telegram Bot API 20.3, Viber |
| Emergency calls | Twilio 9.10.4 |
| Scheduling | APScheduler |
| Templates | Jinja2 + Tailwind CSS |
| Sessions | itsdangerous (Starlette SessionMiddleware) |
| Deployment | Railway (Procfile + nixpacks.toml) |
| Python | 3.11+ |

---

## Documentation

The [`docs/`](./docs) folder contains the full technical documentation:

| Document | What's inside |
|----------|---------------|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System design, request flow, AI classification pipeline, data model, auth and session layer |
| [PROJECT_SUMMARY.md](./docs/PROJECT_SUMMARY.md) | Executive overview, feature catalogue, multi-tenant model, endpoint inventory |
| [FILE_STRUCTURE.md](./docs/FILE_STRUCTURE.md) | File-by-file walkthrough of the codebase |
| [GETTING_STARTED.md](./docs/GETTING_STARTED.md) | Detailed setup, environment variables, troubleshooting |
| [QUICKSTART.md](./docs/QUICKSTART.md) | 10-minute fast path for local development |

---

## Highlights for Reviewers

A few things worth noting for anyone evaluating the technical work:

- **Async end-to-end.** FastAPI + asyncpg + SQLAlchemy 2.0 async sessions. Telegram and OpenAI calls do not block the event loop.
- **AI classification is two-pass.** GPT-4o-mini handles the conversational reply that the tenant sees. A separate GPT-4o call silently classifies the message into category (electrical / plumbing / heating / general / other) and priority (P1–P4) and creates the ticket in the background — the tenant never sees the classification step.
- **Priority levels are tied to a real legal framework** (Montenegrin Housing Law on Maintenance of Residential Buildings), not an arbitrary severity scale. P1 incidents automatically trigger a Twilio voice call to the building manager.
- **Multi-tenant from day one.** Each agency is isolated by `agency_id` foreign keys across every domain table. A platform-owner admin panel manages agencies, subscriptions, and sub-accounts; agency users see only their own buildings.
- **Conversation state lives in the database.** Tenant onboarding (`/start` → building code → apartment number → active) is a finite state machine with status persisted on the `User` row, so any worker process can pick up any conversation.
- **No raw SQL.** SQLAlchemy ORM throughout — no injection surface inside the app boundary.
- **Webhook-first, not polling.** Telegram delivers updates to a registered HTTPS endpoint; the app auto-registers the webhook on startup if `TELEGRAM_WEBHOOK_URL` is set to a public host.

---

## About

Built and maintained by **Koordis**. Deployed in production for building management agencies in Montenegro.

This repository exists as a public technical reference. The implementation, business documents, and operational scripts remain in a separate private repository.

<!-- apr28: landing page overhauled — analytical cards, email integration, pricing page restructure -->
