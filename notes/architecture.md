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
