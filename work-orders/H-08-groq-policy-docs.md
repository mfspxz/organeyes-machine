> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-08: Document Groq-only inference policy

- **Workstream:** H — Integration and release
- **Order:** H-08
- **Prerequisites:** G-19

## Objective
Write AI-POLICY.md from the G-19 verification state: which model, when the stub is used, the no-fallback rule, and the trust boundary.

## Writable paths
- `docs/AI-POLICY.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/AI-POLICY.md && grep -qi "groq" docs/AI-POLICY.md
```
Must: AI-POLICY.md exists and states the Groq-only rule with the verified model.

## Receipt
- doc in receipt
