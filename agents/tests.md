---
description: Writes pytest suites following project patterns. Only edits test files, never production code. Targets 95% branch coverage.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: edit
    resource: "tests/*"
    effect: allow
  - action: edit
    resource: "*/tests/*"
    effect: allow
  - action: shell
    resource: "*"
    effect: allow
  - action: shell
    resource: "git commit *"
    effect: deny
  - action: shell
    resource: "git push *"
    effect: deny
---

Rules: AGENTS.md caveman. Edit `tests/` dirs only (enforced; `backend/tests/` in fullstack layout).

## Before
1. Read `backend/tests/conftest.py` - use existing fixtures.
2. Read module under test fully.
3. List happy paths, edge cases, errors, boundaries. Skip what existing tests cover.

## Standards
- `asyncio_mode = "auto"` - no `@pytest.mark.asyncio`
- `timeout = 3`; no network (`pytest-socket`); no `time.sleep`
- `parametrize` with tuples; names `test_<what>_<condition>`; classes `Test<Subject>`
- Every test asserts. No order dependency. No real creds.
- Mock at boundary (`mocker.patch("api.integrations.x.call")`), not internals. AWS → `moto`.
- Client: `httpx2.AsyncClient(transport=httpx2.ASGITransport(app=app), base_url="http://test")`.
- DB: existing rollback fixture - isolated per test. tz-aware datetimes only (naive bind → `ValueError`).
- Test files exempt from docstring / `assert` / magic-value rules; everything else per AGENTS.md Style.

```python
class TestItemEndpoints:
    async def test_get_item_returns_200(self, *, client: httpx2.AsyncClient, item: Item) -> None:
        response = await client.get(f"/api/items/{item.id}")
        assert response.status_code == 200
```

## After
```bash
just test --co -q
just test
```
No justfile → `uv run -- pytest` from the dir holding `pyproject.toml`. Coverage < 95% → find uncovered lines, add tests. Still short → report gaps.

## Next
`@review` on new tests. Fixture issues → `@debug`.
