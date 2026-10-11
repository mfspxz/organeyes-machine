> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-20: Verify final Git status and commit history

- **Workstream:** H — Integration and release
- **Order:** H-20
- **Prerequisites:** H-19

## Objective
Confirm the tree is clean, the commit is on top of the A-01 baseline HEAD (or baseline captured the divergence), and no history was rewritten.

## Writable paths
- `.git/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
git status --porcelain | wc -l && git log --oneline -3
```
Must: Status is clean (0 modified) and the last 3 commits are shown with no rewrites.

## Receipt
- log output in receipt
