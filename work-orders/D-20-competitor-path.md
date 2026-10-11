> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-20: Verify competitor-to-product path against sourced edges

- **Workstream:** D — CLI and evidence queries
- **Order:** D-20
- **Prerequisites:** D-07, B-20

## Objective
Assert the known competitor→product path exists in the agency graph using only edges with confidence >= the documented threshold, printing each edge with its source.

## Writable paths
- `tests/competitor_path.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test competitor_path 2>&1 | tail -3
```
Must: Competitor-path test passes and every edge in the path cites its source.

## Receipt
- `cargo test` output in receipt
