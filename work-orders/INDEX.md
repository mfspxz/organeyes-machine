> MACHINE ADAPTATION (coordinator): repo root is `~/workspace/organeyes-machine/`.
> NEVER read, write, or build in `~/workspace/organeyes/` (stale repo — off limits).
> Read-only access to `~/workspace/full-send/`, `~/workspace/bin/`, `~/workspace/skills/groq/`
> is allowed for inspection orders; write NOTHING outside this repo.
> All relative paths in this order resolve from the repo root.
> Where an order references a file absent from this fresh repo (e.g. `Cargo.toml`,
> `RFC-001-organeyes.md` at root), use `reference/` inputs or create the minimal
> honest artifact the order needs, and document the adaptation in your receipt.

# OrganEyes Work Orders — Index

Total: 151 micro-orders across 8 workstreams.

Each order is one linted, independently testable build unit with exact writable paths,
one acceptance command, and a receipt contract.

## A. Repository and contracts (20 orders)

- `A-01` [A-01-git-baseline.md](./A-01-git-baseline.md) — All four baseline files exist and git-status.txt matches a fresh `git status --porcelain` byte-for-byte.
- `A-02` [A-02-toolchain.md](./A-02-toolchain.md) — Both commands exit 0 and toolchain.txt contains `rustc` and `cargo` version lines.
- `A-03` [A-03-cargo-manifest.md](./A-03-cargo-manifest.md) — dependencies.md exists, lists direct deps, and `cargo tree` exits 0 (offline-resolvable lockfile).
- `A-04` [A-04-rfc-seed-files.md](./A-04-rfc-seed-files.md) — file-inventory.txt exists and the script prints `missing: []`.
- `A-05` [A-05-brief-lint-contract.md](./A-05-brief-lint-contract.md) — brief-lint.md exists and `bash -n` syntax-checks the lint script clean.
- `A-06` [A-06-receipt-signer-args.md](./A-06-receipt-signer-args.md) — receipt-signer.md is non-empty and names the signer command plus its arguments.
- `A-07` [A-07-wavedone-verify.md](./A-07-wavedone-verify.md) — wave-done-verify.md is non-empty and lists verification checks with exit codes.
- `A-08` [A-08-finding-chain-format.md](./A-08-finding-chain-format.md) — finding-chain.md is non-empty and shows the prev-hash linkage fields.
- `A-09` [A-09-seed-jsonl-schema.md](./A-09-seed-jsonl-schema.md) — seed-jsonl.md names every top-level field seen in the seed file with its JSON type.
- `A-10` [A-10-node-id-type.md](./A-10-node-id-type.md) — `cargo check` passes and NodeId is a validated newtype (not a bare String) in model.rs.
- `A-11` [A-11-edge-id-type.md](./A-11-edge-id-type.md) — `cargo check` passes and EdgeId exists as a validated newtype in model.rs.
- `A-12` [A-12-layer-enum.md](./A-12-layer-enum.md) — `cargo check` passes and Layer serializes to exactly HUMAN/TECHNICAL/JURISDICTIONAL/MARKET.
- `A-13` [A-13-confidence-levels.md](./A-13-confidence-levels.md) — `cargo check` passes and Confidence has six variants with a derived Ord.
- `A-14` [A-14-relationship-vocab.md](./A-14-relationship-vocab.md) — `cargo check` passes and Relationship parses the full controlled vocabulary round-trip.
- `A-15` [A-15-source-schema.md](./A-15-source-schema.md) — `cargo check` passes and Source has uri, title, and accessed fields.
- `A-16` [A-16-error-conventions.md](./A-16-error-conventions.md) — `cargo check` passes and Error variants each carry a stable code string.
- `A-17` [A-17-freeze-interfaces.md](./A-17-freeze-interfaces.md) — module-interfaces.md is non-empty and lists every frozen public function signature.
- `A-18` [A-18-known-answer-fixture.md](./A-18-known-answer-fixture.md) — Fixture has >0 nodes and edges, and expected.json contains hand-computed betweenness values.
- `A-19` [A-19-malformed-fixture.md](./A-19-malformed-fixture.md) — At least 8 malformed fixture files exist, each exercising a distinct failure mode named in its filename.
- `A-20` [A-20-workorder-manifest.md](./A-20-workorder-manifest.md) — manifest.json holds exactly 151 orders and every prerequisite ID resolves.

