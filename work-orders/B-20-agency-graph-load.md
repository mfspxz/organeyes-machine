> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# B-20: Load the agency graph into an isolated fixture copy

- **Workstream:** B — Typed store
- **Order:** B-20
- **Prerequisites:** B-07, B-08, A-18

## Objective
Copy the real agency graph seed into fixtures/agency/ (never mutating the original) and load it through the full ingest pipeline as the integration target for C, D, and E.

## Writable paths
- `fixtures/agency/nodes.jsonl`
- `fixtures/agency/edges.jsonl`
- `tests/agency_load.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --test agency_load 2>&1 | tail -5
```
Must: agency_load test passes: full ingest of the agency fixture yields >0 nodes, zero rejected records.

## Receipt
- counts + `cargo test` output in receipt
