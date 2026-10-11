# RFC-001: OrganEyes — deterministic org-mapping machine

- **Status:** DRAFT → Zack's review → engineering
- **Author:** Lucidota (for Zack)
- **Date:** 2026-10-10
- **Repo:** `~/workspace/organeyes/` (git stood up 2026-10-10, initial commit `52cbcb3`)
- **Supersedes:** the "orgmap" working title (renamed per Zack 2026-10-10 ~11:38 PDT)

---

## 1. Context — everything this RFC comes from

**The intel operation.** On 2026-10-10 Zack pasted a Reddit post from the founder of
ManageStrata.ca (AI-powered BC strata management SaaS, seeking a growth partner) and
ordered a full adversarial workup: "redteam this shit so fucking hard — adversarial
reverse engineering, security audit." What followed was a 16-lane intelligence
operation, all public-source, passive, read-only:

| # | Lane | Output |
|---|------|--------|
| 1 | Site recon | `managestrata-audit/recon/01-recon.md` |
| 2 | Frontend reverse-engineering | `frontend/02-frontend-re.md` |
| 3 | Passive security audit (+ login-sink addendum, verified by operator) | `security/03-security.md` |
| 4 | Product/business feedback | `feedback/04-feedback.md` |
| 5 | Founder OSINT | `osint/05-osint.md` |
| 6 | Adversarial teardown | `teardown/06-teardown.md` |
| 7 | Infrastructure archaeology | `infra/07-infra.md` |
| 8 | Founder graph (2–3 hops) | `osint/08-founder-graph.md` |
| 9 | Recursive spider (9 products, 8 months) | `osint/09-spider.md` |
| 10 | Legitimacy / fake-hunt | `osint/10-legitimacy.md` |
| 11 | Voice-of-customer + competition | `competition/11-voc-intel.md` |
| 12 | Traction-numbers archaeology | `osint/12-traction.md` |
| 13 | IP + corporate + backlinks | `osint/13-ip-corporate.md` |
| 14 | Content forensics | `content/14-forensics.md` |
| 15 | Cross-portfolio RE (8 products) | `portfolio-re/15-portfolio-re.md` |
| 16 | Deep OSINT | `osint/16-deep-osint.md` |

Consolidated: `managestrata-audit/00-ADVERSARIAL-RUNDOWN.md`,
`managestrata-audit/MASTER-FINDINGS.jsonl` (72 atomic findings: 53 PROVEN /
10 INFERRED / 9 UNVERIFIED), `managestrata-audit/CHANGELOG.md`.
Standing boundary: **no contact with the founder on any channel until Zack orders it**
(`managestrata-audit/BOUNDARY.md`).

**Key findings that shaped this RFC:** solo founder (Reddit u/searchstrata), 9 products
in 8 months, real-but-tiny traction, 19,000-building registry as the actual moat,
pricing 2–5× above market, decorative CSP, reflected `?error=`/`?message=` text on the
login page (verified, framework-mitigated), no DMARC, two-front incumbent war
(StrataPress + OctoAI), zero trademarks, zero backlinks.

**The agency pivot.** Zack: "We become marketing agency.. duh." The intel operation
became the agency's first product: adversarial audits as the wedge. Agency HQ is the
side chat "Growth Agency — ManageStrata play"; workspace `~/workspace/growth-agency/`
(OFFER.md with packages/pricing, pitch/ assets HELD, prospects.md with 10 ranked
targets, VALUATION.md, sota-strata-global.md, cross-domain.md). Agency entity graph:
`~/workspace/growth-agency/graph/` — 72 nodes, 88 edges, `build-graph.py` as source
of truth, 6-level confidence scale, every edge source-tagged.

**Why OrganEyes exists.** Running the operation exposed the gap: we had 16 lanes of
findings and no deterministic machine to hold them — no typed entity store, no
leverage computation, no diligence-gap listing, no board view. OrganEyes is that
machine, built to be the substrate for every future operation: *asymmetric
epistemology* — we map networks fast, on four levels, and the map is neutral. The
operator plays the board.

---

## 2. Vision

**OrganEyes** maps organizations on four levels and computes where the leverage is.

- **HUMAN** — people, roles, employment, influence, relationships, affiliations
- **TECHNICAL** — products, stack, infra, data flows, auth systems, domains
- **JURISDICTIONAL** — legal entities, regulators, filings, IP/trademarks, compliance
- **MARKET** — competitors, channels, customers, partners, positioning, pricing

**Deterministic analytics** (graph algorithms, zero AI): leverage points
(betweenness centrality), frictions (cut vertices — remove this node and the org
fragments), pressure paths (shortest directed path between any two nodes), single
points of failure per layer, relationship neighborhoods.

