> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-13: Reject invalid confidence values

- **Workstream:** B — Typed store
- **Order:** B-13
- **Prerequisites:** B-07, B-04

## Objective
Any confidence outside the six levels must be rejected at parse time in strict mode, with the offending value quoted in the diagnostic.

## Writable paths
- `src/store.rs`
- `tests/store_errors.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test store_errors bad_confidence 2>&1 | tail -3
```
Must: Invalid-confidence test passes against fixtures/malformed/bad-confidence.jsonl.

## Receipt
- `cargo test` output in receipt
