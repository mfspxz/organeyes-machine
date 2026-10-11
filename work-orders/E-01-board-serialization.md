> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-01: Define graph-to-board serialization

- **Workstream:** E — HTML board
- **Order:** E-01
- **Prerequisites:** D-10

## Objective
Define the exact JSON payload the board HTML consumes (nodes with id/label/layer/confidence/xy, edges with from/to/rel), versioned, so the renderer never depends on internal Rust structs.

## Writable paths
- `src/board.rs`
- `docs/schema/board-payload.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib board::payload 2>&1 | tail -3
```
Must: Payload tests pass: serialization matches docs/schema/board-payload.md field-for-field.

## Receipt
- `cargo test` output + payload doc in receipt
