> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-11: Implement brief command interface

- **Workstream:** D — CLI and evidence queries
- **Order:** D-11
- **Prerequisites:** A-05

## Objective
Implement `organeyes brief` emitting a lane-brief skeleton that passes the full-send brief-lint contract from A-05.

## Writable paths
- `src/main.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- brief 2>/dev/null > /tmp/brief.md; bash ~/workspace/full-send/brief-lint.sh /tmp/brief.md
```
Must: The emitted brief passes brief-lint.sh with exit 0.

## Receipt
- lint output in receipt
