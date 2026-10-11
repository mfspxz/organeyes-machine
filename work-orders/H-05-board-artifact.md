> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-05: Generate board artifact

- **Workstream:** H — Integration and release
- **Order:** H-05
- **Prerequisites:** E-16

## Objective
Produce the final self-contained board.html for the agency graph via `organeyes board` and verify it loads with zero external requests.

## Writable paths
- `board.html`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- board --out board.html --nodes fixtures/agency/nodes.jsonl --edges fixtures/agency/edges.jsonl && test -s board.html
```
Must: board.html exists, is non-empty, and self-contained.

## Receipt
- board.html sha256 in receipt
