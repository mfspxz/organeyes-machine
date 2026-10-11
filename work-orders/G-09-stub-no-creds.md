> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-09: Test stub with no credentials

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-09
- **Prerequisites:** G-08

## Objective
With all credential env vars unset, the judge must route to the stub and still satisfy both traits' contracts.

## Writable paths
- `src/judge.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
env -u GROQ_API_KEY cargo test --lib judge::stub_no_creds 2>&1 | tail -3
```
Must: Test passes: no-credential run uses the stub and meets trait contracts.

## Receipt
- `cargo test` output in receipt
