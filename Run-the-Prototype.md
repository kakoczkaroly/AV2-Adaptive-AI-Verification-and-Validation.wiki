## Run locally (Node.js 22+, no dependencies or account)

From a checkout of the AV² repository:

```sh
git clone https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation.git
cd AV2-Adaptive-AI-Verification-and-Validation
node examples/quote-assurance.mjs
node examples/cdevents-assurance.mjs
node --test tests/assurance.test.mjs tests/cdevents.test.mjs
```

| Case | Expected result |
| --- | --- |
| Current required QA evidence matches the candidate | ELIGIBLE, with no deployment authority |
| Cross-account counting defect | HOLD, because a required check failed |
| Green report belongs to another build | HOLD, because evidence is stale or for the wrong artifact |
| Event says success but independent evidence is missing | HOLD |
| A revised suite catches a new defect but drops a critical regression | Not ready for independent review |

The demo's fixtures are fictional. Use them to reproduce gate and regression behaviour, not to claim production effectiveness. The examples use public code and no secret keys. Don't feed real customer records or arbitrary external packets into this demo.

## Compare local context retrieval (draft pilot)

The [agentic retrieval trial](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/pull/31) compares fixed excerpts, exact text matching and bounded, model-directed retrieval. It is an opt-in draft, not a change to the default or to a CI gate. The model can ask for approved, revision-pinned ranges, but an independent check still decides whether the evidence is sufficient. See the [experiment and promotion criteria](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/a0a3b950354540a3ed593d6dbcd31c3b28162879/experiments/agentic-context/README.md#promotion-criteria).

## Try the CLI packet interface

```sh
node examples/quote-assurance.mjs --policy > av2-policy.json
node examples/quote-assurance.mjs --packet > av2-packet.json
node framework/cli.mjs av2-policy.json av2-packet.json
```

The trusted policy pins contract, suite, source and expected checks; the packet describes the candidate and an independent report. Exit codes: **0** eligible, **2** hold, **1** invalid invocation or unreadable/invalid input file. The sample checks that the source label matches but cannot authenticate who produced it.

[Framework reference](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/framework/README.md) · [CDEvents walkthrough](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/CDEVENTS-EXPERIMENT.md) · [Wiki home](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki)

## Optional mutation testing

The [optional mutation-testing pilot](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Optional-Mutation-Testing) uses a real StrykerJS run to check whether the six-guest boundary test detects a deliberate fault. AV² can run the same example without any npm installation.
