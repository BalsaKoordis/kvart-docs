# Tenant state machine — sketch

A new tenant is unknown to the system. We need a registration flow
before they can submit tickets.

```
unregistered
   -> ask for building code
awaiting_building_code
   -> validate against buildings.building_code
   -> if invalid, ask again
   -> if valid, link user to building
awaiting_apt_number
   -> validate integer
   -> if valid, save apartment_number, mark active
active
   -> all subsequent messages go through OpenAI -> ticket
```

## Webhook delivery

Use POST /webhook/telegram. Telegram delivers updates over HTTPS,
no polling needed. Webhook URL has to be public and not localhost
(Telegram refuses private hosts).

## Edge case — invalid building code

Tenant types something garbage when asked for building code. We re-ask
politely without resetting the conversation. Same for non-integer
apartment number.