**Neutrality doctrine.** The core asserts only sourced facts with confidence levels.
No adversarial editorializing in data or queries. The map is the board; the operator
plays. We map networks fast; positioning to win is computed from the map
(efficiencies, speed-to-goal), never baked into it.

**"What's an organization but a cute little boardgame."** The `board` command renders
the whole org as a self-contained HTML board view — nodes colored by layer, edges by
relationship. Ingest fast, query fast, see everything.

---

## 3. Architecture — 95/5, Rust-first

- **Language:** Rust. New binaries default to Rust; no new Python components.
  Toolchain at `~/.cargo/bin` (export PATH before cargo; never download rustup).
- **The 95 (deterministic core):** typed entity-graph store ingesting nodes/edges
  JSONL; controlled relationship vocabulary; 6-level confidence scale; per-edge source
  attribution; query engine (reachability, leverage chains, diligence gaps, blast
  radius); hash-chained append-only finding log; CLI (`ingest`, `query`, `layers`,
  `leverage`, `friction`, `path <from> <to>`, `gaps`, `chains`, `board`, `brief`).
- **The 5 (AI judgment points, behind a trait boundary — never in the core):**
  exactly two — hypothesis scoring and natural-language brief generation — via the
  provider skills (`~/workspace/skills/deepseek/`, `~/workspace/skills/groq/`,
  `~/workspace/skills/ai-router/`).
- **Current tree:** `src/store.rs`, `src/model.rs`, `src/query.rs`, `src/analytics.rs`,
  `src/board.rs`, `src/finding_log.rs`, `src/judge.rs`, `src/main.rs`; seed
  `orgmap.db.json` (rename to `organeyes.db.json` when convenient).
- **Overlap note (wreck):** `~/workspace/wreck/NOTES-orgmap-agency.md` records the
  convergence points with wreck's governor/graph (attestation vocabulary,
  traversal queries, hash-chain format). Sibling projects — no unilateral merge;
  convergence is Zack's call.

---

## 4. The deterministic development machine — intake format (EXACT)

Every work granule below is a **lane brief** and MUST follow this shape verbatim.
Copy, fill the bracketed fields, run `~/workspace/full-send/brief-lint.sh` on the
result before dispatch. Lint failure blocks dispatch.

### 4a. Brief template (the prompting format)

```markdown
## Mission

[One paragraph: what the lane must accomplish and why.]

## Repos / paths

[Exact repo paths the lane may touch, e.g. ~/workspace/organeyes/.
Files outside these paths are out of scope unless the brief says so.]

## Done-state (with evidence)

[Concrete, checkable done-state: commands to run, expected outputs,
files that must exist. "Done" is established by evidence, never declared.]

## Receipt convention

On completion the lane writes
~/workspace/full-send/waves/<wave>/<lane>.done.json:
{lane, wave, status: done|failed|blocked, summary, evidence_paths[],
gates_moved[], next_gaps[]}.

RECEIPTS MUST BE SIGNED. Sign with:
~/workspace/bin/sign-receipt.sh <payload.json> <lane> <wave> <out.done.json>
(HMAC envelope lucidota-receipt/1 — the one envelope, never a second format.)
Unsigned receipts are REJECTED by the wave-done hook.

## Constraints

$0 only. No secret rotation (secret freeze). No external publishes, no deploys,
no destructive/irreversible external actions without the operator's explicit
say-so. Privacy: nothing public without the operator's voice pass.
```

**FORBIDDEN GIT OPS (non-negotiable):** `git reset` (any mode), `git stash`,
`git clean -f`, `checkout --force`, `push --force`, history rewriting
(rebase/amend/filter-branch). Commit finished work same-turn with selective
staging (`git add` on YOUR files only). Concurrently-appended files: append ONLY,
never read-modify-write (breaks hash chains).

### 4b. Promotion pipeline (how granules move)

1. **Granulate** — this RFC §5 is decomposed into lane briefs (§4a format).
2. **Lint** — `brief-lint.sh` gates dispatch; failure blocks until fixed.
3. **Dispatch** — lanes run; waves are EVENT-chained, never timer-driven
   (hook `fullsend-wave-done` wakes the driver on `*.done.json` receipts).
4. **Receipt** — signed `*.done.json` per lane; hook verifies signature + wave/lane
   match before waking the driver.
5. **Promote** — driver verifies evidence, updates STATUS.md, spawns the next wave.
   A granule is promoted only on evidence, never on declaration.

---

## 5. Granulation — RFC decomposed into lane briefs

### G-01 — Deterministic store + four-layer model [IN PROGRESS — builder agent]

