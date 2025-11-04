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
