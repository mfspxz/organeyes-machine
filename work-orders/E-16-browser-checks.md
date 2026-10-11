> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# E-16: Run browser console and network checks where tooling exists

- **Workstream:** E — HTML board
- **Order:** E-16
- **Prerequisites:** E-04

## Objective
If a headless browser is available, load board.html and assert zero console errors and zero network requests; otherwise record the skip with the reason.

## Writable paths
- `docs/baseline/board-browser-check.txt`

> Lane rules: touch NOTHING outside these paths. Forbidden: `git reset` (any mode), `git stash`, `git clean -f`, `checkout --force`, `push --force`, history rewriting. Commit fixes same-turn; falsification entries ship with their fix.

## Acceptance
Run:
```
(which chromium || which google-chrome || echo MISSING) | tee docs/baseline/board-browser-check.txt
```
Must: Check file records either zero console errors / zero requests, or documents why the check was skipped.

## Receipt
- check file in receipt