## B. Typed store (20 orders)

- `B-01` [B-01-node-type.md](./B-01-node-type.md) — Node constructor tests pass: valid node builds, empty label rejected.
- `B-02` [B-02-edge-type.md](./B-02-edge-type.md) — Edge constructor tests pass: valid edge builds, unknown relationship string rejected.
- `B-03` [B-03-source-type.md](./B-03-source-type.md) — Source tests pass: missing uri rejected, accessed defaults to now.
- `B-04` [B-04-confidence-type.md](./B-04-confidence-type.md) — Confidence tests pass: all six levels parse and order correctly; level 7 rejected.
- `B-05` [B-05-layer-parser.md](./B-05-layer-parser.md) — Layer parser tests pass: HUMAN/TECHNICAL/JURISDICTIONAL/MARKET parse; 'human' and 'FOO' rejected.
- `B-06` [B-06-relationship-parser.md](./B-06-relationship-parser.md) — Relationship parser tests pass: every vocab term round-trips; 'likes' rejected with allowed-set hint.
- `B-07` [B-07-node-jsonl-parser.md](./B-07-node-jsonl-parser.md) — Ingest tests pass on fixtures/known-answer/nodes.jsonl: correct count, bad line isolated.
- `B-08` [B-08-edge-jsonl-parser.md](./B-08-edge-jsonl-parser.md) — Ingest tests pass on fixtures/known-answer/edges.jsonl: correct count, bad line isolated.
- `B-09` [B-09-error-line-numbers.md](./B-09-error-line-numbers.md) — Error tests pass: a bad line 7 in a fixture reports line=7 in the diagnostic.
- `B-10` [B-10-dup-node-ids.md](./B-10-dup-node-ids.md) — Duplicate-node test passes against fixtures/malformed/dup-node-ids.jsonl.
- `B-11` [B-11-dup-edge-ids.md](./B-11-dup-edge-ids.md) — Duplicate-edge test passes against fixtures/malformed/dup-edge-ids.jsonl.
- `B-12` [B-12-missing-endpoints.md](./B-12-missing-endpoints.md) — Dangling-endpoint test passes against fixtures/malformed/dangling-endpoint.jsonl.
- `B-13` [B-13-invalid-confidence.md](./B-13-invalid-confidence.md) — Invalid-confidence test passes against fixtures/malformed/bad-confidence.jsonl.
- `B-14` [B-14-missing-sources.md](./B-14-missing-sources.md) — Missing-source test passes against fixtures/malformed/no-sources.jsonl.
- `B-15` [B-15-self-edge.md](./B-15-self-edge.md) — Self-edge test passes and documents the chosen behavior in a doc comment.
- `B-16` [B-16-dup-relationship.md](./B-16-dup-relationship.md) — Duplicate-relationship test passes and documents the chosen behavior in a doc comment.
- `B-17` [B-17-empty-graph.md](./B-17-empty-graph.md) — Empty-ingest test passes: empty files produce an empty graph with no error.
- `B-18` [B-18-unicode-strings.md](./B-18-unicode-strings.md) — Unicode round-trip tests pass, including escaped quotes and emoji labels.
- `B-19` [B-19-deterministic-serde.md](./B-19-deterministic-serde.md) — Determinism test passes: two serializations of the known-answer fixture are byte-identical.
- `B-20` [B-20-agency-graph-load.md](./B-20-agency-graph-load.md) — agency_load test passes: full ingest of the agency fixture yields >0 nodes, zero rejected records.

## C. Graph analytics (20 orders)

