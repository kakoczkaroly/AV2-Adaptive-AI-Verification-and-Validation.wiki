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

## Follow the versioned evidence chain

For each business criterion, follow **requirement revision → QA-reviewed assertion → observed CI run → exact tested commit and artifact**. SHA-256 identifies the reviewed source and test versions, and the artifact that ran. A digest identifies bytes; it does not authenticate their producer by itself.

A green observation can still be insufficient: a parser may pass without proving compact JSON, or a result may belong to a previous build. The report keeps the missing link visible and does not quietly substitute an alternative test. In the synthetic examples, all-green is **HOLD** with 8 passing tests and only 4 of 5 applicable conditions verified; ready shows a complete chain; stale is **HOLD** and omits the current run and tested-build link.

```sh
node examples/pr-evidence.mjs --chain all-green
node examples/pr-evidence.mjs --chain ready
node examples/pr-evidence.mjs --chain stale
```

This is a **KAG-inspired trace of explicit links**, not an OpenSPG integration, graph database or automatic graph discovery. RAG (including agentic retrieval) may help find sources or propose tests, but does not establish proof by itself. CAG, a model-context cache, is not part of this feature. The trace is advisory only and cannot authorize a merge or deployment.

[Evidence chain guide and field definitions](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/PR-EVIDENCE.md#versioned-evidence-chains)

[Technical guide and diagram](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/PR-EVIDENCE.md) · [Verified GitHub Actions example](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/actions/runs/46597915874)


## Optional mutation testing

The [optional mutation-testing pilot](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Optional-Mutation-Testing) adds an advisory observation outside the existing verdict. A timeout or an unverified mutation report is never treated as proof.
