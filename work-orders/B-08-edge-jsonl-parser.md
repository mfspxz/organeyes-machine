> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-08: Implement edge JSONL parser

- **Workstream:** B — Typed store
- **Order:** B-08
- **Prerequisites:** B-02, B-03, B-06

## Objective
Implement streaming edge JSONL ingestion with the same error-recovery discipline as B-07, validating endpoints exist or recording dangling references per B-12.

## Writable paths
- `src/store.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::ingest_edges 2>&1 | tail -3
```
Must: Ingest tests pass on fixtures/known-answer/edges.jsonl: correct count, bad line isolated.

## Receipt
- `cargo test` output in receipt
