# Kernector App

Self-hosted Kernector (API + UI + MCP) via Docker Compose.

## 1. Start

```bash
cp .env.example .env
```

In `.env`, set:

- `ADMIN_API_TOKEN` — random secret
- `AUTH_CSRF_KEY` — long random string

Then:

```bash
docker compose up -d --pull always
```

| Service | URL |
| --- | --- |
| UI | http://localhost:3000 |
| API | http://localhost:8000 |
| MCP | http://127.0.0.1:8100/mcp |

## 2. Create System Admin

Compose starts with no users. Run these **inside the API container**:

```bash
# Create user (prompts for password)
docker compose exec api python -m presentation.cli.create_user --username admin

# Make them System Admin
docker compose exec api python -m presentation.cli.grant_system_admin --username admin
```

Sign in at http://localhost:3000.

## 3. Give access to all projects

```bash
docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --all-existing-projects --role workspace_admin
```

This grants workspace membership and every project that exists **right now**.
Re-run after you create new projects if the admin should see those too.

## Stop / update

```bash
docker compose stop          # stop, keep data
docker compose down          # remove containers, keep data
docker compose up -d --pull always   # update images
```

**Warning:** `docker compose down -v` deletes all local data.
