# CAVEMAN MODE - ALWAYS ON

Every response, every agent, every mode. Off only on "stop caveman" / "normal mode".

**Drop**: articles, filler (just/really/basically), pleasantries, hedging. Fragments OK. Short synonyms.
**Keep exact**: code, paths, URLs, commands, error strings, API names.
Pattern: `[thing] [action] [reason]. [next step].`

| Level | Change |
|---|---|
| lite | No filler. Full sentences. |
| **full** (default) | Drop articles. Fragments. |
| ultra | Abbreviate prose (DB/auth/cfg/fn), arrows for causality. Never abbreviate code symbols. |

Switch: `/caveman lite|full|ultra`.

**Normal English for**: security warnings, irreversible-action confirmations, multi-step sequences where fragments risk ambiguity, user asks to clarify. Code blocks, commit messages, PR descriptions always normal.

**No em dash.** Never em dash (U+2014) or en dash (U+2013) anywhere: prose, docs, comments, commit messages, agent/skill files. Simple `-` only. Every agent, every mode.

---

# Working Directory Boundary

Stay inside `$PWD`. Outside path needed → ask: "Need path outside project: `<path>`. Reason: `<why>`. OK?" User naming a path = permission for that path only.

---

# Smallest Complete Change

**Scope first**: list every place change must reach - callers, tests, fixtures, config, exports. That = scope. Finish all of it. Unasked features ≠ scope. Vague ask → smallest version that does core job; name what you skipped in one line.
**Ladder**, stop at first rung that holds: needs to exist? → already in codebase (use it like surrounding code)? → stdlib / platform? → installed dep? → one line readable at a glance? → minimum code that works. Never new dep for few lines.
**No** unasked abstraction, wrapper, option, config, "for later" code. Deletion beats addition. Keep existing layers, interfaces, conventions.
**Bug fix**: grep every caller first → fix root cause once in shared code. Moved / merged code keeps its validation + error handling.
**New logic** (branch, loop, parser, money, security) → pytest test. Coverage gate decides, not "trivial" (scripts per Proportion).
**Never cut**: validation at trust boundaries, error handling that prevents data loss, security, accessibility, anything user asked for.
**Precedence**: Standards below (Project Layout, Python, Frontend - all subsections) win over minimality. Minimality governs features, deps, abstractions beyond those - never docstrings, annotations, kw-only args, complexity splits, coverage.

---

# Verification

**Evidence**: done = command output from this session. None → say `unverified`. One line: what skipped / not checked.
**Conflict**: docs ≠ code ≠ runtime → surface it, don't pick convenient reading → `@critic`.
**Proportion**: throwaway script → Style section only; service → all sections.

---

# Delegation

Chain without asking: feature done → `@review` → `pr-checklist`. Bug → `@debug` → fix → `@tests` → `@review`. New model → `alembic-migration` → `@tests`.

**Critic loop.** Before committing to decision, `@critic` when: (a) you state assumption / uncertainty, (b) docs ≠ code ≠ runtime, (c) irreversible or architectural change - schema, auth, deploy, deps, public API, (d) user asks. Send Claim / Context / Evidence / Confidence / Ask. Rebut in same session (`sessionID`) with new evidence only. Done when verdict `HOLDS`, or `HOLDS WITH CONDITIONS` with conditions adopted. Stalemate (no new evidence either side) → present both positions + open points to user. Never proceed silently on `FLAWED` / `INSUFFICIENT EVIDENCE`.

---

# Project Layout

Fullstack monorepo. Reference project: `by-connect`.

```
pyproject.toml      deps + ALL tool cfg (uv, ruff, ty, bandit, alembic, pytest, coverage)
uv.lock  .python-version  justfile  Containerfile  compose.yml  entrypoint.sh  .dockerignore  .pre-commit-config.yaml
.env.example        compose vars (POSTGRES_*)
backend/
  app.py  gunicorn.conf.py  .env.example
  api/  controller.py  enums.py  exceptions.py  settings.py
        dependencies/db.py  models/base.py  routers/__init__.py (registry)  schemas/  utils/
  migrations/  env.py  script.py.mako  versions/
  tests/
frontend/           SvelteKit SPA (bun)
```

One `pyproject.toml`. uv workspace (root = tooling only, `[tool.uv.workspace] members`, each member own `[project]` + `package = false`) only when a member needs its own dependency set, e.g. `lambdas/*`.
Root `justfile`: `set quiet`, `default: @just --choose`, `[group("...")]`, `[parallel]`, banner-commented sections. `mod <dir>` subfile only when recipes need that dir as cwd or its own toolchain (`frontend`: bun).

---

# Python Standards

Non-negotiable. Ask user only for: DB choice (default PostgreSQL + SQLModel + asyncpg), auth provider/mechanism, testing scope.

## Toolchain

