> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-17: Add golden-output tests

- **Workstream:** D — CLI and evidence queries
- **Order:** D-17
- **Prerequisites:** D-02

## Objective
Capture golden stdout for ingest/query/layers/leverage on the agency fixture and assert byte-equality in tests, so output regressions are caught.

## Writable paths
- `tests/cli_golden.rs`
- `tests/golden/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test cli_golden 2>&1 | tail -3
```
Must: Golden tests pass: current output matches the committed golden files byte-for-byte.

## Receipt
- `cargo test` output in receipt
