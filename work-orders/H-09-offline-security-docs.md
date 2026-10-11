> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-09: Document offline operation and security limitations

- **Workstream:** H — Integration and release
- **Order:** H-09
- **Prerequisites:** F-15, G-10

## Objective
Write SECURITY.md: what runs offline, what needs network (Groq), credential handling rules, and the hash-chain limitations from F-15.

## Writable paths
- `docs/SECURITY.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/SECURITY.md && grep -qi "offline" docs/SECURITY.md
```
Must: SECURITY.md exists and separates offline vs networked operation.

## Receipt
- doc in receipt
