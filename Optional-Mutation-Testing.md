## Verify that the tests catch the business fault

The optional AV² pilot runs Node.js tests plus a separately installed StrykerJS runner against a fictional booking rule: exactly six guests must be accepted. The test execution and mutation are real; the application and release decision are not production evidence.

| Suite | Original code | Core AV² | Optional observation |
| --- | --- | --- | --- |
| Tests for 5 and 7 guests | 2/2 pass | HOLD | TEST_GAP: the mutation that rejects six guests survived |
| Same suite plus the six-guest test | 3/3 pass | EVIDENCE_COMPLETE | DETECTED_BY_SUITE: the boundary assertion fails on the mutation |

## Run with or without the add-on

With Node.js 22+, from the main-branch checkout:

```sh
node experiments/mutation-testing/run-pilot.mjs
cd experiments/mutation-testing
npm ci --ignore-scripts --no-audit --no-fund
node run-pilot.mjs --with-stryker
```

Only the last run needs the optional package installation. The regular AV² verdict is identical in both modes. Unknown, stale, or damaged reports do not count as success, and no result can approve or block a merge or deploy. The lab maps the mutation to a business rule with a reviewed mapping, not AI inference, and does not authenticate external CI reports. Raw mutation reports may contain source code; keep them local for private projects.

[Versioned technical guide](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/experiments/mutation-testing/README.md) · [Magyar kipróbálás](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/experiments/mutation-testing/QUICKSTART-HU.md)
