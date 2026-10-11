> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-03: Generate HUMAN-layer failure analysis

- **Workstream:** H — Integration and release
- **Order:** H-03
- **Prerequisites:** D-06

## Objective
Run per-layer failure analysis and emit the HUMAN-layer report: articulation points, blast radii, and what breaks.

## Writable paths
- `docs/evidence/human-layer-failure.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/evidence/human-layer-failure.md && grep -qi "articulation" docs/evidence/human-layer-failure.md
```
Must: human-layer-failure.md names articulation points with blast radii.

## Receipt
- evidence file in receipt
