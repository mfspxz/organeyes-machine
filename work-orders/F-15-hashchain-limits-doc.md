> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# F-15: Document what a hash chain cannot prove

- **Workstream:** F — Finding ledger
- **Order:** F-15
- **Prerequisites:** F-07

## Objective
Write the honesty doc: a hash chain proves tamper-evidence and ordering, NOT truth of claims, NOT completeness, NOT author identity — so the Diligence Court never over-claims.

## Writable paths
- `docs/contracts/hashchain-limits.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/contracts/hashchain-limits.md && grep -qi "cannot prove\|does not prove" docs/contracts/hashchain-limits.md
```
Must: hashchain-limits.md exists and explicitly lists what the chain cannot prove.

## Receipt
- limits doc in receipt
