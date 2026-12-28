---
name: alembic-migration
description: Alembic migration workflow - autogenerate, naming convention, enum changes, big-table indexes, reversibility. Load when changing SQLModel models or schema.
---

Config = `[tool.alembic]` in `pyproject.toml`, no `alembic.ini`. Run through `just` recipes (correct cwd/config) or `uv run -- alembic` from the dir holding `pyproject.toml`; elsewhere pass `-c <path>/pyproject.toml`.

## Pre-flight
- `migrations/env.py` imports every model package (missing model → empty migration). `api.models.__init__` re-exports all.
- `env.py` has `import alembic_postgresql_enum`, `pg_advisory_lock`, `_move_timestamps_last` (see `new-fastapi-project`).
- `uv run -- alembic current && uv run -- alembic history --verbose`
- Model type `datetime` → `UTCDateTime` (`sqlmodel>=0.0.45`); no `sa_type=`/`sa_column=` DateTime.

## Generate
`just migration "<slug>"` - snake_case imperative, e.g. `add_items_table`. Post-write hooks run `ruff check --fix` + `ruff format` on the file; `migrations/versions` is excluded from `just lint`, so review by hand.

## Review generated file
- Names come from `NAMING_CONVENTION` on `BaseModel.metadata`: `ix_<t>_<cols>` · `unique_<t>_<cols>` · `ck_<t>_<name>` · `<t>_<col>_fkey` · `<t>_pkey`. `None` or ad-hoc name → model bypassed convention (hand-named constraint, `CheckConstraint` without `name=`).
- `created_at`/`updated_at` last in `create_table` (directive processor); `server_default=sa.text("now()")`.
- Enum columns: `sa.Enum(..., name="<snake_enum>")` with values as labels (`pg_enum`); enum change → `sync_enum_values`, never raw `ALTER TYPE`.
- `downgrade()` exact inverse. Never `pass`; `raise NotImplementedError` if truly unsafe.
- Every FK `ondelete="CASCADE"`.
- Rename detected as drop+add → replace with `op.alter_column(..., new_column_name=...)`.
- `ADD COLUMN NOT NULL` on populated table → `server_default` or two-phase (nullable → backfill → NOT NULL).
- Big-table index:
```python
with op.get_context().autocommit_block():
    op.create_index("ix_items_company_id", "items", ["company_id"], postgresql_concurrently=True)
```
- `import typing as t`, `import sqlmodel` present (template); no `from typing import`.

## Apply
`just migration-check` (`alembic check`, models vs head drift) → `just migration-up` → `uv run -- alembic current` → `just test`.
Round-trip before PR: `just migration-down && just migration-up`.
Divergent heads → `just migration-merge "<slug>"`.

## Runtime
Container `entrypoint.sh` runs `alembic upgrade head` before gunicorn; advisory lock serialises concurrent replicas. Offline SQL: `uv run -- alembic upgrade head --sql`.