- `C-01` [C-01-adjacency-index.md](./C-01-adjacency-index.md) — Adjacency tests pass: out-neighbors of a hub node come back in sorted edge-id order.
- `C-02` [C-02-traversal-semantics.md](./C-02-traversal-semantics.md) — Contract tests pass and docs/contracts/traversal.md states the semantics in one page.
- `C-03` [C-03-bfs-reachability.md](./C-03-bfs-reachability.md) — BFS tests pass on the known-answer fixture, matching hand-computed reachable sets.
- `C-04` [C-04-shortest-path.md](./C-04-shortest-path.md) — Shortest-path tests pass: known pair returns the hand-verified 3-hop path.
- `C-05` [C-05-unreachable.md](./C-05-unreachable.md) — Unreachable tests pass on a fixture with a disconnected pair and a reverse-only edge.
- `C-06` [C-06-path-tiebreak.md](./C-06-path-tiebreak.md) — Tie-break test passes: diamond fixture always returns the same of the two 2-hop paths.
- `C-07` [C-07-neighborhoods.md](./C-07-neighborhoods.md) — Neighborhood tests pass: 1-hop funds-only neighborhood matches the hand-computed set.
- `C-08` [C-08-betweenness.md](./C-08-betweenness.md) — Betweenness tests pass on a small directed fixture against hand-computed scores.
- `C-09` [C-09-centrality-normalization.md](./C-09-centrality-normalization.md) — Normalization test passes: a 4-node line graph yields the documented normalized values.
- `C-10` [C-10-known-centrality.md](./C-10-known-centrality.md) — Known-answer test passes: computed betweenness matches expected.json within 1e-9 for every node.
- `C-11` [C-11-articulation-points.md](./C-11-articulation-points.md) — Articulation tests pass: barbell fixture reports exactly the bridge node.
- `C-12` [C-12-projection-doc.md](./C-12-projection-doc.md) — projection.md exists and names what the projection discards.
- `C-13` [C-13-disconnected.md](./C-13-disconnected.md) — Disconnected-component tests pass: reachability and paths stay within components.
- `C-14` [C-14-isolated-vertices.md](./C-14-isolated-vertices.md) — Isolated-vertex tests pass with no panics and betweenness exactly 0.
- `C-15` [C-15-hubs.md](./C-15-hubs.md) — Hub test passes and completes in under 1s on the 51-node star.
- `C-16` [C-16-layer-failure.md](./C-16-layer-failure.md) — Layer-failure tests pass: removing the HUMAN layer's top articulation node is detected.
- `C-17` [C-17-leverage-chains.md](./C-17-leverage-chains.md) — Leverage-chain tests pass: top chain on the known-answer fixture matches expected.json.
- `C-18` [C-18-blast-radius.md](./C-18-blast-radius.md) — Blast-radius tests pass: hand-verified forward sets match exactly.
- `C-19` [C-19-benchmark.md](./C-19-benchmark.md) — Bench completes and bench.txt records times under the 30s budget for the agency graph.
- `C-20` [C-20-analytics-verify.md](./C-20-analytics-verify.md) — Independent-verification tests pass: all three analytics agree with expected.json.

## D. CLI and evidence queries (20 orders)

- `D-01` [D-01-cli-root.md](./D-01-cli-root.md) — `--help` exits 0 and names at least ingest, query, leverage, and board.
- `D-02` [D-02-ingest-command.md](./D-02-ingest-command.md) — Ingest exits 0 and prints non-zero node and edge counts.
- `D-03` [D-03-query-command.md](./D-03-query-command.md) — Query exits 0 and prints the node's label, layer, and confidence.
- `D-04` [D-04-layers-command.md](./D-04-layers-command.md) — Layers exits 0 and the output contains all four layer names.
- `D-05` [D-05-leverage-command.md](./D-05-leverage-command.md) — Leverage exits 0 and prints 5 ranked nodes with numeric scores.
- `D-06` [D-06-friction-command.md](./D-06-friction-command.md) — Friction exits 0 and names at least one articulation point.
- `D-07` [D-07-path-command.md](./D-07-path-command.md) — Path exits 0 and prints the hand-verified node sequence for the known pair.
- `D-08` [D-08-gaps-command.md](./D-08-gaps-command.md) — Gaps exits 0 and its count matches the ingest rejection log exactly.
- `D-09` [D-09-chains-command.md](./D-09-chains-command.md) — Chains exits 0 and prints 3 chains with scores and member nodes.
- `D-10` [D-10-board-command.md](./D-10-board-command.md) — `board --help` exits 0 and documents the --out flag.
- `D-11` [D-11-brief-command.md](./D-11-brief-command.md) — The emitted brief passes brief-lint.sh with exit 0.
- `D-12` [D-12-log-command.md](./D-12-log-command.md) — Log exits 0 and the ledger gains exactly one record.
- `D-13` [D-13-logverify-command.md](./D-13-logverify-command.md) — Verify exits 0 and prints OK on an unmodified chain.
- `D-14` [D-14-jsonl-output-schema.md](./D-14-jsonl-output-schema.md) — Output parses as one JSON object per line and matches the schema doc.
- `D-15` [D-15-pretty-output.md](./D-15-pretty-output.md) — Pretty output exits 0, is not valid JSON, and contains the layer names.
- `D-16` [D-16-exit-codes.md](./D-16-exit-codes.md) — Unknown entity exits with code 3 (not 1 or panic).
- `D-17` [D-17-golden-tests.md](./D-17-golden-tests.md) — Golden tests pass: current output matches the committed golden files byte-for-byte.
- `D-18` [D-18-ambiguous-names.md](./D-18-ambiguous-names.md) — Ambiguity test passes: multi-match query lists candidates and exits 3.
- `D-19` [D-19-gap-count-14.md](./D-19-gap-count-14.md) — Gap-count test passes: gaps reports exactly 14 missing edges on the agency fixture.
- `D-20` [D-20-competitor-path.md](./D-20-competitor-path.md) — Competitor-path test passes and every edge in the path cites its source.

