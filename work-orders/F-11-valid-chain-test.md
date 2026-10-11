> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# F-11: Test three-record valid chain

- **Workstream:** F — Finding ledger
- **Order:** F-11
- **Prerequisites:** F-06

## Objective
End-to-end: create a temp chain, append three findings, verify Ok, and confirm the file's records match the in-memory ones.

## Writable paths
- `src/finding_log.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib finding_log::three_record 2>&1 | tail -3
```
Must: Three-record test passes end-to-end on a temp chain file.

## Receipt
- `cargo test` output in receipt
