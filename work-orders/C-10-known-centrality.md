> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# C-10: Test known centrality values

- **Workstream:** C — Graph analytics
- **Order:** C-10
- **Prerequisites:** C-08, A-18

## Objective
Run betweenness over fixtures/known-answer and assert equality with the hand-computed expected.json values within 1e-9.

## Writable paths
- `src/analytics.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib analytics::known_answer 2>&1 | tail -3
```
Must: Known-answer test passes: computed betweenness matches expected.json within 1e-9 for every node.

## Receipt
- `cargo test` output in receipt