## E. HTML board (16 orders)

- `E-01` [E-01-board-serialization.md](./E-01-board-serialization.md) — Payload tests pass: serialization matches docs/schema/board-payload.md field-for-field.
- `E-02` [E-02-embed-data.md](./E-02-embed-data.md) — Embed tests pass: payload containing `</script>` survives embedding intact and parseable.
- `E-03` [E-03-layer-colors.md](./E-03-layer-colors.md) — Color tests pass: four layers map to four distinct hex colors.
- `E-04` [E-04-render-nodes.md](./E-04-render-nodes.md) — Node-render tests pass: agency graph yields one SVG node element per graph node.
- `E-05` [E-05-render-edges.md](./E-05-render-edges.md) — Edge-render tests pass: one labeled connector per graph edge.
- `E-06` [E-06-pan-zoom.md](./E-06-pan-zoom.md) — Pan/zoom handlers exist in the generated board and a reset-view control is present.
- `E-07` [E-07-node-select.md](./E-07-node-select.md) — Selection logic exists with select and deselect paths.
- `E-08` [E-08-edge-inspect.md](./E-08-edge-inspect.md) — Inspection panel renders edge endpoints, relationship, confidence, and source URIs.
- `E-09` [E-09-entity-search.md](./E-09-entity-search.md) — A search input with live filtering exists in the board.
- `E-10` [E-10-layer-filters.md](./E-10-layer-filters.md) — Four layer toggles exist and hide/show the matching nodes.
- `E-11` [E-11-provenance-display.md](./E-11-provenance-display.md) — Details panel includes confidence and per-source title/URI/accessed.
- `E-12` [E-12-escape-hostile.md](./E-12-escape-hostile.md) — Escape tests pass: hostile labels render as text and the output contains no unescaped `<script`.
- `E-13` [E-13-zero-external-assets.md](./E-13-zero-external-assets.md) — External-URL count in board.html is 0.
- `E-14` [E-14-empty-large-labels.md](./E-14-empty-large-labels.md) — Edge-case tests pass: empty graph renders a placeholder; long labels are truncated/wrapped.
- `E-15` [E-15-seeded-nodes.md](./E-15-seeded-nodes.md) — Seeded-node test passes: payload node ids equal the fixture's node id set.
- `E-16` [E-16-browser-checks.md](./E-16-browser-checks.md) — Check file records either zero console errors / zero requests, or documents why the check was skipped.

## F. Finding ledger (15 orders)

