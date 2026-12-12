# Task: Logger caller-stamping override (levels_back)

> Source: idea 02 of `.development/2026-12-12/tina4-implementation-ideas.pdf`.
> Owner verdict (`andre_response.txt`): "we'll take one part" - only the
> `levels_back` caller-stamping. Dict-message normalisation (logger Decision 14)
> and no-config-on-import (`Log.configure()` is the host's call) are already
> shipped, so they are NOT in scope.

**Outcome:** `Log.debug/info/warning/error` accept a caller-depth override so a
wrapper that logs on behalf of its caller makes the log name the real caller, not
the wrapper. Today `_caller_name` only skips the logger's own frames
(`cls._OWN_FRAMES`); a user-level wrapper is stamped as the caller. Proven in all
four frameworks against `logger_contract.json`.

Branch: `feature/logger-levels-back`

## Grounding
- Python: `_caller_name` at `tina4-python/tina4_python/debug/__init__.py:807`
  (walks up to 16 frames, returns the first not in `_OWN_FRAMES`); `_emit` at
  `:826` gates it on `snap.caller`.
- Feature doc: `plan/v3/features/002-structured-logger.md`.
- Contract fixture: `plan/v3/fixtures/logger_contract.json`.
- Idea's shape: a wrapper passes `levels_back=1` so the logger skips one extra
  frame (equivalent to stdlib `logging`'s `stacklevel`).

## Open question (resolve before coding)
- Parameter name + surface: `levels_back=` (the idea's name, counts extra frames
  above the caller) vs mirroring stdlib `stacklevel=`. Pick one, document it, make
  it identical across all four. Default is 0 (current behaviour unchanged).

## Scope
- [ ] Read the Python logger + its tests; confirm the exact frame-skip contract
- [ ] Decide the parameter (name, default, semantics) and record it in the feature doc
- [ ] Python: thread the override from the event methods through `_emit` -> `_caller_name`
- [ ] PHP: equivalent override (measure the current caller-stamp first)
- [ ] Ruby: equivalent override
- [ ] Node: equivalent override
- [ ] Add the invariant(s) to `logger_contract.json`; `audit-contract-fixtures.py` green
- [ ] Update `features/002-structured-logger.md` + `CONTRACT-MAP.md` row

## Parity
| Feature | Python | PHP | Ruby | Node |
|---------|--------|-----|------|------|
| caller-depth override (levels_back) | (none today) | (none) | (none) | (none) |

## Tests (written first, real - no mocks, positive + negative)
- [ ] a direct `Log.error("x")` still names the calling function (regression - unchanged)
- [ ] a wrapper calling `Log.error("x", levels_back=1)` names the wrapper's caller
- [ ] `levels_back` past the stack top degrades safely (returns None/module, never raises)
- [ ] mutation: break the frame skip, watch each test go red, restore

## Bugs
- [ ] (log here as [ ], tick with the fixing commit)

## Commits
- (hash  description - one line per landed change, per framework)

## Status: Planned
