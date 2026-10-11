> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-11: Define stable edge identifier type

- **Workstream:** A — Repository and contracts
- **Order:** A-11
- **Prerequisites:** A-10

## Objective
Define the canonical EdgeId type alongside NodeId with the same validation discipline, so edge identity is stable across ingest, analytics, and ledger.

## Writable paths
- `src/model.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
grep -n "pub struct EdgeId" src/model.rs && cargo check 2>&1 | tail -1
```
Must: `cargo check` passes and EdgeId exists as a validated newtype in model.rs.

## Receipt
- `cargo check` output in receipt