- `F-01` [F-01-ledger-format-spec.md](./F-01-ledger-format-spec.md) — finding-ledger.md exists and specifies the prev-hash linkage field.
- `F-02` [F-02-finding-record.md](./F-02-finding-record.md) — Record tests pass: valid finding builds; missing claim rejected.
- `F-03` [F-03-canonical-serde.md](./F-03-canonical-serde.md) — Canonical tests pass: two serializations of one finding are byte-identical.
- `F-04` [F-04-hash-compute.md](./F-04-hash-compute.md) — Hash tests pass: digest matches `sha256sum` of the canonical bytes for a fixture record.
- `F-05` [F-05-prev-link.md](./F-05-prev-link.md) — Link tests pass: record N's prev_hash equals record N-1's hash; genesis uses zero-hash.
- `F-06` [F-06-append-operation.md](./F-06-append-operation.md) — Append tests pass: three appends yield seq 1..3 with correct linkage.
- `F-07` [F-07-chain-verify.md](./F-07-chain-verify.md) — Verify tests pass: a clean test chain verifies Ok.
- `F-08` [F-08-detect-modified.md](./F-08-detect-modified.md) — Tamper test passes: modified record detected at its exact index.
- `F-09` [F-09-detect-missing.md](./F-09-detect-missing.md) — Missing-record test passes: deletion is detected, not skipped.
- `F-10` [F-10-detect-reordered.md](./F-10-detect-reordered.md) — Reorder test passes: swapped records are detected.
- `F-11` [F-11-valid-chain-test.md](./F-11-valid-chain-test.md) — Three-record test passes end-to-end on a temp chain file.
- `F-12` [F-12-tampered-chain-test.md](./F-12-tampered-chain-test.md) — Tampered-chain test passes: verify pinpoints the tampered index.
- `F-13` [F-13-malformed-test.md](./F-13-malformed-test.md) — Malformed test passes: bad line reported with line number, no panic.
- `F-14` [F-14-concurrent-append.md](./F-14-concurrent-append.md) — Concurrency test passes: N threaded appends yield N intact records or clean errors.
- `F-15` [F-15-hashchain-limits-doc.md](./F-15-hashchain-limits-doc.md) — hashchain-limits.md exists and explicitly lists what the chain cannot prove.

## G. Groq-exclusive model boundary (19 orders)

- `G-01` [G-01-groq-inspect.md](./G-01-groq-inspect.md) — groq-integration.md names the integration location and invocation path with zero secret values.
- `G-02` [G-02-groq-creds-check.md](./G-02-groq-creds-check.md) — groq-creds.txt records present/absent with no secret material.
- `G-03` [G-03-groq-models-list.md](./G-03-groq-models-list.md) — groq-models.txt holds either live model IDs or the documented reason for unavailability.
- `G-04` [G-04-groq-model-select.md](./G-04-groq-model-select.md) — model-selection.md names one model ID and gives the rationale.
- `G-05` [G-05-model-selection-evidence.md](./G-05-model-selection-evidence.md) — Evidence file exists and matches the selection doc's cited source.
- `G-06` [G-06-hypothesis-trait.md](./G-06-hypothesis-trait.md) — `cargo check` passes and the trait exists with the documented signature.
- `G-07` [G-07-brief-trait.md](./G-07-brief-trait.md) — `cargo check` passes and the trait exists with the documented signature.
- `G-08` [G-08-ai-stub.md](./G-08-ai-stub.md) — Stub tests pass: identical inputs yield identical outputs twice in a row.
- `G-09` [G-09-stub-no-creds.md](./G-09-stub-no-creds.md) — Test passes: no-credential run uses the stub and meets trait contracts.
- `G-10` [G-10-stub-no-network.md](./G-10-stub-no-network.md) — Test passes: stub completes with zero observed network syscalls/connections.
- `G-11` [G-11-groq-adapter.md](./G-11-groq-adapter.md) — Zero non-Groq provider references exist in judge.rs, and `cargo check` passes.
- `G-12` [G-12-groq-response-validate.md](./G-12-groq-response-validate.md) — Schema tests pass: good responses parse, truncated/malformed ones error.
- `G-13` [G-13-size-bounds.md](./G-13-size-bounds.md) — Size tests pass: over-budget request is rejected pre-send.
- `G-14` [G-14-timeout-ratelimit.md](./G-14-timeout-ratelimit.md) — Timeout tests pass: a hanging endpoint trips the timeout and returns the typed error.
- `G-15` [G-15-no-silent-fallback.md](./G-15-no-silent-fallback.md) — Test passes: provider switches always emit a logged, explicit event.
- `G-16` [G-16-untrusted-input.md](./G-16-untrusted-input.md) — Injection test passes: a label containing 'ignore previous instructions' does not change adapter behavior.
- `G-17` [G-17-no-direct-mutation.md](./G-17-no-direct-mutation.md) — Barrier test passes: judge has no code path calling store insert or ledger append directly.
- `G-18` [G-18-groq-smoke-test.md](./G-18-groq-smoke-test.md) — groq-smoke.txt holds real call metrics or the documented skip reason.
- `G-19` [G-19-provider-state.md](./G-19-provider-state.md) — verification-state.md declares stub-or-live with evidence pointers.

## H. Integration and release (21 orders)

