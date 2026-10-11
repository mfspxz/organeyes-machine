> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-12: Escape hostile labels and descriptions

- **Workstream:** E — HTML board
- **Order:** E-12
- **Prerequisites:** E-04

## Objective
Labels/descriptions containing HTML/JS (`<img onerror>`, quotes, unicode tricks) must render as inert text — build a hostile-label fixture and assert no script executes.

## Writable paths
- `src/board.rs`
- `fixtures/hostile-labels.jsonl`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo test --lib board::escape 2>&1 | tail -3
```
Must: Escape tests pass: hostile labels render as text and the output contains no unescaped `<script`.

## Receipt
- `cargo test` output in receipt
