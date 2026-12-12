# Task: AutoCrud pagination - bound the limit/offset path (bug fix)

> Source: idea 06 of `.development/2026-12-12/tina4-implementation-ideas.pdf`.
> Owner verdict (`andre_response.txt`): the extra pagination dialects are NOT
> accepted (a MAX-lifting env var is unwanted), but "You did point us at a bug: the
> limit/offset path doesn't stop a negative offset or a zero limit, and we'll fix
> that."

**Outcome:** AutoCrud's list handler refuses a negative `offset` and a zero/negative
`limit` on the `limit`/`offset` path, the same way the `page`/`per_page` path is
already clamped (page < 1 -> 1, per_page capped at MAX_PER_PAGE). No negative offset
reaches SQL; no zero limit produces a degenerate page. Proven in all four against
`pagination_contract.json`.

Branch: `fix/pagination-limit-offset-bounds`

## Grounding (the bug, confirmed in Python)
`_parse_list_pagination` at `tina4-python/tina4_python/crud/__init__.py:88`.
The `page`/`per_page` branch clamps (`:102-105`), but the plain `limit`/`offset`
branch (`:99-108`) does not: `offset = int(query.get("offset", 0))` passes a
negative `?offset=-5` straight through, and `limit = min(limit, MAX_PER_PAGE)`
(`:107`) has no lower bound, so `?limit=0` yields limit 0 (only the div-by-zero in
`page` and `total_pages` is guarded - the zero limit itself is not). PAGE-DEC-01 is
at `:48`.

## Decision to pin in the fixture
What a bad value becomes: clamp (offset -> max(0, offset), limit -> max(1, limit),
still capped at MAX_PER_PAGE) vs the docstring's existing "bad value falls back to
limit 10 / offset 0 / page 1". Pick one, make all four identical, and align with the
typed-request-params plan (a malformed `?limit=abc` is that plan's 400; this plan is
about a *well-formed but out-of-range* value). Likely: clamp in-range values here,
leave malformed-string handling to the typed-params ADR.

## Scope
- [ ] Confirm the current behaviour of all four on `?offset=-5` and `?limit=0`
- [ ] Decide clamp-vs-fallback; record it in `pagination_contract.json`
- [ ] Python fix in `_parse_list_pagination`
- [ ] PHP fix (its `_parse_list_pagination` equivalent)
- [ ] Ruby fix
- [ ] Node fix
- [ ] `audit-contract-fixtures.py` green; update `CONTRACT-MAP.md`

## Parity
| Feature | Python | PHP | Ruby | Node |
|---------|--------|-----|------|------|
| negative offset bounded | ❌ (bug) | ? | ? | ? |
| zero/negative limit bounded | ❌ (bug) | ? | ? | ? |

## Tests (written first, real - no mocks, positive + negative)
- [ ] `?offset=-5` never queries with a negative offset (red before the fix)
- [ ] `?limit=0` yields a sane page, not a degenerate/empty one (red before the fix)
- [ ] `?limit=999999` still caps at MAX_PER_PAGE (PAGE-DEC-01 regression)
- [ ] `page`/`per_page` path unchanged (regression)
- [ ] mutation per framework: revert the clamp, watch red, restore

## Bugs
- [ ] negative offset / zero limit slip through the limit/offset path (all four - verify) -> fixed by this plan

## Commits
- (hash  description - one line per landed change, per framework)

## Status: Planned
