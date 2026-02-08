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
