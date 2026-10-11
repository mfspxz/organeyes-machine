> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-20: Create micro-work-order manifest and dependency DAG

- **Workstream:** A — Repository and contracts
- **Order:** A-20
- **Prerequisites:** A-18, A-19

## Objective
Emit the machine-readable manifest of all 151 orders (id, stream, prerequisites) plus the dependency DAG, so the dispatcher can topologically schedule lanes.

## Writable paths
- `work-orders/manifest.json`
- `work-orders/INDEX.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
python3 -c "import json; m=json.load(open('work-orders/manifest.json')); ids={o['id'] for o in m['orders']}; bad=[o['id'] for o in m['orders'] for p in o['prereqs'] if p!='none' and p not in ids]; print(len(m['orders']),'orders,','dangling:',bad); assert len(m['orders'])==151 and not bad"
```
Must: manifest.json holds exactly 151 orders and every prerequisite ID resolves.

## Receipt
- manifest.json sha256 in receipt
