> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-05: Record model selection evidence

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-05
- **Prerequisites:** G-04

## Objective
Persist the raw evidence behind the selection (catalog snapshot or fallback justification) so the choice is auditable, not asserted.

## Writable paths
- `docs/baseline/groq-models.txt`
- `docs/contracts/groq-model-selection.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/baseline/groq-models.txt
```
Must: Evidence file exists and matches the selection doc's cited source.

## Receipt
- evidence file sha256 in receipt
