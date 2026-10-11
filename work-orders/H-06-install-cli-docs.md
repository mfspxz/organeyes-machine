> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# H-06: Write installation and CLI documentation

- **Workstream:** H — Integration and release
- **Order:** H-06
- **Prerequisites:** D-01

## Objective
Write INSTALL.md (toolchain, build, run) and CLI.md (every subcommand with examples) so a new operator can run the tool from scratch.

## Writable paths
- `docs/INSTALL.md`
- `docs/CLI.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
test -s docs/INSTALL.md && test -s docs/CLI.md && grep -c "organeyes" docs/CLI.md
```
Must: Both docs exist and CLI.md documents every subcommand.

## Receipt
- docs in receipt
