> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# D-14: Define JSONL output schema

- **Workstream:** D — CLI and evidence queries
- **Order:** D-14
- **Prerequisites:** A-09

## Objective
Freeze the JSONL schema every command emits with --format jsonl (field names, types, one object per line) in a schema doc, and make one command conform.

## Writable paths
- `docs/schema/cli-jsonl.md`
- `src/main.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- layers --format jsonl --nodes fixtures/agency/nodes.jsonl --edges fixtures/agency/edges.jsonl 2>&1 | python3 -c "import json,sys; [json.loads(l) for l in sys.stdin]; print('valid jsonl')"
```
Must: Output parses as one JSON object per line and matches the schema doc.

## Receipt
- schema doc + sample output in receipt