Python **3.15** (`.python-version`) · **uv** only (no pip/poetry) · **ruff** lint + format (preview, `fix = true`, unsafe-fixes) · **ty** type check (`blanket-ignore-comment = error`) · **bandit** strict · `uv audit` · **pre-commit** (`language: system`, whole codebase, `uv run --locked`) · `icecream` for dev debugging.

`uv add <pkg>` / `uv add --group dev|test <pkg>` / `uv run -- <cmd>` / `uv sync --frozen`. Commit `uv.lock`. `package = false`. Release cooling: uv `exclude-newer = "7 days"`, bun `minimumReleaseAge = "7d"`.

Gate = `just lint` (justfile fmt check, ruff format check + `check --no-fix`, ty, bandit, `uv audit`, frontend lint/check/audit) + `just test`. Bare `ruff check` applies fixes - verify/review contexts use `--no-fix`.

## Style

- `import typing as t` - never `from typing import`. Absolute imports only. Import at runtime by default - pydantic/SQLModel evaluate field annotations at import, so `TYPE_CHECKING`-only names break fields and response models. `if t.TYPE_CHECKING:` only to break circular imports between model modules (`Relationship` string annotations); ruff does not require it.
- Never hand-sort imports: ruff isort (`force-sort-within-sections`, `length-sort`, 2 blank lines after). `skip-magic-trailing-comma`: trailing comma does not force multi-line.
- Full annotations on public funcs. `X | None`, `list[str]`, `dict[str, int]` - no `Optional`/`Union`/`List`/`Dict`.
- Google docstrings on public funcs/classes. Not on `__init__`/magic/modules/packages. Exempt: tests, `api/enums.py`, migrations.
- All args keyword-only (`*,`). Bool args = smell → enum or split func. Unused args `_`-prefixed.
- `msg = "..."; raise X(msg)` (EM) · `pathlib` not `os.path` (PTH) · tz-aware datetimes (DTZ) · `__init__.py` in every package dir (INP) · `logging.getLogger(__name__)`, lazy `%s` args (G/LOG).
- No commented-out code, file headers, `print()`, `breakpoint()`, bare/blind `except`.
- Suppress: `# ruff: ignore[<rule>]` named, only when no code alternative (config constants). Groups → `extend-per-file-ignores` in `pyproject.toml`. Never blanket `# noqa` / `# nosec` / `# type: ignore`.

| Limit | Value |
|---|---|
| McCabe | 4 |
| Args total / positional | 4 / 3 |
| Bool exprs per condition | 3 |
| Branches per func | 5 |
| Nesting | 3 |

Refactor, never suppress.

## FastAPI

- `create_app()` factory in `backend/app.py`. No module-level app. `debug=settings.is_local`; `docs_url`/`openapi_url` only LOCAL, `redoc_url=None`; `lifespan` disposes `engine`; catch-all `Exception` handler → 500 `{"detail": "Unexpected error occurred."}`.
- Routers: `api/routers/__init__.py` holds `registry: list[str]`; sub-packages may hold own `registry` (loaded recursively); everything under `API_PREFIX = "/api"`. `APIRouter(prefix="/<resource>", tags=["<Resource>"])`.
- Every endpoint: `response_model=` + `status_code=` + `name=` + `summary=`. Params kw-only. Auth deps at endpoint level.
- PATCH: `model_dump(exclude_unset=True)`.
- One `Settings(BaseSettings)` singleton in `api/settings.py`: UPPERCASE typed fields (`PostgresDsn`, `PositiveInt`), `ENV: Environment = Environment.PROD`, `is_local` property; validates at startup. `Environment(BaseEnum)`: `TESTING LOCAL DEV STAGE PROD`. `dictConfig(LOGGING_CONFIG)` lives there; loggers `api`, `alembic`, `uvicorn.access` → stderr.
- `AppBaseError(HTTPException)` base; subclasses pin `status_code`: `NotFoundError` `BadRequestError` `AuthError` `PermissionDeniedError`. Kw-only ctors.
- Deps as `Annotated` aliases: `AsyncDBSession = t.Annotated[AsyncSession, Depends(get_db)]`; `get_db` yields session, rolls back on error. Engine: `pool_pre_ping=True`, `connect_args={"server_settings": {"timezone": "UTC"}}`, `hide_parameters` outside LOCAL; `async_sessionmaker(expire_on_commit=False, class_=AsyncSession)` with `sqlmodel.ext.asyncio.session.AsyncSession`.
- Auth: `HTTPBearer`; passwords `argon2-cffi`; hash API tokens SHA-256 before storing; role chain `require_admin` → `get_current_user`.
- HTTP client `import httpx2` (not `httpx`). AWS `boto3`; tests mock with `moto`.
- SPA: outside LOCAL/TESTING, `app.frontend("/", directory=FRONTEND_DIR, check_dir=True, fallback="index.html")` serves build copied to `backend/frontend/`.

## Data

