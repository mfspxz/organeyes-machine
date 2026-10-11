> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-19: Create malformed-input fixture

- **Workstream:** A — Repository and contracts
- **Order:** A-19
- **Prerequisites:** A-17

## Objective
Build a corpus of malformed JSONL inputs (bad JSON, missing fields, bad enums, dup IDs, dangling endpoints) so B-09..B-14 and H-15 have adversarial material.

## Writable paths
- `fixtures/malformed/`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
ls fixtures/malformed/*.jsonl | wc -l
```
Must: At least 8 malformed fixture files exist, each exercising a distinct failure mode named in its filename.

## Receipt
- file list + sha256sums in receipt
