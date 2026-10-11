> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# C-12: Document directed-to-undirected projection

- **Workstream:** C — Graph analytics
- **Order:** C-12
- **Prerequisites:** C-11

## Objective
Write the one-page doc stating exactly how directed multi-edges collapse to undirected edges for articulation analysis, with the information-loss caveat.

## Writable paths
- `docs/contracts/projection.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/contracts/projection.md && grep -qi "caveat\|loss" docs/contracts/projection.md
```
Must: projection.md exists and names what the projection discards.

## Receipt
- projection.md in receipt
