> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-02: Generate founder leverage-chain evidence where supported

- **Workstream:** H — Integration and release
- **Order:** H-02
- **Prerequisites:** D-09

## Objective
Run the leverage-chain analysis against the agency graph and emit the founder leverage-chain evidence file, or an explicit 'insufficient data' statement with the missing inputs named.

## Writable paths
- `docs/evidence/founder-leverage.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/evidence/founder-leverage.md
```
Must: founder-leverage.md exists with chains or a named-data-gap statement.

## Receipt
- evidence file in receipt
