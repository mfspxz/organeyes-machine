> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-04: Generate competitor path evidence or explicit absence

- **Workstream:** H — Integration and release
- **Order:** H-04
- **Prerequisites:** D-20

## Objective
Emit the competitor→product path with per-edge sources, or a signed statement that no such path exists at the confidence threshold — never silence.

## Writable paths
- `docs/evidence/competitor-path.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/evidence/competitor-path.md
```
Must: competitor-path.md holds the sourced path or an explicit absence statement.

## Receipt
- evidence file in receipt
