# AV² | Adaptive AI Verification & Validation

**Can you trust a green build if the code and the tests that approve it changed together?** AV² adds an independent assurance strand to the development process you already have. It applies whether a human, an AI agent, or both write the code. The same signal starts both strands: delivery works out what to change; QA challenges the proposal and says what would count as proof. They exchange feedback throughout the turn and meet at the release decision.

![AV² double helix: delivery and independent QA run together; every completed turn ends at a release boundary](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/demos/av2-double-helix.svg?raw=true)

**One completed turn is one release increment, not a chain of six phases.** Within each turn the team challenges the proposal, defines a small change, implements and checks it in parallel, decides whether to release, and observes the result. A failed attempt stays in the same turn. Observation from earlier releases can inform several turns already in progress.

## Architecture at a glance

[Animated double helix (HU)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/architecture-hu.html) · [Static system diagram (HU)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/rendszerabra-hu.html) · [Code-level design (EN)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/low-level-design-en.html#code-architecture) · [Kódszintű műszaki terv (HU)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/low-level-design-hu.html#code-architecture)

## Read the handbook

| Page | Start here if… |
| --- | --- |
| [The Double Helix](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/The-Double-Helix) | You want the model, the verification and validation checkpoints, and a worked example. |
| [Independent QA](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Independent-QA) | You want to prevent false greens, protect regression coverage, and evolve QA safely. |
| [Adoption Playbook](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Adoption-Playbook) | Your team already ships software but QA still runs mostly after development. |
| [Architecture and Integrations](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Architecture-and-Integrations) | You want to wire existing tools, agents, evidence and release controls together. |
| [Run the Prototype](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Run-the-Prototype) | You want a small, reproducible local demo that includes failing cases. |
| [PR Evidence Summary](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/PR-Evidence-Summary) | You want to distinguish reviewed proof, justified omissions, and stale or irrelevant green results. |

## Prototype status

The repository runs a local policy and evidence evaluator, QA-suite replay, and a CDEvents adapter experiment. These are reproducible examples, not a production deployment system. The PR evidence summary on main adds a read-only, criterion-by-criterion view for current CI runs. Hosted GitHub Actions and Azure DevOps pilots produced scoped advisory results. Jira/Xray remains fixture-tested. The public evidence evaluator is deterministic; it does not require an AI model and does not enforce production release decisions.

- [Repository docs](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/README.md) are the versioned technical reference. The Wiki explains how the pieces fit together.
- [Visual demos](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/demos/README.md) show both several release turns and the detail inside a single turn.
- [Open RFC and debate](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/issues/2): bring a false-green scenario, a missing signal, or a counterexample that the model should handle.

*Open RFC by Károly Kakocz.*

## Optional mutation-testing pilot

[Try optional mutation testing](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Optional-Mutation-Testing). See which green tests miss a booking fault, and compare the same AV² report with and without StrykerJS. This is a local advisory example, not release enforcement.


## Provider connections

[Integration previews and pilot evidence](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Provider-Integration-Previews) explain what was actually tested in GitHub Actions and Azure DevOps and what remains fixture-only for Jira/Xray. The setup is advisory and does not change release authority. Follow the [interactive architecture](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/architecture-hu.html) to see where each provider fits.
