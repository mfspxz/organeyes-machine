> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-07: Implement node JSONL parser

- **Workstream:** B — Typed store
- **Order:** B-07
- **Prerequisites:** B-01, B-05

## Objective
Implement streaming node JSONL ingestion per docs/schema/seed-jsonl.md: parse, validate, and collect nodes with per-record error recovery (one bad line never kills the file).

## Writable paths
- `src/store.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::ingest_nodes 2>&1 | tail -3
```
Must: Ingest tests pass on fixtures/known-answer/nodes.jsonl: correct count, bad line isolated.

## Receipt
- `cargo test` output in receipt
