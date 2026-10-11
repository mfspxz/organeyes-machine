> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-03: Implement source reference type

- **Workstream:** B — Typed store
- **Order:** B-03
- **Prerequisites:** B-01

## Objective
Implement Source parsing/normalization (uri required, title defaulting, accessed timestamp) so every provenance record is well-formed before it attaches to a node or edge.

## Writable paths
- `src/store.rs`
- `src/model.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::source 2>&1 | tail -3
```
Must: Source tests pass: missing uri rejected, accessed defaults to now.

## Receipt
- `cargo test` output in receipt
