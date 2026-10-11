> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-01: Implement sourced acceptance demo

- **Workstream:** H — Integration and release
- **Order:** H-01
- **Prerequisites:** D-20

## Objective
Build a scripted demo (`demo.sh`) that ingests the agency graph and runs query/leverage/path/gaps/board, printing every result with its source citations — the reproducible acceptance walkthrough.

## Writable paths
- `demo.sh`
- `docs/acceptance-demo.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
bash demo.sh > /tmp/demo.out 2>&1; echo "exit=$?"; grep -c "source" /tmp/demo.out
```
Must: demo.sh exits 0 and its output cites sources for every claim.

## Receipt
- demo output in receipt
