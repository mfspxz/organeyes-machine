> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-10: Implement board command interface

- **Workstream:** D — CLI and evidence queries
- **Order:** D-10
- **Prerequisites:** B-20

## Objective
Implement `organeyes board --out board.html` as the CLI surface for the HTML board: it must accept the graph inputs and delegate rendering to the board module per the frozen interface.

## Writable paths
- `src/main.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- board --help 2>&1 | grep -q "out" && echo OK
```
Must: `board --help` exits 0 and documents the --out flag.

## Receipt
- help text in receipt
