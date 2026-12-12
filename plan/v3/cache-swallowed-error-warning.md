# Task: Cache - warn on each swallowed backend error

> Source: idea 07 of `.development/2026-12-12/tina4-implementation-ideas.pdf`.
> Owner verdict (`andre_response.txt`): fail-open is already the behaviour (a failed
> get is a miss; an unreachable Redis falls back to file; clearing uses SCAN not KEYS
> per ADR-0031). "What we'd take is a warning for each swallowed error, because right
> now they pass without a word."

**Outcome:** every cache operation that swallows a backend error to stay fail-open
(`get` -> miss, `set` -> no-op, `delete` -> 0/False, `exists` -> False) first logs a
warning naming the operation and the error, so a silently-degrading cache is visible
in the logs. Fail-open behaviour itself is unchanged (an op NEVER raises to the
caller). Proven in all four against `cache_contract.json`.

Branch: `feature/cache-swallowed-warning`

## Grounding (the silent swallows, confirmed in Python)
`tina4-python/tina4_python/cache/__init__.py`. The construction-time fallback
already logs (module docstring `:26`), but the per-op swallows are silent: the real
Redis client's `get` catches at `:360` and returns a miss, `set` catches at `:383`
(`pass`), `delete` catches at `:396` - none emits a log line. Use `Log.warning`
(message + kwargs; do not hand-build a string). Keep the warnings cheap and
rate-sane (a hard-down backend must not flood - consider log-once-per-window if the
contract allows, else one per op is acceptable and simplest).

## Grounding (contract)
- Fixture: `plan/v3/fixtures/cache_contract.json`.
- Decisions: ADR-0031 (SCAN not KEYS on clear), ADR-0020 (credential-keyed response cache).

## Scope
- [ ] List every swallow point across the four frameworks' cache layers
- [ ] Decide per-op-vs-windowed warning; record it in `cache_contract.json`
- [ ] Python: add `Log.warning` at each swallow (get/set/delete/exists, clear path)
- [ ] PHP port
- [ ] Ruby port
- [ ] Node port
- [ ] `audit-contract-fixtures.py` green; update `CONTRACT-MAP.md`

## Parity
| Feature | Python | PHP | Ruby | Node |
|---------|--------|-----|------|------|
| warn on swallowed get/set/delete error | ❌ (silent) | ? | ? | ? |

## Tests (written first, real - no mocks, positive + negative)
- [ ] a real backend error on get -> still a miss AND a warning is logged
- [ ] a real backend error on delete -> still fail-open AND a warning is logged
- [ ] a genuine cache miss (no error) logs NOTHING (not an error path)
- [ ] the op never raises to the caller (fail-open regression)
- [ ] mutation per framework: remove the warning, assert the test goes red
- Note: no mocks - drive a real Redis/Valkey then make it unreachable mid-test to
  trigger the genuine swallow (per the no-mock floor and TINA4_REQUIRE_SERVICES).

## Bugs
- [ ] (log here as [ ])

## Commits
- (hash  description - one line per landed change, per framework)

## Status: Planned
