> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-06: Implement pan and zoom

- **Workstream:** E — HTML board
- **Order:** E-06
- **Prerequisites:** E-04

## Objective
Implement mouse-drag pan and wheel zoom (with sane limits) that keep labels readable and never lose the graph off-canvas without a reset control.

## Writable paths
- `src/board.rs`
- `board.html`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
grep -c "wheel\|pan" board.html || grep -c "wheel\|pan" src/board.rs
```
Must: Pan/zoom handlers exist in the generated board and a reset-view control is present.

## Receipt
- handler snippet in receipt
