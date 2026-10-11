> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-19: Reconcile the expected 14-edge gap count

- **Workstream:** D — CLI and evidence queries
- **Order:** D-19
- **Prerequisites:** D-08, B-20

## Objective
Run gaps on the agency fixture and reconcile the output against the independently expected 14 missing edges; any deviation must be explained in the lane notes, not silently accepted.

## Writable paths
- `tests/gap_count.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test gap_count 2>&1 | tail -3
```
Must: Gap-count test passes: gaps reports exactly 14 missing edges on the agency fixture.

## Receipt
- `cargo test` output in receipt
