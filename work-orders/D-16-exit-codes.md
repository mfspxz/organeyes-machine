> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-16: Define exit-code contract

- **Workstream:** D — CLI and evidence queries
- **Order:** D-16
- **Prerequisites:** D-01

## Objective
Freeze the exit-code table (0 ok, 1 usage, 2 bad input, 3 not found, 4 chain broken, per A-16) and make every command conform; document it.

## Writable paths
- `docs/contracts/exit-codes.md`
- `src/main.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- query --nodes fixtures/agency/nodes.jsonl --edges fixtures/agency/edges.jsonl __no_such_entity__ ; echo "exit=$?"
```
Must: Unknown entity exits with code 3 (not 1 or panic).

## Receipt
- exit-codes.md + observed codes in receipt
