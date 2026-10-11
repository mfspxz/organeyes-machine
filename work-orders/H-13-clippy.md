> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-13: Run Clippy with warnings denied

- **Workstream:** H — Integration and release
- **Order:** H-13
- **Prerequisites:** H-12

## Objective
Run `cargo clippy --all-targets -- -D warnings` and require zero warnings.

## Writable paths
- `src/`
- `tests/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo clippy --all-targets -- -D warnings 2>&1 | tail -3
```
Must: Clippy exits 0 with warnings denied.

## Receipt
- clippy output in receipt
