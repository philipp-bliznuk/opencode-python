---
name: new-fastapi-project
description: Scaffold fullstack app - FastAPI backend + SvelteKit SPA frontend, single pyproject.toml, uv, ruff, ty, bandit, pre-commit, root justfile, one Containerfile, compose. Load when user asks to create/bootstrap FastAPI or fullstack project.
---

Target per AGENTS.md `# Project Layout`. Reference project: `by-connect`.

## Ask first
Project name · DB (PostgreSQL default, or none) · frontend (yes default) · extra uv workspace members such as `lambdas/*` (no default - single `pyproject.toml` unless a member needs its own deps).

## 1. Root
```bash
uv init --no-package <name> && cd <name> && echo 3.15 > .python-version
mkdir -p backend/api/{dependencies,models,routers,schemas,utils} backend/tests
uv add alembic alembic-postgresql-enum argon2-cffi asyncpg boto3 cryptography fastapi gunicorn httpx2 \
    "pydantic[email]" pydantic-settings "sqlalchemy[asyncio]" sqlmodel uvicorn-worker "uvicorn[standard]"
uv add --group dev bandit icecream pre-commit ruff ty
uv add --group test moto pytest pytest-asyncio pytest-cov pytest-env pytest-instafail pytest-mock \
    pytest-socket pytest-sugar pytest-timeout pytest-xdist
```
Drop `alembic*`/`asyncpg`/`sqlmodel`/`sqlalchemy` if no DB. `boto3`/`moto` only if AWS.

