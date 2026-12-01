# PR evidence summary

AV² separates **what changed**, **which assertion was selected**, and **what CI actually ran on the exact candidate**. A green parser can confirm that output is valid JSON without proving that the default output is compact. A reviewed formatting check may already have passed in the full run; the report shows it as an alternative rather than silently accepting the original selection.

| Status | Meaning |
| --- | --- |
| VERIFIED | A reviewed assertion for the changed criterion passed on this candidate. |
| NOT_APPLICABLE | A complete, independently reviewed scope excludes this criterion. A skipped test is not a pass. |
| HOLD | Scope or evidence is missing, unreviewed, failed, or stale. |

From the repository main branch, with Node.js 22+:

```sh
node examples/pr-evidence.mjs
node examples/pr-evidence.mjs --markdown wrong-test
```

The example uses synthetic fixtures. A trusted workflow can render the same JSON or Markdown interface using an existing CI runner, a QA-owned scope and assertion map, and current evidence. It does not choose what CI runs, impose a required check, or authorize merge or deployment.

[Technical guide and diagram](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/PR-EVIDENCE.md) · [Verified GitHub Actions example](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/actions/runs/46597915874)
