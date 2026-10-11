> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-08: Implement deterministic AI stub

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-08
- **Prerequisites:** G-06, G-07

## Objective
Implement a deterministic stub implementing both traits with fixed, documented outputs (no network, no randomness), used whenever Groq is unavailable.

## Writable paths
- `src/judge.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib judge::stub 2>&1 | tail -3
```
Must: Stub tests pass: identical inputs yield identical outputs twice in a row.

## Receipt
- `cargo test` output in receipt
