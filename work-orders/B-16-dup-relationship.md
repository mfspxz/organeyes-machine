> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-16: Define duplicate relationship behavior

- **Workstream:** B — Typed store
- **Order:** B-16
- **Prerequisites:** B-02

## Objective
Specify and implement what happens when two edges share the same (from, to, relationship) triple (merge, keep-both, or reject), with a test pinning the behavior.

## Writable paths
- `src/store.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::dup_relationship 2>&1 | tail -3
```
Must: Duplicate-relationship test passes and documents the chosen behavior in a doc comment.

## Receipt
- `cargo test` output in receipt
