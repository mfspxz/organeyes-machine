> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-07: Inspect wave-done receipt verification behavior

- **Workstream:** A — Repository and contracts
- **Order:** A-07
- **Prerequisites:** none

## Objective
Document how the wave-done hook verifies lane receipts (what it checks, failure modes, exit codes) so lanes produce receipts that verify.

## Writable paths
- `docs/contracts/wave-done-verify.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
ls ~/hooks/scripts/fullsend-wave-done.sh && grep -n "verify\|exit" ~/hooks/scripts/fullsend-wave-done.sh | head -30 > docs/contracts/wave-done-verify.md; test -s docs/contracts/wave-done-verify.md
```
Must: wave-done-verify.md is non-empty and lists verification checks with exit codes.

## Receipt
- wave-done-verify.md in receipt
