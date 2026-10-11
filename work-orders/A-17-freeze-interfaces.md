> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-17: Freeze shared module interfaces

- **Workstream:** A — Repository and contracts
- **Order:** A-17
- **Prerequisites:** A-10, A-11, A-12, A-13, A-14, A-15, A-16

## Objective
Lock the public signatures of model, store, analytics, query, board, finding_log, and judge modules (function names, arg/return types) in an interface doc; later orders implement against it, never reshape it without a new order.

## Writable paths
- `docs/contracts/module-interfaces.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/contracts/module-interfaces.md && grep -c "pub fn" docs/contracts/module-interfaces.md
```
Must: module-interfaces.md is non-empty and lists every frozen public function signature.

## Receipt
- module-interfaces.md + `cargo check` clean in receipt
