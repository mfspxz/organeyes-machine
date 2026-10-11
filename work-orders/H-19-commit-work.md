> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-19: Commit completed work

- **Workstream:** H — Integration and release
- **Order:** H-19
- **Prerequisites:** H-18, H-10, H-13, H-14, H-15

## Objective
Commit the staged work with a message referencing the work-order IDs completed; never amend, rebase, or force-push.

## Writable paths
- `.git/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
git commit -m "OrganEyes: work orders A-H complete (lanes verified)" && git log -1 --format=%H
```
Must: Commit lands on HEAD with the work-order message; `git log -1` shows its hash.

## Receipt
- commit hash in receipt
