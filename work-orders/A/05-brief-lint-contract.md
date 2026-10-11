> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# Work order A-05 — Inspect full-send brief-lint input contract.
Workstream A — Repository and contracts. OrganEyes RFC-001.
Model policy: **100% Groq calls** for any AI/model usage in this run
(skill `~/workspace/skills/groq/SKILL.md`). No DeepSeek, no Gemini, no NVIDIA.

## Mission

Read ~/workspace/full-send/brief-lint.sh and document exactly what it checks (forbidden-op patterns, required FORBIDDEN section) in docs/contracts/brief-lint-contract.md so generated briefs pass first time.

## Repos / paths

May write (exact paths only):
/home/hatch/workspace/organeyes/docs/contracts/brief-lint-contract.md

Read-only:
REPO: ~/workspace/full-send/brief-lint.sh

## Prerequisites

None — first order.

## Done-state (with evidence)

docs/contracts/brief-lint-contract.md documents the checks; a sample generated brief passes `brief-lint.sh`.

## Receipt convention

On completion write `~/workspace/full-send/waves/organeyes-w1/organeyes-a-05-brief-lint-contract.done.json` as a SIGNED
`lucidota-receipt/1` envelope via `~/workspace/bin/sign-receipt.sh`:
`{lane, wave: "organeyes-w1", status: done|failed|blocked, summary, evidence_paths[], gates_moved[], next_gaps[]}`.
Unsigned receipts are REJECTED by the wave-done hook — never boardable.

## Constraints

$0 only. No secret rotation (secret freeze stands). No external publishes,
no deploys, no destructive/irreversible external actions without the operator's
explicit say-so. Nothing public without the operator's voice pass.
100% Groq for all model calls: never print or log credential values.

## FORBIDDEN GIT OPS

NEVER run `git reset` in any mode — it destroys uncommitted work across the whole tree.
NEVER run `git stash` — it moves work out of the tree where concurrent lanes can lose it.
NEVER run `git clean -f` — it deletes untracked files (fixtures/evidence/WIP are untracked by design).
NEVER run `git checkout --force` or `git switch --force` — it overwrites local modifications without asking.
NEVER run `git push --force` — it rewrites shared history other checkouts depend on.
NEVER rewrite history: `git rebase`, `git commit --amend`, `git filter-branch`, `git filter-repo`, BFG.
Commit finished work same-turn with selective staging on YOUR files only — never `git add -A` on a shared tree.
