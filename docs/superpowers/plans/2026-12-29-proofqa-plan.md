# ProofQA Implementation Plan
Goal: ship a tested evidence-first local QA workbench with Irys persistent state.
Architecture: a deterministic check runner emits evidence records, a local state layer tracks fingerprints and history, and a stdio MCP bridge appends evidence to Irys blackboard. A small dashboard invokes the run, incremental retest and benchmark. 
Tech: Node, Playwright, Irys blackboard MCP; avoid a framework or database for MVP. Spec: docs/superpowers/specs/2026-12-29-proofqa-design.md.
- [ ] Define contract, URL validation, comparison and evidence/state semantics; write unit tests before implementation.
- [ ] Create original seeded local fixture; implement browser/API runner; test each failure and repair.
- [ ] Inspect pinned blackboard MCP, implement stdio transport and verify persisted evidence round-trip; do not claim integration until verified.
- [ ] Build dashboard with explicit run controls, clear pass/fail evidence, retest plan and run history.
- [ ] Benchmark known bugs and prove resolved findings plus reduced retesting. Run all tests, check accessibility and responsiveness; make reproducible docs, license and demo.
- [ ] Publish new personal open-source repository, prepare and submit to IRYS after contest portal/account requirements are confirmed.
Review focus: target URL and redirect isolation, UI XSS, expired evidence references, repeated failures, blank/malformed contract, endpoint failure vs expected non-200, changed unknown route leads full retest, no fabricated metrics.
