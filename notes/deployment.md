# Deployment — initial plan

Railway looks good:
- managed Postgres add-on
- auto HTTPS (mandatory for Telegram webhook)
- Procfile + nixpacks for build

Heroku also works (basically same Procfile).

Don't bother with Docker / k8s for the MVP.

## Railway specifics

- DATABASE_URL is injected automatically by the Postgres plugin.
- App reads it directly if POSTGRES_* are not all set.
- Rewrite postgres:// -> postgresql+asyncpg:// (Railway uses the legacy scheme).
- POSTGRES_PORT may be injected empty -> handle that explicitly.

## Deployment architecture

```
Internet
  -> Railway load balancer (auto HTTPS)
       -> FastAPI (uvicorn)
            -> managed Postgres (via DATABASE_URL)
```

App is stateless. Scale by adding more uvicorn instances behind the
load balancer. Sessions live in signed cookies, so no shared store
is needed.
