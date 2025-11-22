# Dashboard — initial mockup

Two views:

1. /dashboard — list of buildings, ticket counts per priority
2. /dashboard/building/{id} — open tickets for one building, assign to workers

Server-rendered HTML with Jinja2. No SPA, no build step — just Tailwind
via CDN and a few Alpine.js sprinkles if needed.

Login: a single hardcoded credential pair from .env for the MVP.