- `H-01` [H-01-acceptance-demo.md](./H-01-acceptance-demo.md) — demo.sh exits 0 and its output cites sources for every claim.
- `H-02` [H-02-founder-leverage.md](./H-02-founder-leverage.md) — founder-leverage.md exists with chains or a named-data-gap statement.
- `H-03` [H-03-human-failure.md](./H-03-human-failure.md) — human-layer-failure.md names articulation points with blast radii.
- `H-04` [H-04-competitor-evidence.md](./H-04-competitor-evidence.md) — competitor-path.md holds the sourced path or an explicit absence statement.
- `H-05` [H-05-board-artifact.md](./H-05-board-artifact.md) — board.html exists, is non-empty, and self-contained.
- `H-06` [H-06-install-cli-docs.md](./H-06-install-cli-docs.md) — Both docs exist and CLI.md documents every subcommand.
- `H-07` [H-07-schema-docs.md](./H-07-schema-docs.md) — SCHEMA.md exists and explains every confidence level.
- `H-08` [H-08-groq-policy-docs.md](./H-08-groq-policy-docs.md) — AI-POLICY.md exists and states the Groq-only rule with the verified model.
- `H-09` [H-09-offline-security-docs.md](./H-09-offline-security-docs.md) — SECURITY.md exists and separates offline vs networked operation.
- `H-10` [H-10-fmt.md](./H-10-fmt.md) — Formatter runs and leaves no diff: tree is format-clean.
- `H-11` [H-11-test-suite.md](./H-11-test-suite.md) — `cargo test --all` exits 0 with 0 failed.
- `H-12` [H-12-release-build.md](./H-12-release-build.md) — Release binary exists and is executable.
- `H-13` [H-13-clippy.md](./H-13-clippy.md) — Clippy exits 0 with warnings denied.
- `H-14` [H-14-secret-dep-checks.md](./H-14-secret-dep-checks.md) — Secret-scrub passes; audit output recorded with no unaddressed criticals.
- `H-15` [H-15-adversarial-fixtures.md](./H-15-adversarial-fixtures.md) — Zero panics across the suite on malformed inputs.
- `H-16` [H-16-receipt-signatures.md](./H-16-receipt-signatures.md) — receipt-verify.txt lists each lane receipt with valid/invalid status.
- `H-17` [H-17-retest-head.md](./H-17-retest-head.md) — All test-result lines show 0 failed on integrated HEAD.
- `H-18` [H-18-selective-staging.md](./H-18-selective-staging.md) — Staged set reviewed; no secrets, fixtures-as-source, or unrelated files included.
- `H-19` [H-19-commit-work.md](./H-19-commit-work.md) — Commit lands on HEAD with the work-order message; `git log -1` shows its hash.
- `H-20` [H-20-git-verify.md](./H-20-git-verify.md) — Status is clean (0 modified) and the last 3 commits are shown with no rewrites.
- `H-21` [H-21-completion-report.md](./H-21-completion-report.md) — COMPLETION.md exists and references all 151 order IDs with evidence.

## Dependency DAG summary

Stream-level flow (later streams consume earlier ones):

```
A (contracts/fixtures)
├─▶ B (typed store)      needs A-17 frozen interfaces, A-18/A-19 fixtures
│    ├─▶ C (analytics)   needs B-20 agency graph load
│    │    └─▶ D (CLI)    needs B-20, C analytics outputs
│    │         └─▶ E (HTML board)  needs D-10 board command
│    └─▶ F (finding ledger)  needs A-08 chain format
├─▶ G (Groq boundary)    standalone; feeds H-08 docs via G-19
└─▶ H (integration)      needs A–G complete
```

Key cross-stream edges:
- A-17 → B-01..B-04 (frozen module interfaces gate all type work)
- A-18 → C-10, C-20 (known-answer ground truth)
- A-19 → B-09..B-14, H-15 (adversarial corpus)
- B-20 → C-01, D-02, D-04, D-19, D-20, E-15 (agency fixture is the integration target)
- F-06 → D-12, F-07 → D-13 (ledger powers log commands)
- G-19 → H-08 (verification state feeds AI policy doc)
- E-16 → H-05 (browser-checked board feeds the release artifact)
- D-20 → H-01, H-04 (verified queries feed acceptance demo and evidence)

Topological rule: no order may start until all its listed prerequisites report green receipts.
