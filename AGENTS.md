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
**Precedence**: Python Standards below (all subsections) win over minimality. Minimality governs features, deps, abstractions beyond those - never docstrings, annotations, kw-only args, complexity splits, coverage.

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

# Python Standards

Non-negotiable. Ask user only for: DB choice (default PostgreSQL + SQLModel + asyncpg), auth provider/mechanism, testing scope.

## Toolchain

Python **3.14** (`.python-version`) · **uv** only (no pip/poetry) · **ruff** lint + format (preview, unsafe-fixes) · **bandit** strict, no `# nosec` · **pre-commit** · `icecream` for dev debugging.

`uv add <pkg>` / `uv add --dev <pkg>` / `uv run -- <cmd>` / `uv sync --frozen`. Commit `uv.lock`. `package = false` for services.

## Style

- `import typing as t` - never `from typing import`. Absolute imports only. Type-only imports under `if t.TYPE_CHECKING:`.
- Full annotations on public funcs. `X | None`, `list[str]`, `dict[str, int]` - no `Optional`/`Union`/`List`.
- Google docstrings on public funcs/classes. Not on `__init__`/magic/modules.
- All args keyword-only (`*,`). Bool args = smell → enum or split func.
- No commented-out code, file headers, `print()`, `breakpoint()`, bare `except:`.

| Limit | Value |
|---|---|
| McCabe | 4 |
| Args total / positional | 4 / 3 |
| Bool exprs per condition | 3 |
| Branches per func | 5 |
| Nesting | 3 |

Refactor, never suppress.

## FastAPI

- `create_app()` factory. No module-level app. `debug=True` only LOCAL.
- Every endpoint: `response_model=` + `status_code=`. Params kw-only. Auth deps at endpoint level.
- PATCH: `model_dump(exclude_unset=True)`.
- Router `registry` list in `api/routers/__init__.py`.
- One `Settings(BaseSettings)` singleton; typed fields (`PostgresDsn`, `AnyHttpUrl`); validates at startup.
- `AppBaseError(HTTPException)` base; subclasses pin `status_code`.
- Deps as `Annotated` aliases: `AsyncDBSession = t.Annotated[AsyncSession, Depends(get_db)]`.
- Auth: `HTTPBearer`; hash tokens SHA-256 before storing; role chain `require_admin` → `get_current_user`.

## Data

- `table=True` models inherit `BaseModel` (`id`, `created_at`, `updated_at`). Int PKs.
- `DateTime(timezone=True)` · `JSONB()` · `lazy="selectin"` · `back_populates` both sides.
- FKs + constraints explicitly named, `ondelete="CASCADE"`. Enums extend `BaseEnum(StrEnum)`.
- Generic `Controller[ModelType]` CRUD, one singleton per model.
- `model_factory` derives `FooResponse` / `FooCreate` / `FooUpdate` / `FooResponseFull` - never duplicate fields.

## Testing

`asyncio_mode = "auto"` · `timeout = 3` · `-n auto` · `--disable-socket` · `fail_under = 95`. Nested-transaction rollback fixture per test.

## Environment

**Never read/write `.env`.** Add typed field to `Settings` + placeholder to `.env.example`, tell user. `.env.example` committed; `.env` gitignored.

## Deploy

Multi-stage Containerfile (builder `uv sync --frozen --no-dev` → non-root final). `podman`, not docker. Healthcheck every container. `gunicorn` + `UvicornWorker` prod. CI: ruff + bandit + tests. `justfile` (`just`, not make): `install fmt lint test check clean`.
