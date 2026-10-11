> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-02: Embed graph data safely

- **Workstream:** E — HTML board
- **Order:** E-02
- **Prerequisites:** E-01

## Objective
Embed the board payload inside the generated HTML via a JSON script tag using safe escaping (no `</script>` breakouts), so the artifact is one self-contained file.

## Writable paths
- `src/board.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib board::embed 2>&1 | tail -3
```
Must: Embed tests pass: payload containing `</script>` survives embedding intact and parseable.

## Receipt
- `cargo test` output in receipt
