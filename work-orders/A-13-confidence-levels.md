> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-13: Define six confidence levels and ordering

- **Workstream:** A — Repository and contracts
- **Order:** A-13
- **Prerequisites:** none

## Objective
Define the six confidence levels (per RFC) as an ordered enum with total ordering, so analytics and the board can rank and filter by confidence deterministically.

## Writable paths
- `src/model.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
grep -n "enum Confidence" src/model.rs && cargo check 2>&1 | tail -1
```
Must: `cargo check` passes and Confidence has six variants with a derived Ord.

## Receipt
- `cargo check` output in receipt