- **Mission:** Implement the typed entity-graph store: nodes/edges JSONL ingest,
  four layer types (HUMAN/TECHNICAL/JURISDICTIONAL/MARKET), controlled relationship
  vocabulary, 6-level confidence scale, per-edge source attribution. The store is
  the foundation everything else queries.
- **Repos / paths:** `~/workspace/organeyes/` only (`src/store.rs`, `src/model.rs`).
- **Done-state:** `cargo test` green; `organeyes ingest ~/workspace/growth-agency/graph/nodes.jsonl ~/workspace/growth-agency/graph/edges.jsonl` loads 72 nodes / 88 edges with zero validation errors; `cargo build --release` succeeds.
- **Receipt:** `waves/<wave>/organeyes-g01.done.json` (signed).

### G-02 — Deterministic analytics engine

- **Mission:** Implement leverage (betweenness centrality), friction (cut vertices /
  articulation points), pressure paths (shortest directed path), per-layer single
  points of failure, relationship neighborhoods. Pure graph algorithms; no AI, no
  network.
- **Repos / paths:** `~/workspace/organeyes/` only (`src/analytics.rs`).
- **Done-state:** `cargo test` green incl. unit tests on a fixture graph with known
  centrality/articulation answers; `organeyes leverage --top 5` and
  `organeyes friction` return correct results on the seeded agency graph (spot-check
  3 results by hand against the JSONL).
- **Receipt:** `waves/<wave>/organeyes-g02.done.json` (signed).

### G-03 — Query CLI

- **Mission:** Implement `query`, `layers`, `leverage`, `friction`,
  `path <from> <to>`, `gaps` (edges below confirmed confidence), `chains`
  (finding→finding leverage chains). Every command prints machine-readable output
  (JSONL) by default with a `--pretty` flag.
- **Repos / paths:** `~/workspace/organeyes/` only (`src/query.rs`, `src/main.rs`).
- **Done-state:** all commands run against the seeded graph; `organeyes gaps`
  lists exactly the 14 below-confirmed edges; `organeyes path stratapress
  managestrata` returns a valid directed path; golden-output tests committed.
- **Receipt:** `waves/<wave>/organeyes-g03.done.json` (signed).

### G-04 — Board view

- **Mission:** Implement `organeyes board --out board.html`: a self-contained HTML
  page rendering the org as a board — nodes colored by layer, edges labeled by
  relationship, click/hover detail, no external assets (inline everything).
- **Repos / paths:** `~/workspace/organeyes/` only (`src/board.rs`).
- **Done-state:** `board.html` opens in a browser with zero console errors and zero
  network requests; all 72 seeded nodes visible and colored by layer; file committed
  as a build artifact example (regenerable, not hand-edited).
- **Receipt:** `waves/<wave>/organeyes-g04.done.json` (signed).

### G-05 — Hash-chained finding log

- **Mission:** Implement the append-only finding log: findings appended with
  timestamp, actor, and hash chain (same format as `~/ledger/` — do not invent a
  second chain); `organeyes log` lists; tamper-evident verification command.
- **Repos / paths:** `~/workspace/organeyes/` only (`src/finding_log.rs`).
- **Done-state:** append 3 test findings, verify chain with the verify command,
  tamper with one byte and show verification failing; tests green.
- **Receipt:** `waves/<wave>/organeyes-g05.done.json` (signed).

### G-06 — AI judgment points (the 5%)

- **Mission:** Implement the trait boundary for exactly two AI judgment points —
  hypothesis scoring and brief generation — wired to provider skills
  (DeepSeek-first per standing order, Groq backup). The core must compile and pass
  all tests with the AI backend stubbed out; no AI types leak into
  store/model/query/analytics.
- **Repos / paths:** `~/workspace/organeyes/` only (`src/judge.rs`).
- **Done-state:** `organeyes brief --on <node>` produces a brief with the stub;
  with `DEEPSEEK_KEY` present it calls the real provider; `cargo test` green in
  both modes; README documents the boundary.
- **Receipt:** `waves/<wave>/organeyes-g06.done.json` (signed).

### G-07 — Seed ingest + acceptance demo + docs

- **Mission:** Ingest the agency graph (extended to four layers where the data
  supports it), write the README (vision, four layers, neutrality doctrine, 95/5
  architecture, CLI reference), and run the acceptance demo: (a) leverage chains
  ending at the founder, (b) single points of failure in HUMAN layer,
  (c) pressure path competitor→product, (d) rendered board. Record the demo
  outputs as evidence.
- **Repos / paths:** `~/workspace/organeyes/` (+ read-only
  `~/workspace/growth-agency/graph/`).