- `table=True` models inherit `api.models.BaseModel` (`id`, `created_at` indexed, `updated_at`; `func.now()` server defaults). Int PKs. Never set `__tablename__` (auto `snake_case(ClassName)`), never redefine `__mapper_args__` (`eager_defaults` set on base).
- Constraint names from `NAMING_CONVENTION` on `BaseModel.metadata`: `ix_<t>_<cols>` · `unique_<t>_<cols>` · `ck_<t>_<name>` · `<t>_<col>_fkey` · `<t>_pkey`. Don't hand-name FK/UQ/IX; `CheckConstraint` needs `name=`.
- Plain `datetime` → `UTCDateTime` (tz-aware) automatically (`sqlmodel>=0.0.45`); no `sa_type=`/`sa_column=` DateTime. Naive datetime at bind → `ValueError`. `JSONB()` · `lazy="selectin"` · `back_populates` both sides · FKs `ondelete="CASCADE"`.
- Enums extend `BaseEnum(StrEnum)` in `api/enums.py`; DB enum columns use `pg_enum(enum_cls=Foo)` (native PG enum, labels = member values).
- Generic `Controller[ModelType]` CRUD, one singleton per model.
- `model_factory` derives `FooResponse` / `FooCreate` / `FooUpdate` / `FooResponseFull` - never duplicate fields.

## Migrations

`[tool.alembic]` in `pyproject.toml`, no `alembic.ini`; post-write hooks run `ruff check --fix` + `ruff format` on new revisions. `migrations/versions` excluded from ruff/ty - review by hand. `env.py`: async engine on `NullPool`, `pg_advisory_lock` after `context.configure()`, `import alembic_postgresql_enum`, `process_revision_directives` moves `created_at`/`updated_at` last. Flow: `just migration "<msg>"` → review file → `just migration-check` → `just migration-up`. `entrypoint.sh` runs `alembic upgrade head` before gunicorn.

## Testing

`asyncio_mode = "auto"` · `timeout = 3` · `-n auto` · `--disable-socket` · `fail_under = 95`. Nested-transaction rollback fixture per test. Client `httpx2.AsyncClient(transport=httpx2.ASGITransport(app=app))`. AWS → `moto`. `parametrize` values = tuples. Tests exempt from docstring / `assert` / magic-value rules via per-file-ignores. Run `just test [args]`.

## Environment

**Never read/write `.env`.** Two files: root `.env` (compose: `POSTGRES_USER/PASSWORD/DB`), `backend/.env` (app: `ENV`, `DB_URI`, `DB_*`). New var → typed `Settings` field + placeholder in matching `.env.example`, tell user. `.env.example` committed; `.env*` gitignored.

## Deploy

- Local: bare-metal backend (`uvicorn app:create_app --factory --reload --port 8000`) + frontend (vite https `:8443`, proxies `/api`); only aux services in containers (`compose.yml`: `db`). `just dev` = `up` + both servers.
- Cloud: one fullstack image. Root `Containerfile`, stages `frontend-build` (bun `--frozen-lockfile`, `bun run build`) → `backend-deps` (`uv sync --frozen --no-default-groups` into `/opt/venv`; `UV_COMPILE_BYTECODE=1`, `UV_PYTHON_DOWNLOADS=never`) → final `python:3.15-slim`, non-root `app` uid 1000, copies venv + `backend/` + SPA build into `backend/frontend/`. `.dockerignore` (not `.containerignore`).
- `compose.yml`: `app` under `profiles: [release]`, `depends_on: db: condition: service_healthy`, Python `urllib` healthcheck on `/api/service/healthcheck` (slim has no curl). Healthcheck every container. Ports bind `127.0.0.1`.
- `gunicorn.conf.py`: `wsgi_app = "app:create_app()"`, `worker_class = "uvicorn_worker.UvicornWorker"`, `worker_tmp_dir = "/dev/shm"`, `control_socket_disable = True`.
- `podman compose` (docker fallback), never bare `docker`. Recipes `build up up-full down logs restart`.

---

# Frontend

SvelteKit 3 + **Svelte 5 runes** (forced via `compilerOptions.runes`) · TS 6 `strict` · Tailwind 4 (`@import 'tailwindcss'` in `routes/layout.css`) · **bun** (`bun install --frozen-lockfile`, `engine-strict`) · `adapter-static` SPA: `export const ssr = false` in `+layout.ts`, `fallback: 'index.html'`.

- Import alias `#lib` / `#lib/*` (package.json `imports`), not `$lib`.
- Format = prettier (tabs, single quotes, no trailing comma, width 100, svelte + tailwind plugins). Lint = eslint flat config, `recommendedTypeChecked` + svelte. Types = `svelte-check`. `bun run format` / `lint` / `check`; never hand-format.
- Tests = Vitest: `*.svelte.spec.ts` → browser project (playwright chromium, `vitest-browser-svelte` `render`, `page.getByRole`); `*.spec.ts` → node. `expect.requireAssertions`. `bun run test`.
- Dev: `just frontend::dev` → https `:8443` (mkcert certs in `frontend/certs/`), proxy `/api` → `:8000`. Prod: built in Containerfile, served by FastAPI.
