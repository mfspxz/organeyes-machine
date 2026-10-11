> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-18: Create known-answer graph fixture

- **Workstream:** A — Repository and contracts
- **Order:** A-18
- **Prerequisites:** A-17

## Objective
Build a small hand-verified graph fixture (nodes, edges, layers, confidences) whose analytics answers are computed by hand, so C-10/C-20 have ground truth.

## Writable paths
- `fixtures/known-answer/nodes.jsonl`
- `fixtures/known-answer/edges.jsonl`
- `fixtures/known-answer/expected.json`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
python3 -c "import json; n=sum(1 for _ in open('fixtures/known-answer/nodes.jsonl')); e=sum(1 for _ in open('fixtures/known-answer/edges.jsonl')); x=json.load(open('fixtures/known-answer/expected.json')); print(n,e,sorted(x.keys())); assert n>0 and e>0 and 'betweenness' in x"
```
Must: Fixture has >0 nodes and edges, and expected.json contains hand-computed betweenness values.

## Receipt
- fixture sha256sums + expected.json in receipt
