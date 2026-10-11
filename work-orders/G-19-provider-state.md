> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-19: Record actual provider verification state

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-19
- **Prerequisites:** G-05, G-18

## Objective
Write the single source of truth for the Groq boundary: stub vs live, model id, last verification time, and what was actually proven — consumed by H-08 docs.

## Writable paths
- `docs/contracts/groq-verification-state.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/contracts/groq-verification-state.md && grep -qi "stub\|live" docs/contracts/groq-verification-state.md
```
Must: verification-state.md declares stub-or-live with evidence pointers.

## Receipt
- state doc in receipt
