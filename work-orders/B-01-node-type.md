> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-01: Implement node type

- **Workstream:** B — Typed store
- **Order:** B-01
- **Prerequisites:** A-17

## Objective
Implement the Node struct (id: NodeId, label, layer: Layer, confidence: Confidence, sources: Vec<Source>, attrs) in the store module with constructor validation per A-10/A-12/A-13/A-15.

## Writable paths
- `src/store.rs`
- `src/model.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::node 2>&1 | tail -3
```
Must: Node constructor tests pass: valid node builds, empty label rejected.

## Receipt
- `cargo test` output in receipt
