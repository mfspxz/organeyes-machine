> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-10: Run formatter

- **Workstream:** H — Integration and release
- **Order:** H-10
- **Prerequisites:** none

## Objective
Run `cargo fmt --all` and confirm the tree is format-clean (no diff after running).

## Writable paths
- `src/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo fmt --all && git diff --quiet -- src/ && echo FMT_CLEAN
```
Must: Formatter runs and leaves no diff: tree is format-clean.

## Receipt
- FMT_CLEAN marker in receipt
