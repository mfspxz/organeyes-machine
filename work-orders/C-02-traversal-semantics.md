> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# C-02: Define directed graph traversal semantics

- **Workstream:** C — Graph analytics
- **Order:** C-02
- **Prerequisites:** C-01

## Objective
Document and pin the traversal contract: directed edges only, self-edges visited once, multi-edges collapsed or counted per B-15/B-16, visited-set semantics.

## Writable paths
- `src/analytics.rs`
- `docs/contracts/traversal.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib analytics::traversal_contract 2>&1 | tail -3
```
Must: Contract tests pass and docs/contracts/traversal.md states the semantics in one page.

## Receipt
- `cargo test` output + traversal.md in receipt
