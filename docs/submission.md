# IRYS Prove & Build — Challenge 02 submission draft

**Title:** ProofQA — Evidence before release

**Problem and product sense:** Small teams test on tight schedules, often repeating all checks or trusting text-only QA reports. ProofQA captures reproducible browser/API evidence and retains unresolved findings across releases. It focuses on independent developers and small QA teams, with a structured review workflow rather than claims of autonomous security testing.

**Engineering:** Node.js and Playwright implement deterministic contract checks, screenshots, and JSON evidence. The Irys-recommended Blackboard MCP package (0.2.4) persists typed observations, documents and supersession links across independent process sessions. A dependency-driven retest runs only impacted tests; unknown changes require a full run. The local dashboard includes past runs, filterable evidence, resolutions and downloadable reports. No remote paid model is needed.

**Measured demo:** On an original synthetic fixture with 12 checks and six seeded faults, ProofQA detected all six without false positives or execution errors. Targeted product retesting ran four of twelve checks, avoiding eight checks (66.7%) and retaining three unrelated open findings. Full verification after repairs confirmed all six resolved. The same Irys board persisted across three runs and stored three documents. These are scoped synthetic results, not a claim about arbitrary websites.

**GTM:** Publish the repository, reproducible benchmark, screenshots and a short walkthrough. Invite BCA classmates/developers and QA teams to reproduce the checks and file feedback. No fabricated traction. Future scope: OpenAPI import, CI integrations, and verified independent fixtures. 

**Disclosure:** AI assisted implementation and testing. Original demo fixture and assets; no employer/project customer data used. No extra subscription or paid API. No public test server. 
