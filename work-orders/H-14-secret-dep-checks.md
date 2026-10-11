> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-14: Run secret and dependency checks

- **Workstream:** H — Integration and release
- **Order:** H-14
- **Prerequisites:** H-12

## Objective
Run the secret-scrub gate and a dependency audit; require no leaked secrets and no known-critical advisories (or documented exceptions).

## Writable paths
- `.`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
~/workspace/bin/secret-scrub.py 2>&1 | tail -3; cargo audit 2>&1 | tail -3 || echo "audit unavailable, recorded"
```
Must: Secret-scrub passes; audit output recorded with no unaddressed criticals.

## Receipt
- both outputs in receipt
