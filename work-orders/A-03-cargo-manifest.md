> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# A-03: Inspect current Cargo manifest and dependency graph

- **Workstream:** A — Repository and contracts
- **Order:** A-03
- **Prerequisites:** A-02

## Objective
Read Cargo.toml and Cargo.lock, list every direct and transitive dependency with versions, and flag anything that looks unpinned, yanked, or network-fetched at build time.

## Writable paths
- `docs/contracts/dependencies.md`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo tree --depth 1 > docs/contracts/dependencies.md && cargo tree | wc -l | tee -a docs/contracts/dependencies.md
```
Must: dependencies.md exists, lists direct deps, and `cargo tree` exits 0 (offline-resolvable lockfile).

## Receipt
- dependencies.md + `cargo metadata --format-version 1` hash in receipt
