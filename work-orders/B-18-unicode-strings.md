> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-18: Test Unicode and escaped strings

- **Workstream:** B — Typed store
- **Order:** B-18
- **Prerequisites:** B-07, B-08

## Objective
Labels and fields containing Unicode, quotes, backslashes, and newlines must survive ingest and serialize back identically.

## Writable paths
- `src/store.rs`
- `tests/store_unicode.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test store_unicode 2>&1 | tail -3
```
Must: Unicode round-trip tests pass, including escaped quotes and emoji labels.

## Receipt
- `cargo test` output in receipt
