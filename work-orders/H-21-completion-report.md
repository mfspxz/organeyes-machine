> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-21: Produce evidence-backed completion report

- **Workstream:** H — Integration and release
- **Order:** H-21
- **Prerequisites:** H-20, H-16

## Objective
Write COMPLETION.md: every workstream's status, the acceptance evidence for each order (commands + outputs), known gaps, and the final verdict — evidence-backed, no adjectives without numbers.

## Writable paths
- `COMPLETION.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s COMPLETION.md && grep -c "A-\|B-\|C-\|D-\|E-\|F-\|G-\|H-" COMPLETION.md
```
Must: COMPLETION.md exists and references all 151 order IDs with evidence.

## Receipt
- COMPLETION.md sha256 in receipt
