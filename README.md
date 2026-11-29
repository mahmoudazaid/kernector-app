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

## Create an admin user

Compose starts with an empty auth database and no public sign-up. Create the first user **inside the API container**, then grant workspace access:

```bash
docker compose exec api python -m presentation.cli.create_user --username admin
# prompts for password (no --password flag)

docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --all-existing-projects
```

Open http://localhost:3000 and sign in.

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
