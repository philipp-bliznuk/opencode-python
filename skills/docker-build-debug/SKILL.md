---
name: docker-build-debug
description: Layered diagnosis for Podman build failures, container startup, healthchecks, image size. Load when container build fails or container not starting.
---

Work layers in order. Root `Containerfile`, stages `frontend-build` → `backend-deps` → `backend`. `just build` = `podman compose --profile release build`.

## 1. Which stage?
`frontend-build` → L2a · `backend-deps` → L2b · `backend` → L3 · runtime → L4

## 2a. Frontend stage
`podman build --no-cache --target frontend-build -f Containerfile .`
- `bun.lock` / `bunfig.toml` / `.npmrc` COPYed before `bun install --frozen-lockfile`; lockfile drift → run `bun install` locally, commit lock
- `minimumReleaseAge` blocks fresh deps → wait or pin older
- `bun run build` fails → `bun run check` locally first (svelte-check errors surface here)

## 2b. Backend deps stage
`podman build --no-cache --target backend-deps -f Containerfile .`
- `uv.lock` not in `.dockerignore`; `pyproject.toml` + `uv.lock` bind-mounted before `uv sync --frozen --no-default-groups`
- Workspace layout → `--package <name>` and member `pyproject.toml` mounted too
- `UV_PYTHON_DOWNLOADS=never` → base image Python must satisfy `requires-python`; bump image tag, not uv
- `--mount=type=cache,target=/root/.cache/uv` present

## 3. Final stage
- venv path `/opt/venv` + `ENV PATH=/opt/venv/bin:$PATH` · `COPY --from=backend-deps /opt/venv /opt/venv`
- `COPY` before `USER app` or use `--chown` · `entrypoint.sh` executable in git
- SPA copied to `./frontend` (`FRONTEND_DIR` in `app.py`, `check_dir=True` fails fast if missing)

## 4. Starts then exits
`just logs app`
- pydantic `ValidationError` → env var missing; compose `environment:` vs `Settings` field names (UPPERCASE)
- `alembic` error → `ALEMBIC_CONFIG` / pyproject reachable from cwd; DB not ready → `depends_on` with `condition: service_healthy`
- `pg_advisory_lock` wait → another replica migrating; stuck lock → `SELECT pg_advisory_unlock_all()` in that session
- `MissingGreenlet` → sync attribute access after flush; `eager_defaults` on `BaseModel`

## 5. Healthcheck
`podman exec <c> python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/api/service/healthcheck', timeout=2).status)"` - slim has no curl. Raise `start_period`. Path includes `API_PREFIX`.

## 6. Size
`podman history --no-trunc <image>` - `.dockerignore` complete; final stage COPYs venv + `backend/` + SPA build only; `podman run --rm --entrypoint sh <image> -c 'ls /opt/venv/lib/python3.15/site-packages | grep -i -E "ruff|pytest|ty$"'` must be empty.

## 7. Ports
`lsof -i :8000 -i :8001 -i :5433` - host ports in `compose.yml` (`127.0.0.1:8001:8000`, `127.0.0.1:5433:5432`).

## 8. Scan
`trivy image --severity HIGH,CRITICAL <image>` - fixable CRITICAL/HIGH blocks push.
