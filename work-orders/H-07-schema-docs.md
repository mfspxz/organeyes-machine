> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-07: Document schema and confidence semantics

- **Workstream:** H — Integration and release
- **Order:** H-07
- **Prerequisites:** A-09, A-13

## Objective
Write SCHEMA.md covering the seed JSONL fields, the six confidence levels' meanings, and the layer definitions — the human companion to docs/schema/.

## Writable paths
- `docs/SCHEMA.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/SCHEMA.md && grep -qi "confidence" docs/SCHEMA.md
```
Must: SCHEMA.md exists and explains every confidence level.

## Receipt
- doc in receipt
