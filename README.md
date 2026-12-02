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

## Create a user

Compose starts with an empty auth database and no public sign-up. Run auth commands **inside the API container** (they write to the `kernector-data` volume).

```bash
docker compose exec api python -m presentation.cli.create_user --username admin
# prompts for password (no --password flag)
```

### System Admin role and permissions

`system_admin` is a **system** role (not a workspace membership). It grants the full permission catalog, including `system.settings.manage` (System AI Settings). You cannot assign it via `grant_workspace_access`.

**Bootstrap** the first enabled System Admin (omit `--actor` when none exist yet):

```bash
docker compose exec api python -m presentation.cli.grant_system_admin --username admin
```

**Grant another** System Admin with an enabled admin as `--actor`:

```bash
docker compose exec api python -m presentation.cli.grant_system_admin \
  --username bob --actor admin
```

**Revoke** (blocked if the target is the final enabled System Admin):

```bash
docker compose exec api python -m presentation.cli.revoke_system_admin --username bob
```

Grant workspace membership (required before the user can use the product). With an empty catalog this is membership only; use `--role workspace_admin` so they can create the first project after login (or rely on System Admin permissions):

```bash
docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --all-existing-projects --role workspace_admin
```

Typical first-operator sequence:

```bash
docker compose exec api python -m presentation.cli.create_user --username admin
docker compose exec api python -m presentation.cli.grant_system_admin --username admin
docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --all-existing-projects --role workspace_admin
```

Open http://localhost:3000 and sign in.

Grant a specific project later (ids look like `prj_…`):

```bash
docker compose exec api python -m presentation.cli.grant_workspace_access \
  --username admin --project-id prj_…
```

## Create a project

After sign-in, create a project in the UI, or via the Hub API.
Creating projects requires `workspace.projects.manage` (`workspace_admin` or System Admin).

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

Creating a project self-grants it to the signed-in user. Other users need an explicit `grant_workspace_access` with that project id.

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
