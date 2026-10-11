> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-14: Implement timeout and rate-limit handling

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-14
- **Prerequisites:** G-11

## Objective
Implement request timeouts and 429 backoff with a bounded retry budget; exhaustion surfaces a typed error naming the limit hit.

## Writable paths
- `src/judge.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib judge::timeouts 2>&1 | tail -3
```
Must: Timeout tests pass: a hanging endpoint trips the timeout and returns the typed error.

## Receipt
- `cargo test` output in receipt
