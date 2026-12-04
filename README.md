# Kernector App

Self-hosted Kernector stack (API, UI, MCP) using published images from GHCR.

## Prerequisites

- Docker Desktop or Docker Engine with Compose v2

## Quick start (latest / stable)

```bash
cp .env.example .env
```

Set at least these in `.env` before first start:

- `ADMIN_API_TOKEN` — Admin API / MCP BFF gate
- `AUTH_CSRF_KEY` — long random string for auth CSRF

Then pull and start:

```bash
docker compose up -d --pull always
```

| Service | URL (default) |
| --- | --- |
| UI | http://localhost:3000 |
| API | http://localhost:8000 |
| MCP | http://127.0.0.1:8100/mcp |

Pin a release with `KERNECTOR_IMAGE_TAG=0.1.0` (default is `stable`).

## Create System Admin

Compose starts with an empty auth database and no public sign-up. Run these **inside the API container**:

```bash
# 1. Create the user (prompts for password)
docker compose exec api python -m presentation.cli.create_user --username admin

# 2. Make them System Admin
docker compose exec api python -m presentation.cli.grant_system_admin --username admin

# 3. Grant workspace access (needed to create projects)
docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --all-existing-projects --role workspace_admin
```

Open http://localhost:3000 and sign in.

> `grant_workspace_access` alone does **not** make a System Admin. Use `grant_system_admin` for that.

## Create a project

After sign-in, create a project in the UI (Projects), or via the Hub API:

```bash
COOKIE_JAR=$(mktemp)
curl -s -c "$COOKIE_JAR" -b "$COOKIE_JAR" \
  -X POST http://localhost:3000/api/v1/auth/login \
  -H 'Content-Type: application/json' -H 'Origin: http://localhost:3000' \
  -d '{"username":"admin","password":"<password>"}'

curl -s -b "$COOKIE_JAR" -X POST http://localhost:3000/api/v1/projects \
  -H 'Content-Type: application/json' \
  -d '{"name":"Order Intake","slug":"order-intake"}'
```

## Stop

Stop containers (keeps data volume):

```bash
docker compose stop
```

Or remove containers (still keeps `kernector-data`):

```bash
docker compose down
```

**Warning:** `docker compose down -v` deletes the `kernector-data` volume and all local data.

## Update

```bash
docker compose up -d --pull always
```

Reuses the existing volume and re-runs migrations.

## Images

- `ghcr.io/mahmoudazaid/kernector-api`
- `ghcr.io/mahmoudazaid/kernector-web`
