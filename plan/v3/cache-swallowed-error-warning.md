# Task: Cache - warn on each swallowed backend error

> Source: idea 07 of `.development/2026-12-12/tina4-implementation-ideas.pdf`.
> Owner verdict (`andre_response.txt`): fail-open is already the behaviour (a failed
> get is a miss; an unreachable Redis falls back to file; clearing uses SCAN not KEYS
> per ADR-0031). "What we'd take is a warning for each swallowed error, because right
> now they pass without a word."

**Outcome:** a Redis/Valkey cache operation that swallows a live backend error to stay
fail-open (`get` -> miss, `set` -> no-op, `delete` -> 0/False, `clear` -> partial) first
logs a warning naming the operation, so a silently-degrading cache is visible in the
logs. Fail-open behaviour itself is unchanged (an op NEVER raises to the caller); a
genuine miss logs nothing. Proven in all four against `cache_contract.json`.

**Scope decision (recorded here and in the fixture):** this landed for **Redis/Valkey
only**. Memcached, MongoDB and File are a tested follow-up - the base-class warn helper
is in place for them, but they were excluded from this change because none offers a
clean, deterministic swallow-vehicle equivalent to Redis's `WRONGTYPE` (the memcached
funnel fires the same catch several times per op and emits probe noise, and there is no
single typed error reply to surface). Separately, **PHP's Mongo cache does not fail-open
per operation at all - it propagates** - which is a different parity gap (fail-open
itself, not the missing warning); raised for the owner rather than papered over here.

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
- [x] List every swallow point across the four frameworks' cache layers
- [x] Decide the warning shape (per-op, Redis/Valkey scope); record it in `cache_contract.json`
- [x] Python: `Log.warning` at the Redis/Valkey swallows (get/set/delete, clear/stats walk, raw-path error reply)
- [x] PHP port
- [x] Ruby port
- [x] Node port
- [x] `audit-contract-fixtures.py` green (cache 10/10); update `CONTRACT-MAP.md`

## Parity
| Feature | Python | PHP | Ruby | Node |
|---------|--------|-----|------|------|
| warn on swallowed Redis/Valkey get/set/delete/clear error | ✅ | ✅ | ✅ | ✅ |
| raw RESP transport surfaces the `-` error reply it used to drop | ✅ | ✅ | n/a (driver only) | ✅ (already an Error) |

## Tests (written first, real - no mocks, positive + negative)
- [x] a real backend error on get (live WRONGTYPE) -> still a miss AND a warning is logged
- [x] a genuine cache miss (no error) logs NOTHING (not an error path)
- [x] the op never raises to the caller (fail-open regression)
- [x] mutation per framework: remove the warning, assert ONLY the logged case goes red
- Note: no mocks - a second real client plants a list at the cache's own key, and the
  string GET then draws a genuine WRONGTYPE reply the backend swallows to a miss. The
  raw RESP transport (PHP/Ruby default) decoded that `-` reply to null before any catch,
  so it was taught to surface the reply via an optional out-collector - fail-open and the
  null return are unchanged, the warning is added. Node's RESP client already returns the
  `-` reply as an Error object.

## Bugs
- [x] Raw RESP transport dropped the `-ERR`/`WRONGTYPE` reply to null at the codec layer
  (Python `_resp_read`, PHP `respRead`, Ruby `resp_read`), so a driver-less client swallowed
  a genuine backend error with no vehicle to warn on. Fixed: each raw reader takes an optional
  error out-collector and `*_command` warns when it is populated. Covered by the raw-path leg
  of the new test (PHP/Ruby run the raw path by default - ext-redis/redis-gem absent).
- [ ] (owner decision) **PHP Mongo cache does not fail-open per operation - it propagates.**
  This is a separate parity gap from the warning (fail-open itself, not the missing log). Raised
  in `DECISIONS-PENDING-REVIEW.md` for the owner; not fixed in this change.
- [ ] (follow-up) Memcached / MongoDB / File swallow-warnings - base-class helper is in place;
  excluded here for want of a deterministic swallow-vehicle. A separate tested change.

## Commits
- tina4-python   eaab8d54  warn on swallowed Redis/Valkey backend error + raw-path error surfacing + real-WRONGTYPE test
- tina4-php      0d10d854  (same, PHP)
- tina4-ruby     4b297ba   (same, Ruby)
- tina4-nodejs   a55bdce6  (same, Node)
- tina4-documentation  (this branch)  fixture invariant LOG? cache_contract.json + CONTRACT-MAP + plan

## Status: Complete (Redis/Valkey; Memcached/Mongo/File follow-up, PHP-Mongo fail-open raised for owner)
Verified 2026-12-13 on the lab (clean-LF WSL clones, real Redis 127.0.0.1:24106,
TINA4_REQUIRE_SERVICES=1, zero skips): python 3 passed, php OK 3 tests/7 assertions,
ruby 3 examples/0 failures, nodejs 3 passed/0 skipped. Mutation-proved in all four.
