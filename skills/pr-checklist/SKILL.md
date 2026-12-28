---
name: pr-checklist
description: Pre-merge gate - lint, types, tests, coverage, security, migration safety, commit hygiene. Load when preparing a PR.
---

All pass or explicitly noted.

## 1. Quality
```bash
just lint
just test
```
`just lint` = justfile fmt check · `ruff format --check` · `ruff check --no-fix` · `ty check` · `bandit -c pyproject.toml -r backend -q` · `uv audit --locked` · frontend `bun run lint` + `bun run check` + `bun audit`. Never bare `ruff check` here (`fix = true` rewrites files, violations vanish from output).
Exit 0. Coverage ≥ 95%. No unexplained skips. Suppressions only named `# ruff: ignore[<rule>]` with no code alternative; no blanket `# noqa` / `# nosec` / `# type: ignore`.

## 2. Types
Full annotations on new public funcs. No `Any` w/o reason. `X | None`. Runtime imports; `TYPE_CHECKING` only for circular model imports. `ty check` clean, no new `# ty: ignore`.

## 3. Migrations
`just migration-check` clean · `upgrade head` on clean DB · `downgrade -1` + `upgrade head` round-trip · names match `NAMING_CONVENTION` · FKs CASCADE · no NOT NULL w/o `server_default` · big-table index CONCURRENTLY.

## 4. Security
No hardcoded secrets · no raw SQL strings · auth on new endpoints · no `print` · `uv audit --locked` + `bun audit` clean · `.env*` untouched.

## 5. Commits
Conventional Commits · rebased, no merge/WIP/fixup · atomic.

## 6. Description
```markdown
## Summary
## Changes
## Testing
## Notes
```

## 7. `just lint && just test` → green → open PR.
