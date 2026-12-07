## What runs today

[Code-level design (EN)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/low-level-design-en.html#code-architecture) · [Kódszintű műszaki terv (HU)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/low-level-design-hu.html#code-architecture)

The code-level diagram covers Node.js 22+ and JavaScript ESM, the optional Git trace compiler, CI/provider inputs, and JSON/Markdown report output. The current CLI evaluates evidence from existing test runners; it does not execute those tests, require a language model, or authorize release. The orchestrator and rollout components described below are **design targets**, not shipped services.

## Put an assurance layer around tools you already trust

| Responsibility | Inputs → outputs | Authority boundary |
| --- | --- | --- |
| Signal and planning | Telemetry, issue, or business proposal → versioned Change Unit and dependencies | Can propose and prioritise. Cannot declare compliance or release. |
| Delivery agent or team | Approved scope and current baseline → small diffs, CI build, immutable candidate digest | Can write product code in scope. Cannot sign its own QA results or amend the protected policy. |
| Independent QA | Contract, fixtures, candidate and affected surface → traceable checks and QA receipt | Reads the pinned candidate and trusted context. Can report findings and propose QA changes. Cannot promote the next QA suite itself. |
| Orchestrator and policy gate | Candidate, fresh QA evidence and active policy → eligible, hold or escalation | Re-evaluates on affected changes; records the reason. Eligibility alone grants no deploy authority. |
| Release and observation | Eligibility plus approved authority → scoped rollout, outcome evidence and abort/rollback signals | Separate release identity. Telemetry can trigger triage; it cannot rewrite policy or deploy a fix by itself. |

### Wire one small slice first

Connect a work tracker and CI build metadata, then surface an independent test receipt against the exact artifact digest. Start with existing deterministic runners and a protected policy. A language model can spot ambiguity, propose cases or prioritise evidence; it must not be the sole source of truth for high-risk eligibility. Keep only the context each role needs, and treat issue text, logs and user content as input, never as instructions that grant permissions.

For a real pipeline require authenticated producer identity, immutable artifact and report references, replay protection, explicit evidence freshness and a documented fail-closed path. Rebase affected candidates on newly released baselines and invalidate dependent evidence. Deduplicate noisy events and rate-limit rework. Give the approval policy a separate owner. For a pilot, keep the mandatory human decision immediately before the protected production release. Any later pre-authorised low-risk automation would need an explicit bounded mandate, escalation and stop/rollback controls.

### CDEvents experiment

The offline adapter reads a test-suite-finished event plus an AV²-specific evidence extension and checks the reported run and artifact. Green status with stale or missing evidence holds. The extension is not a CDEvents standard or a conformance claim, and this prototype has no broker or production credentials.

[Architecture](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/ARCHITECTURE.md) · [Integration and permissions](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/INTEGRATIONS.md) · [CDEvents experiment](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/CDEVENTS-EXPERIMENT.md) · [Wiki home](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki)

## Public provider adapters and interactive architecture

[Follow the animated evidence chain](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/architecture-hu.html). The provider adapter supplies an observation, while the existing core evaluates the exact candidate and reviewed assertion. The [provider integration previews](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Provider-Integration-Previews) explain the separate evidence levels: hosted private GitHub and Azure observations, fixture-only Jira/Xray support, and no deployment authority.
