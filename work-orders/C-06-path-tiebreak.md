> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# C-06: Test equal-length path tie-breaking

- **Workstream:** C — Graph analytics
- **Order:** C-06
- **Prerequisites:** C-04

## Objective
When two shortest paths tie, the implementation must pick deterministically (documented rule, e.g. lexicographically smallest node-id sequence).

## Writable paths
- `src/analytics.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib analytics::tiebreak 2>&1 | tail -3
```
Must: Tie-break test passes: diamond fixture always returns the same of the two 2-hop paths.

## Receipt
- `cargo test` output in receipt