## 2. `pyproject.toml` (single file: deps + every tool)
```toml
[project]
requires-python = ">=3.15"

[tool.uv]
package = false
default-groups = ["dev", "test"]
exclude-newer = "7 days"
preview-features = ["audit-command"]

[tool.ruff]
line-length = 120
target-version = "py315"
output-format = "grouped"
preview = true
fix = true
show-fixes = true
unsafe-fixes = true
src = ["backend/"]
extend-exclude = ["backend/migrations/versions"]

[tool.ruff.analyze]
preview = true
detect-string-imports = true

[tool.ruff.format]
docstring-code-format = true
skip-magic-trailing-comma = true
preview = true

[tool.ruff.lint]
preview = true
select = ["A", "ANN", "ARG", "ASYNC", "B", "BLE", "C4", "C90", "COM", "D", "DTZ", "E", "EM", "ERA", "F", "FAST", "FBT", "FLY", "FURB", "G", "I", "ICN", "INP", "ISC", "LOG", "N", "PERF", "PGH", "PIE", "PL", "PT", "PTH", "PYI", "Q", "RET", "RSE", "RUF", "S", "SIM", "SLF", "T10", "T20", "TC", "TID", "TRY", "UP", "W", "YTT"]
ignore = [
    "missing-trailing-comma",            # conflicts with formatter
    "unused-async",                      # FastAPI handlers are async by convention
    "non-empty-init-module",             # routers/__init__.py holds the registry
    "fast-api-redundant-response-model", # endpoints keep explicit response_model
    # pydantic and SQLModel evaluate field annotations at import time, so imports
    # moved under TYPE_CHECKING break fields and response models. Not required.
    "typing-only-first-party-import",
    "typing-only-third-party-import",
    "typing-only-standard-library-import",
    "undocumented-public-module",
    "undocumented-public-package",
    "undocumented-magic-method",
    "undocumented-public-init",
]

[tool.ruff.lint.extend-per-file-ignores]
"__init__.py" = ["unused-import"]
"backend/api/enums.py" = ["undocumented-public-class"]
# FastAPI drives yield dependencies through an exit stack, cleanup is guaranteed.
"backend/api/dependencies/**/*.py" = ["yield-in-context-manager-in-async-generator"]
"backend/migrations/env.py" = ["implicit-namespace-package", "unused-import"]
"backend/migrations/versions/*.py" = ["implicit-namespace-package", "hardcoded-sql-expression", "undocumented-public-function"]
"backend/gunicorn.conf.py" = ["implicit-namespace-package"]
"**/tests/**/*.py" = [
    "implicit-namespace-package", "assert", "pytest-raises-with-multiple-statements", "private-member-access",
    "hardcoded-password-string", "hardcoded-password-func-arg", "magic-value-comparison", "no-self-use",
    "undocumented-public-class", "undocumented-public-method", "undocumented-public-function",
]

[tool.ruff.lint.flake8-bugbear]
extend-immutable-calls = ["fastapi.Depends", "fastapi.Query", "fastapi.Header", "fastapi.Form", "fastapi.File"]

[tool.ruff.lint.flake8-import-conventions]
banned-from = ["typing"]
extend-aliases = { typing = "t" }

[tool.ruff.lint.flake8-tidy-imports]
ban-relative-imports = "all"

[tool.ruff.lint.flake8-tidy-imports.banned-api]
"typing.Optional".msg = "Use `<type> | None` notation instead."
"typing.Union".msg = "Use `X | Y` notation instead."
"typing.List".msg = "Use `list[...]` instead."
"typing.Dict".msg = "Use `dict[...]` instead."

[tool.ruff.lint.flake8-type-checking]
exempt-modules = ["typing", "typing_extensions"]
quote-annotations = false

[tool.ruff.lint.flake8-pytest-style]
parametrize-values-type = "tuple"

[tool.ruff.lint.isort]
case-sensitive = true
combine-as-imports = true
force-sort-within-sections = true
length-sort = true
split-on-trailing-comma = false
lines-after-imports = 2
known-first-party = ["api", "migrations", "tests"]

[tool.ruff.lint.mccabe]
max-complexity = 4

[tool.ruff.lint.pep8-naming]
classmethod-decorators = ["pydantic.field_validator", "declared_attr", "sqlalchemy.orm.declared_attr.directive"]

[tool.ruff.lint.pydocstyle]
convention = "google"
ignore-decorators = ["typing.overload"]

[tool.ruff.lint.pylint]
max-args = 4
max-bool-expr = 3
max-branches = 5
max-nested-blocks = 3
max-positional-args = 3
allow-dunder-method-names = ["__tablename__", "__table_args__"]

[tool.ty.src]
exclude = ["backend/migrations/versions"]

[tool.ty.terminal]
output-format = "concise"

[tool.ty.rules]
blanket-ignore-comment = "error"
dynamic-function-decorator-return = "error"
missing-type-argument = "error"
unsound-assignment = "error"
unsound-return = "error"
unsound-yield = "error"
unsupported-dynamic-base = "warn"

[tool.ty.analysis]
strict-equality-semantics = true
strict-generic-narrowing = true

[tool.bandit]
exclude_dirs = ["/tests/", "/migrations/", "/.venv/"]
skips = []

[tool.alembic]
script_location = "%(here)s/backend/migrations"
prepend_sys_path = ["%(here)s/backend"]

[[tool.alembic.post_write_hooks]]
name = "ruff-fix"
type = "module"
module = "ruff"
options = "check --fix REVISION_SCRIPT_FILENAME"

[[tool.alembic.post_write_hooks]]
name = "ruff-format"
type = "module"
module = "ruff"
options = "format REVISION_SCRIPT_FILENAME"

[tool.pytest.ini_options]
asyncio_mode = "auto"
timeout = 3
addopts = "-n auto --disable-socket --allow-hosts=127.0.0.1,localhost --cov --cov-report=term-missing"
testpaths = ["backend/tests"]
pythonpath = ["backend"]
env = ["ENV=testing"]

[tool.coverage.run]
branch = true
source = ["backend"]
omit = ["backend/migrations/*", "backend/tests/*"]

[tool.coverage.report]
fail_under = 95
```
Workspace needed → move `[project]` deps to `backend/pyproject.toml` + members, root keeps `[tool.*]`, add `[tool.uv.workspace] members = ["backend", "lambdas/*"]`, container `uv sync` gets `--package <name>`.

## 3. Backend
Layout + behaviour per AGENTS.md FastAPI / Data / Migrations. Canonical non-obvious pieces:

