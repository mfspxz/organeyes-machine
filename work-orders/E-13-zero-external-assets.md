> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-13: Verify zero external asset references

- **Workstream:** E — HTML board
- **Order:** E-13
- **Prerequisites:** E-02

## Objective
The generated board.html must reference no external URLs (no CDNs, fonts, images) — fully offline-capable.

## Writable paths
- `src/board.rs`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
cargo run --quiet -- board --out /tmp/b.html --nodes fixtures/agency/nodes.jsonl --edges fixtures/agency/edges.jsonl && grep -o 'https\?://[^"'"' ]*' /tmp/b.html | grep -v '^https://$' | wc -l
```
Must: External-URL count in board.html is 0.

## Receipt
- grep output (0) in receipt
