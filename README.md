# ProofQA

**Evidence before release.** ProofQA is a local-first QA workbench for independent developers and small software teams. It runs browser checks and API contract assertions, stores actual observations with screenshots and source evidence, and uses the Irys-recommended stateful Blackboard MCP to persist review history across runs. No paid API or external target access is required.

![ProofQA dashboard after six seeded failures](docs/media/dashboard.png)

## The problem

A long checklist or an AI-written bug report is not proof that a feature works. Teams need to know exactly which checks ran, what was actually observed, where a regression occurred, and which prior findings are still unresolved. Full retesting every release costs time; blindly marking issues fixed creates false confidence.

## How it works

1. Supply a JSON test contract and your authorized local app URL, or use the included original synthetic marketplace.
2. Playwright and HTTP checks verify observable conditions. Failed browser checks produce screenshots; API checks produce concrete expected/actual values and response evidence.
3. Irys Blackboard MCP receives a bounded document per run and typed observations with source references. New observations supersede prior observations for the same check. The board is reloaded in a new MCP process on subsequent runs; check state and board identity are verifiable.
4. Explicitly declare changed paths to retest impacted checks. Unknown paths force a full run. Untested existing findings are never silently cleared.
5. Inspect status, history, screenshots and JSON; export a Markdown report.

```mermaid
flowchart LR
 A[Local contract] --> B[Browser + HTTP checks]
 B --> C[Immutable evidence]
 C --> D[Local Irys Blackboard MCP]
 C --> E[ProofQA review dashboard]
 D --> E
 F[Changed paths] --> B
```

## Reproduce the current benchmark

All numbers below are **measured on one synthetic fixture** with 12 checks and 6 intentionally seeded faults, not real customer data or a general benchmark.

| Stage | Executed | Observed result |
|---|---:|---|
| Baseline | 12/12 | 6/6 seeded faults detected; 0 false positives; 0 execution errors |
| Targeted retest | 4/12 | 8 checks skipped (66.7% fewer checks); 3 untested failures retained |
| Full repair verification | 12/12 | 6 resolved; 0 failed; 0 execution errors |
| Irys integration | 3 runs | Same board ID persisted; three evidence documents |

See [raw result](docs/benchmark-result.json). Wall-clock times are hardware-specific. Check count is the primary comparison; improved time is an observation, not a guarantee.

## Quick start (zero extra cost)

Requirements: Node.js 22+, npm; a compatible Chromium installation.

```sh
npm ci --ignore-scripts
npx --no-install playwright install chromium --only-shell
npm test
npm run benchmark
npm start
```

Open http://127.0.0.1:4177. Click **Run baseline audit**, inspect a failure, then **Apply fixes & retest**, followed by **Full verification**. For a real permitted local app, choose **Custom contract**, enter the loopback HTTP origin and edit the supplied contract. The demo intentionally simulates a fault then a repair; it does not modify any external system.

To test the dashboard after starting the server, run `node tests/ui-smoke.mjs` in another terminal. For a compatible existing Chromium binary, set `PROOFQA_CHROMIUM` to its absolute path.

## Engineering and safety

- Deterministic comparisons, strict check IDs and paths, no credential input or mutation requests. Browser HTTP requests are intercepted and redirects/external origins blocked; WebSockets are closed. Use only trusted, authorized loopback applications (not a sandbox for adversarial pages).
- Loopback-only server with Host and same-origin checks, bounded JSON input, evidence-file path allowlist, local storage, and no automatic upload of audit data. Do not expose the service publicly or tunnel its state/evidence endpoints.
- `@iqidis/blackboard-mcp` 0.2.4 is MIT licensed, independently pinned; it is run as a bounded local stdio subprocess. Its current dependency `zod` has a high-severity oversized-collection memory-exhaustion advisory (GHSA-mrhx-c7xc-m3w5), with no upstream compatible fix reported by npm audit. We validate/bound contract size and only invoke fixed tools with bounded evidence locally. This mitigates exposure but is not a claim of a fully patched dependency. Track upstream update before considering external hosting.
- This MVP does **not** call the hosted Irys API or generate speculative vulnerabilities. It integrates the contest-recommended [Irys Stateful Swarms Blackboard MCP](https://github.com/dl1683/irys-stateful-swarms), which supplies persistent typed state for AI/agent workflows without paid API calls. Deterministic assertions supply evidence, not an LLM's guesses.
- Limitations: single local workspace, explicit dependency specification, limited HTTP GET/DOM checks, controlled fixture only. No destructive testing, credentialed flows, arbitrary Internet crawler, or proven market adoption yet.

## Evaluation and feedback

Target users: solo developers, student teams and small QA teams. Compare this workflow with manually repeating every test and reporting results in a spreadsheet. Test at least three independently authored local fixtures before generalizing the observed results. Feedback requested: which checks are hardest to maintain, whether evidence is actionable and what integrations are needed. Genuine feedback can be submitted as GitHub issues; no adoption metrics are claimed yet.

## License and credits

ProofQA is an original open-source competition project released under MIT. Irys Blackboard MCP is a separate MIT-licensed upstream dependency by Devansh (2026); see [upstream license](https://github.com/dl1683/irys-stateful-swarms/blob/master/LICENSE). All demonstration content is synthetic and original. Built with Node.js, Playwright and the official Irys-recommended blackboard package. AI assistance was used to develop, review and test the software.

[Watch the real browser walkthrough](docs/media/walkthrough.mp4). It shows the baseline, failed-image evidence, selective retest, final verification and run history.
