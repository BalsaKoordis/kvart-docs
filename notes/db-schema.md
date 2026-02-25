# Database schema — sketch

Core entities to start:

- Building — name, address, building_code
- User (tenant) — telegram_id, building, apartment_number
- Ticket — description, priority, status
- Worker (majstor) — name, specialty, contact_phone

## Priority levels

Inspired by Zakon o stanovanju Crne Gore:
- P1 Hitno — immediate (broken pipe, flooding, stuck elevator)
- P2 Visoko — within 10 days (critical shared systems)
- P3 Srednje — 15-30 days (routine)
- P4 Redovno — scheduled (cleaning, inspections)

## Status enum

- open
- in_progress
- closed

Tickets always start as open. Worker assignment moves them to in_progress.

## Refined schema

Adding `ApartmentCode` for per-unit pre-issued codes — so agencies
can print QR flyers per apartment without us needing to know the
tenant's identity ahead of time.
