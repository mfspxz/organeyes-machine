> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# F-01: Read and specify canonical ledger format

- **Workstream:** F — Finding ledger
- **Order:** F-01
- **Prerequisites:** A-08

## Objective
Turn the A-08 findings into a frozen spec doc: exact record fields, order, and hash-linkage rules for the finding ledger.

## Writable paths
- `docs/schema/finding-ledger.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/schema/finding-ledger.md && grep -qi "prev_hash\|prev" docs/schema/finding-ledger.md
```
Must: finding-ledger.md exists and specifies the prev-hash linkage field.

## Receipt
- spec doc in receipt
