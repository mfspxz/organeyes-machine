> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-16: Treat graph text as untrusted model input

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-16
- **Prerequisites:** G-11

## Objective
All graph text sent to the model is treated as untrusted: the adapter must not let node/edge labels alter instructions (document the boundary; test with a prompt-injection label).

## Writable paths
- `src/judge.rs`
- `docs/contracts/model-trust-boundary.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib judge::injection 2>&1 | tail -3
```
Must: Injection test passes: a label containing 'ignore previous instructions' does not change adapter behavior.

## Receipt
- `cargo test` output + trust doc in receipt
