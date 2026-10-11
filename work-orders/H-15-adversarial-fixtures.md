> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-15: Run adversarial fixture suite

- **Workstream:** H — Integration and release
- **Order:** H-15
- **Prerequisites:** A-19, H-11

## Objective
Run the full test suite against every fixtures/malformed file and require graceful diagnostics (no panics) on all of them.

## Writable paths
- `fixtures/malformed/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --all -- --skip network 2>&1 | grep -ci "panicked"; echo "panics above (want 0)"
```
Must: Zero panics across the suite on malformed inputs.

## Receipt
- panic count 0 in receipt
