> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-05: Implement layer parser

- **Workstream:** B — Typed store
- **Order:** B-05
- **Prerequisites:** B-04

## Objective
Implement FromStr for Layer accepting exact uppercase names (and documented aliases if the RFC allows), rejecting anything else with a diagnostic per A-16.

## Writable paths
- `src/store.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib store::layer 2>&1 | tail -3
```
Must: Layer parser tests pass: HUMAN/TECHNICAL/JURISDICTIONAL/MARKET parse; 'human' and 'FOO' rejected.

## Receipt
- `cargo test` output in receipt
