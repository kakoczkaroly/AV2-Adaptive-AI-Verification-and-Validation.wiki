## AV² v1.1.0: when green CI is not evidence

- Keep one canonical requirement in Git and a stable ID next to the exact assertion. The tested checkout and content digest identify the requirement revision; no counter.
- A trusted reviewer still decides whether the assertion distinguishes correct from incorrect behaviour. The label alone is not proof.
- AV² reports a stale requirement, an unreviewed assertion, or a stale build separately. It never approves a merge or deployment.

### Try it

With Git and Node.js 22+: `node examples/requirement-trace/replay.mjs`. The reference replay shows a final-output-only test that stays green and a timing assertion that fails before the fix and passes after it. This is a local, independently authored reference fixture, not an upstream pilot.

[Download v1.1.0](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/releases/tag/v1.1.0) · [Configure the registry](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/v1.1.0/docs/REQUIREMENT-TRACE.md) · [Verification run](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/actions/runs/47490749118)