- **Done-state:** README complete; demo outputs saved under
  `~/workspace/organeyes/demo/`; all four acceptance queries return correct,
  sourced results; `cargo test` green; everything committed.
- **Receipt:** `waves/<wave>/organeyes-g07.done.json` (signed).

---

## 6. v1 done-state (acceptance)

1. `cargo build --release` + `cargo test` green, zero warnings.
2. Seeds the 72-node agency graph; all §5 demos pass with sourced results.
3. `board.html` renders with zero console errors / zero network requests.
4. AI backend stubbed: full test suite green with no provider keys.
5. README + this RFC committed; git log clean, no forbidden ops.
6. Nothing in this RFC authorizes external contact, deploys, or spend.

## 7. Boundaries (standing)

- No contact with the ManageStrata founder (or any prospect) on any channel until
  Zack explicitly orders it.
- $0/no-card; secret freeze (no rotations); nothing public without Zack's voice pass.
- Rust-first: no new Python components. No timers driving anything (event-chained).
- This RFC does not merge OrganEyes into wreck — sibling projects; convergence is
  Zack's call (`~/workspace/wreck/NOTES-orgmap-agency.md`).

## 8. Hardening (2026-10-10 — rigor-audit application)

Per `~/workspace/dogfood/audit/RIGOR-AUDIT.md`: no runtime-adversary arms race
(R-2), no unsigned claims of verification power (R-8), no silent unknown-debt
(R-4), reversals first-class (R-1/R-9).

- **Content-addressed analytics** (`src/digest.rs`): every analytic output is
  bound to `SHA-256(canonical graph) + algorithm name + code version`.
  `organeyes verify --db` recomputes the graph digest, verifies the log chain,
  re-runs betweenness / cut vertices / per-layer cuts deterministically, and
  optionally checks a board receipt against recomputation.
- **Falsification ledger with reversals** (`src/finding_log.rs`): entry kinds
  `finding` / `fix-verification` (carries `class_scope`, default
  `instance-only`) / `reversal` (names `supersedes_seq`, old claim, evidence,
  new claim). A fix is never claimed PROVEN until a re-attack signs off.
- **Claim verdicts on every analytic** (`src/verdict.rs`): each analytic
  output carries SOURCED (backed by confirmed/likely structure) / INFERRED
  (derived, algorithm named) / UNKNOWN (insufficient graph), rendered as
  badges on the board. `organeyes validate` adds pass/warn/fail severities:
  fail = structural, warn = soft (duplicates, self-loops, speculative nodes
  feeding analytics, single-source leverage claims).
- **Exportable log, honestly unsigned** (`log --intoto`): in-toto Statement v1
  with dual sha256 subjects, `signature_scheme: "ed25519"` marked
  DECLARED-UNSIGNED — zero verification power claimed beyond the hash chain.
- **Board receipt envelope** (`board --out`): fixed-shape JSON with
  input-graph digest, analytic digests, verdicts, timestamp, actor.
- **Adversarial fixtures** (`src/adversarial.rs`): 12 fixtures attempting to
  produce misleading analytics; each must PASS by demonstrating the guard
  (badge/warn label), not by being fixed away.
- **Panopticon substrate**: `export-graph` emits panopticon-schema
  nodes.jsonl/edges.jsonl; `ingest` reads the agency graph
  (`~/workspace/growth-agency/graph/`) directly.
- **Model-behavior ledger** (`src/behavior.rs`): every Judge call appends
  model, prompt/output token estimates, and behavior notes to
  `~/workspace/model-behavior/organeyes-judge.jsonl`.

### 8a. Verdict-bucketing known limitations (design notes, 2026-10-10)

- The INFERRED badge is coarse by design: 1 confirmed edge among 100
  contradicted ones badges the same as 99/100. The exact proportion is
  always in the verdict `reason` string — the badge is coarse, the reason
  is precise. No hidden precision is claimed.
- Node-level confidence does not move the badge (edge-set only); it moves
  the `analytic_warnings` WARN list instead. A SOURCED badge with a
  speculative-node WARN next to it is the honest combination.
- Empty edge set badges UNKNOWN even when emptiness is a known fact.
  OrganEyes never asserts graph completeness, so UNKNOWN is the honest
  default; a future `completeness` assertion on the graph would be the
  thing that upgrades it, not a bucket tweak.
- Model-behavior measurement 2026-10-10: deepseek-flash leaked its full
  CoT into stdout on a verdict-critique prompt despite an explicit
  output-only instruction (temp 0.1) — discarded, recorded in
  `~/workspace/model-behavior/LEDGER.md` and `organeyes-judge.jsonl`.
  Short structured critique routes to direct writing or Gemini.
