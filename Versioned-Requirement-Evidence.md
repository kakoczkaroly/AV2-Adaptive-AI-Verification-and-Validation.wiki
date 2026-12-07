## AV² v1.1.0: when green CI is not evidence

- Keep one canonical requirement in Git and a stable ID next to the exact assertion. The tested checkout and content digest identify the requirement revision; no counter.
- A trusted reviewer still decides whether the assertion distinguishes correct from incorrect behaviour. The label alone is not proof.
- AV² reports a stale requirement, an unreviewed assertion, or a stale build separately. It never approves a merge or deployment.

### Try it

With Git and Node.js 22+: `node examples/requirement-trace/replay.mjs`. The reference replay shows a final-output-only test that stays green and a timing assertion that fails before the fix and passes after it. This is a local, independently authored reference fixture, not an upstream pilot.

[Download v1.1.0](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/releases/tag/v1.1.0) · [Configure the registry](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/v1.1.0/docs/REQUIREMENT-TRACE.md) · [Verification run](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/actions/runs/47490749118)

## Separate application and test checkouts (main)

When the browser suite is maintained separately, keep three identities distinct: the PR head, the actual application checkout, and the actual test checkout. AV² can hold a green result from the wrong test checkout even if the assertion file is byte-identical. The original v1.1.0 download is unchanged; two-checkout mode is on main. Existing provider templates do not collect this receipt automatically.

In the local CryptPad replay, the old build opened A but did not navigate. The fixed build showed A → B → A. Selecting only the green preview-open check still yielded HOLD. We ran our own Playwright test against the public code; this was not CryptPad CI or independent maintainer validation.

[CLI guide](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/MULTI-REPO-EVIDENCE.md) · [Local replay and results](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/pull/38)
