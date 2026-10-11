> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-03: Retrieve currently available Groq model identifiers when authorized

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-03
- **Prerequisites:** G-02

## Objective
If credentials exist and the account permits, list the live Groq model catalog via the Models API; otherwise record that the catalog is unavailable and why.

## Writable paths
- `docs/baseline/groq-models.txt`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
python3 ~/workspace/skills/groq/list_models.py 2>&1 | head -20 | tee docs/baseline/groq-models.txt || echo "catalog unavailable: no credentials" | tee docs/baseline/groq-models.txt
```
Must: groq-models.txt holds either live model IDs or the documented reason for unavailability.

## Receipt
- models file in receipt
