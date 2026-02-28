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
