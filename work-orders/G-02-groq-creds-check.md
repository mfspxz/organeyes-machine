> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# G-02: Inspect existing Groq credentials without printing them

- **Workstream:** G — Groq-exclusive model boundary
- **Order:** G-02
- **Prerequisites:** G-01

## Objective
Verify whether Groq credentials exist and are loadable (presence check only — never print values), and record the boolean result plus which credential source is configured.

## Writable paths
- `docs/baseline/groq-creds.txt`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -f ~/workspace/keys/GROQ_KEY && echo "present: keys/GROQ_KEY" > docs/baseline/groq-creds.txt || echo "absent" > docs/baseline/groq-creds.txt; grep -v "sk-\|gsk_" docs/baseline/groq-creds.txt
```
Must: groq-creds.txt records present/absent with no secret material.

## Receipt
- creds file (redacted) in receipt
