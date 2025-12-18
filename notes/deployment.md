# Deployment — initial plan

Railway looks good:
- managed Postgres add-on
- auto HTTPS (mandatory for Telegram webhook)
- Procfile + nixpacks for build

Heroku also works (basically same Procfile).

Don't bother with Docker / k8s for the MVP.