`backend/api/models/base.py`
```python
NAMING_CONVENTION = {
    "ix": "ix_%(table_name)s_%(column_0_N_name)s",
    "uq": "unique_%(table_name)s_%(column_0_N_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "%(table_name)s_%(column_0_name)s_fkey",
    "pk": "%(table_name)s_pkey",
}


def pg_enum(*, enum_cls: type[BaseEnum]) -> Enum:
    """Native PG enum whose labels are the member values, so DB rows match API strings."""
    return Enum(enum_cls, name=snake_case(text=enum_cls.__name__), values_callable=lambda e: [m.value for m in e])


class BaseModel(SQLModel):
    """Shared columns for every table model."""

    metadata = MetaData(naming_convention=NAMING_CONVENTION)
    # RETURNING on INSERT/UPDATE; without it `updated_at` expires after flush → MissingGreenlet.
    # Subclasses must not redefine __mapper_args__: the dict is replaced, not merged.
    __mapper_args__ = {"eager_defaults": True}

    @declared_attr.directive
    def __tablename__(cls) -> str:
        return snake_case(text=cls.__name__)

    id: int | None = Field(default=None, primary_key=True)
    created_at: datetime | None = Field(default=None, nullable=False, index=True, sa_column_kwargs={"server_default": func.now()})
    updated_at: datetime | None = Field(default=None, nullable=False, sa_column_kwargs={"server_default": func.now(), "onupdate": func.now()})
```
`snake_case` in `api/utils/text.py` keeps acronyms whole (`APIKey` → `api_key`).

`backend/app.py` router loading
```python
def _import_routers(*, application: FastAPI, base_path: str, module_name: str) -> None:
    """Include `module.router` and recurse into `module.registry`."""
    module_path = f"{base_path}.{module_name}"
    module = importlib.import_module(module_path)
    if hasattr(module, "router"):
        application.include_router(module.router, prefix=API_PREFIX)
    if hasattr(module, "registry"):
        for submodule_name in module.registry:
            _import_routers(application=application, base_path=module_path, module_name=submodule_name)
```
Plus `lifespan` → `engine.dispose()`, catch-all `Exception` handler, `app.frontend(...)` outside LOCAL/TESTING. First router: `routers/service.py` → `GET /service/healthcheck` returning `HealthResponse(status: t.Literal["ok"] = "ok")`.

`backend/gunicorn.conf.py`
```python
wsgi_app = "app:create_app()"
bind = "0.0.0.0:8000"
worker_class = "uvicorn_worker.UvicornWorker"
worker_tmp_dir = "/dev/shm"  # ruff: ignore[hardcoded-temp-file]
control_socket_disable = True
errorlog = "-"
timeout = 60
graceful_timeout = 20
keepalive = 65
```

### Migrations
`uv run -- alembic init --template pyproject_async backend/migrations` then delete the generated `[tool.alembic]` duplicate (ours is in step 2) and replace `env.py`:
```python
import typing as t
import asyncio

from alembic import context
from sqlalchemy import Column, pool, text
from sqlalchemy.engine import Connection
from alembic.operations.ops import CreateTableOp, MigrationScript
from sqlalchemy.ext.asyncio import create_async_engine
import alembic_postgresql_enum
from alembic.runtime.migration import MigrationContext

from api.models import BaseModel
from api.settings import settings


MIGRATION_LOCK_ID = 7_341_290_513
TRAILING_COLUMNS = ("created_at", "updated_at")
target_metadata = BaseModel.metadata


def _create_table_ops(*, directives: list[MigrationScript]) -> t.Iterator[CreateTableOp]:
    for script in directives:
        for upgrade_ops in script.upgrade_ops_list:
            yield from (op for op in upgrade_ops.ops if isinstance(op, CreateTableOp))


def _move_timestamps_last(
    _context: MigrationContext, _revision: str | t.Iterable[str | None], directives: list[MigrationScript]
) -> None:
    for op in _create_table_ops(directives=directives):
        op.columns = sorted(op.columns, key=lambda item: isinstance(item, Column) and item.name in TRAILING_COLUMNS)


def run_migrations_offline() -> None:
    """Render SQL to stdout without connecting (`alembic upgrade head --sql`)."""
    context.configure(
        url=settings.DB_URI.unicode_string(),
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()


def _run_migrations(connection: Connection) -> None:
    context.configure(
        connection=connection, target_metadata=target_metadata, process_revision_directives=_move_timestamps_last
    )
    # Session lock, survives commits inside `autocommit_block()`. Must run after
    # `configure()`: an open transaction at configure time makes alembic treat it as
    # external and skip its own commit. Released when the NullPool connection closes.
    connection.execute(text("SELECT pg_advisory_lock(:lock_id)"), {"lock_id": MIGRATION_LOCK_ID})
    with context.begin_transaction():
        context.run_migrations()


async def run_migrations_online() -> None:
    """Apply migrations through a throwaway async engine."""
    engine = create_async_engine(settings.DB_URI.unicode_string(), poolclass=pool.NullPool)
    async with engine.connect() as connection:
        await connection.run_sync(_run_migrations)
    await engine.dispose()


if context.is_offline_mode():
    run_migrations_offline()
else:
    asyncio.run(run_migrations_online())
```
`script.py.mako`: add `import typing as t`, `import sqlmodel`; type `down_revision: str | t.Sequence[str] | None`.

