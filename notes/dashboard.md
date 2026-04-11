# Dashboard — initial mockup

Two views:

1. /dashboard — list of buildings, ticket counts per priority
2. /dashboard/building/{id} — open tickets for one building, assign to workers

Server-rendered HTML with Jinja2. No SPA, no build step — just Tailwind
via CDN and a few Alpine.js sprinkles if needed.

Login: a single hardcoded credential pair from .env for the MVP.

## Session auth

Starlette SessionMiddleware with SECRET_KEY signing.
Cookie-based. Stateless server (no Redis or session store needed).

Middleware `require_dashboard_auth` checks `session["authenticated"]`
and redirects to /login otherwise.

## Apr 11 — landing + auth

Public landing page shipped. Login route protects /dashboard/*. SEO basics in place (sitemap.xml, robots.txt, JSON-LD).
