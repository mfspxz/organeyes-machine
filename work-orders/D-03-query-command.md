> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-03: Implement query command

- **Workstream:** D — CLI and evidence queries
- **Order:** D-03
- **Prerequisites:** C-07

## Objective
Implement `organeyes query <entity>` resolving a name/ID to a node and printing its neighborhood summary (label, layer, confidence, degree).

## Writable paths
- `src/main.rs`
- `src/query.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
L=$(python3 -c "import json; print(json.loads(open('fixtures/agency/nodes.jsonl').readline())['label'])"); cargo run --quiet -- query --nodes fixtures/agency/nodes.jsonl --edges fixtures/agency/edges.jsonl "$L" 2>&1 | head -5
```
Must: Query exits 0 and prints the node's label, layer, and confidence.

## Receipt
- command output in receipt
