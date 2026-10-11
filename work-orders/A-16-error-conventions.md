> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-16: Define error and diagnostic conventions

- **Workstream:** A — Repository and contracts
- **Order:** A-16
- **Prerequisites:** none

## Objective
Define the crate-wide Error enum and the rule that every user-facing diagnostic carries file, line, and a stable code, so D-16 exit codes and B-09 line numbers are uniform.

## Writable paths
- `src/model.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
grep -n "pub enum Error" src/model.rs && cargo check 2>&1 | tail -1
```
Must: `cargo check` passes and Error variants each carry a stable code string.

## Receipt
- `cargo check` output in receipt
