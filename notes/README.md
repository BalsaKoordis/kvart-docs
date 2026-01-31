# E-Upravnik

Property management bot — early project notes.

## Goal

Automate building maintenance ticketing through a Telegram bot. Tenants
report issues and agency managers track them in a small web dashboard.

## Tech ideas

- Python (FastAPI) for the backend, async if possible.
- PostgreSQL — proper relational schema, not NoSQL.
- Telegram Bot API — webhook delivery, not polling.
- OpenAI — classify free-form tenant complaints into priority + category.

## Target user

Small to mid-size building management agencies in Montenegro. Each agency
runs a handful of buildings (5–50). The current workflow is manual phone
calls. We need something they can actually adopt without IT staff.

## Status (end of Jan)

Notes consolidated, ready to start implementation in February.
