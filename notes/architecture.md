# Architecture — diagram + flows

```
TENANTS
  -> Telegram Bot API (HTTPS webhook)
       -> FastAPI server
            -> StateMachine
                 -> OpenAI (chat + classify)
                      -> Postgres ticket row
                      -> Twilio call if P1
       -> Manager dashboard (browser)
            -> session auth
            -> reads buildings/tickets from Postgres
```

## FSM detail

```
unregistered -> awaiting_building_code -> awaiting_apt_number -> active
                  (any text is parsed as code/apt; invalid -> re-ask)
```

`active` is sticky — once a tenant is registered, every subsequent
message goes through the AI dispatch path, no more state transitions.

## AI dispatch pipeline

```
incoming text
  |
  +--> get_ai_response()      -> reply text -> Telegram sendMessage
  |
  +--> classify_message()     -> {category, priority}
         -> TicketService.create_ticket(...)
              -> if priority == p1_hitno: CallService.call_manager()
```

Both OpenAI calls happen in parallel via asyncio.gather().

## Error handling

- Telegram webhook always returns 200, even on errors. This stops
  Telegram from retrying the same update repeatedly while we're broken.
- OpenAI errors -> fallback text "Trenutno imam tehničkih poteškoća..."
- DB errors -> log + same fallback to tenant.

## Performance notes

- All I/O is async (asyncpg, httpx)
- DB connection pool: 20 (asyncpg default is fine for our load)
- Per-tenant message roundtrip ~1-2s (OpenAI dominates)
- 100+ concurrent users should be trivial

## Key design decisions

1. Webhook over polling — real-time, no wasted API calls
2. Fully async — asyncpg + httpx + asyncio everywhere
3. State machine for registration — easy to extend (will add language step later)
4. Two OpenAI models — fast mini for chat, accurate full for classification
5. Twilio for P1 — Telegram alone is not reliable for emergencies
6. Server-rendered HTML — no SPA build step, easier for non-frontend devs
7. SQLAlchemy ORM — kills SQL injection at the door
8. Cookie sessions — stateless, scales horizontally for free

## Build progress (Apr 6)

- Ticket creation P1-P4 working
- Dashboard buildings overview working