## 4. Frontend
```bash
mkdir frontend && cd frontend
bun x sv create --template minimal --types ts --add prettier eslint vitest="usages:unit,component" tailwindcss="plugins:none" --install bun .
bun add -d @sveltejs/adapter-static @vitest/browser-playwright playwright vitest-browser-svelte prettier-plugin-tailwindcss @types/node
```
Then: `svelte.config`/`vite.config.ts` → `adapter({ fallback: 'index.html' })`, `compilerOptions.runes` forced outside `node_modules`, `server: { port: 8443, strictPort: true, https: <mkcert certs if present>, proxy: { '/api': { target: 'http://localhost:8000', ws: true, xfwd: true } } }`, vitest projects `client` (browser, `src/**/*.svelte.{test,spec}.ts`) + `server` (node), `expect.requireAssertions`. `src/routes/+layout.ts` → `export const ssr = false;`. `package.json` `imports` → `#lib`, `#lib/*`. `bunfig.toml` → `[install] minimumReleaseAge = "7d"`. `.npmrc` → `engine-strict=true`. Prettier: tabs, single quotes, `trailingComma: 'none'`, `printWidth: 100`, plugins svelte + tailwindcss, `tailwindStylesheet: './src/routes/layout.css'`.

`frontend/justfile` (`set quiet`, `default: @just --choose`): `install` (`bun install --frozen-lockfile`) · `fmt` (`bun run format`) · `lint` (`bun run lint && bun run check`) · `audit` (`bun audit`) · `test *args` (`bun run test {{ args }}`) · `clean` (`rm -rf .svelte-kit build`) · `certs` (mkcert into `certs/`) · `dev: certs` (`bun run dev --clearScreen false --logLevel warn`) · `build` (`bun run build`).

## 5. Root `justfile`
`set quiet` · `set lazy` · `mod frontend` · `compose := podman compose, docker compose fallback` · `default: @just --choose`. Sections banner-commented, `[group("lint")]` / `[group("migrations")]` / `[group("containers")]` / `[group("misc")]`, `[parallel]` where independent.

| Recipe | Command |
|---|---|
| `install: frontend::install` | `uv sync --frozen` · `just pre-commit-install` |
| `fmt: frontend::fmt` | `just --fmt --justfile justfile` (+ frontend) · `uv run -- ruff check --fix-only` · `uv run -- ruff format` |
| `lint: frontend::lint ruff ty bandit audit` `[parallel]` | `just --fmt --check --justfile ...` |
| `ruff` | `uv run -- ruff format --check` · `uv run -- ruff check --no-fix` |
| `ty` / `bandit` / `audit: frontend::audit` | `uv run -- ty check` / `uv run -- bandit -c pyproject.toml -r backend -q` / `uv audit --locked` |
| `test *args: (pytest args) (frontend::test args)` `[parallel]` · `pytest *args` | `uv run -- pytest {{ args }}` |
| `pre-commit-install` / `-uninstall` / `-update` / `-run` | `uv run -- pre-commit install --install-hooks` / `uninstall` / `autoupdate` / `run -a --color never` |
| `migration message` / `migration-merge message` / `migration-check` / `migration-up` / `migration-down` | `uv run -- alembic revision --autogenerate -m "{{ message }}"` / `merge -m "{{ message }}" heads` / `check` / `upgrade head` / `downgrade -1` |
| `build` / `up-full` / `up *args` / `down` / `logs *args` `[continue]` / `restart: down up-full logs && down` | `{{ compose }} --profile release build` / `... up -d --build --wait app` / `{{ compose }} up -d --wait {{ args }}` / `... --profile release down` / `trap : INT; ... logs -f {{ args }} \|\| true` |
| `clean: frontend::clean` `[parallel]` | `rm -rf .ruff_cache .pytest_cache .coverage* coverage coverage.xml` + `__pycache__` find |
| `dev: up _dev-servers` · `_dev-servers: backend-dev frontend::dev` `[parallel]` · `backend-dev: migration-up` | `uv run -- uvicorn app:create_app --factory --reload --port 8000 --app-dir backend` |

