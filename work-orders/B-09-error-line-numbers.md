> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-09: Attach line numbers to parsing errors

- **Workstream:** B — Typed store
- **Order:** B-09
- **Prerequisites:** B-07, B-08

## Objective
Ensure every ingest diagnostic carries the 1-based source line number and the record's id when present, per A-16, so malformed fixtures point at the exact line.

## Writable paths
- `src/store.rs`
- `tests/store_errors.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test store_errors 2>&1 | tail -3
```
Must: Error tests pass: a bad line 7 in a fixture reports line=7 in the diagnostic.

## Receipt
- `cargo test` output in receipt