## 6. `.pre-commit-config.yaml`
`default_install_hook_types: [pre-commit, post-checkout, post-merge, post-rewrite]`. `pre-commit-hooks` v6: `check-ast check-executables-have-shebangs check-shebang-scripts-are-executable trailing-whitespace end-of-file-fixer check-added-large-files check-case-conflict check-merge-conflict check-symlinks check-yaml check-toml check-json (exclude frontend tsconfig) debug-statements check-docstring-first detect-aws-credentials detect-private-key mixed-line-ending`. Local `language: system`, `pass_filenames: false`: `uv-lock` (`uv lock`, on pyproject/lock) · `uv-sync` (`uv sync --locked`, stages post-checkout/merge/rewrite) · `just-fmt` (`just --fmt --check --justfile`) · `ruff` (`uv run --locked -- ruff check`) · `ruff-format` · `ty` · `bandit -c pyproject.toml -r backend -q` · `uv-audit` (`uv audit --locked`, `always_run`) · `frontend-lint` (`bun run --cwd frontend lint`) · `frontend-check` · `bun-audit` (`bun audit --cwd frontend`, `always_run`).

## 7. Containers
`Containerfile` (root, three stages):
```dockerfile
FROM docker.io/oven/bun:<ver>-slim AS frontend-build
WORKDIR /app/frontend
COPY frontend/package.json frontend/bun.lock frontend/bunfig.toml frontend/.npmrc ./
RUN --mount=type=cache,target=/root/.bun/install/cache bun install --frozen-lockfile
COPY frontend/ ./
RUN bun run build

FROM docker.io/library/python:3.15-slim AS backend-deps
WORKDIR /app
ENV UV_PROJECT_ENVIRONMENT=/opt/venv UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
COPY --from=ghcr.io/astral-sh/uv:<ver> /uv /usr/local/bin/uv
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-default-groups

FROM docker.io/library/python:3.15-slim AS backend
EXPOSE 8000
WORKDIR /app/backend
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH=/opt/venv/bin:$PATH ALEMBIC_CONFIG=/app/pyproject.toml
RUN useradd --uid 1000 --user-group --no-create-home app
COPY --from=backend-deps /opt/venv /opt/venv
COPY pyproject.toml entrypoint.sh /app/
COPY backend/ ./
COPY --from=frontend-build /app/frontend/build ./frontend
USER app
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["gunicorn", "--config", "gunicorn.conf.py"]
```
Pin image tags to exact versions; `UV_PYTHON_DOWNLOADS=never` means base image minor must satisfy `requires-python`.

`entrypoint.sh`: `#!/bin/sh` · `set -eu` · `alembic upgrade head` · `exec "$@"` (chmod +x).

`.dockerignore`: `.git **/.venv **/.ruff_cache **/.pytest_cache **/.coverage* **/coverage **/coverage.xml **/__pycache__ **/*.py[cod] **/.env* backend/tests frontend/node_modules frontend/.svelte-kit frontend/build frontend/certs compose.yml *.md`.

`compose.yml`: `db` (`postgres:<ver>-alpine`, env from root `.env` via `${POSTGRES_USER:?set in root .env}`, port `127.0.0.1:5433:5432`, volume, `pg_isready` healthcheck) · `app` (`profiles: [release]`, `build: context . dockerfile Containerfile`, `ENV: dev`, `DB_URI: postgresql+asyncpg://...@db:5432/...`, port `127.0.0.1:8001:8000`, `depends_on: db: condition: service_healthy`, healthcheck `python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/api/service/healthcheck', timeout=2)"`).

## 8. Env + git
Root `.env.example`: `POSTGRES_USER POSTGRES_PASSWORD POSTGRES_DB`. `backend/.env.example`: `ENV=local DB_ECHO=false DB_POOL_SIZE=5 DB_MAX_OVERFLOW=5 DB_URI=postgresql+asyncpg://...@localhost:5433/...`.
`.gitignore`: `.DS_Store .venv/ *.py[cod] __pycache__/ .env .env.* !.env.example .ruff_cache/ .pytest_cache/ .coverage* coverage/ coverage.xml frontend/node_modules/ frontend/.svelte-kit/ frontend/build/ frontend/certs/`.

## 9. Finish
```bash
uv lock && just install && just fmt && just lint && just up && just migration-up && just test
```
