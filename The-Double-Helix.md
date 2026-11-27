## Two independent strands, one release boundary

Delivery and QA start from the same observation, not from each other's conclusions. Delivery owns the business hypothesis and implementation. QA owns its challenge and the evidence it can defend. A QA finding sends a precise correction back to delivery; a new delta or changed assumption sends impacted checks back to QA. A turn completes only when an increment is actually released. Production observation starts at exposure and overlaps other turns. One diagram with six coils represents six release increments, not six steps of one release.

| Exchange | Verification: did we meet the stated rule? | Validation: is it the right rule or outcome? |
| --- | --- | --- |
| Challenge the proposal | Check the source, cohort, rule versions and dependencies. Look for conflicts with in-flight changes or applicable privacy and compliance requirements. | Test whether the signal reflects a real problem or just tracking drift; seek a counterexample to the proposed benefit. |
| Define a Change Unit | Check scope, dependency links, invariants and testability before code exists. | Validate scenarios and negative cases against actual user and business needs. |
| Build and check continuously | Apply precise static checks at line or diff level; run contract and regression checks at the smallest meaningful executable boundary. | Exercise the changed behaviour with independently written examples. Widen to journeys and non-functional checks at integration. |
| Reconcile at the release boundary | Check that the evidence matches the candidate, policy, suite and required fixtures; enforce the release rules for the affected scope. | Review system-level and user outcomes appropriate to the proposed exposure. |
| Observe and feed back | Check event integrity, environment and rollout guardrails. | Compare the intended outcome with the observed one, using a suitable comparison when possible. Feed new problems into discovery and regression. |

## What is a Change Unit?

The smallest change you can independently trace, check and, where practical, reverse. Give it a stable ID and versioned contract: intended outcome, baseline, scope, invariants, dependencies, required evidence and rollout/rollback conditions. A user story can be a readable view; the versioned contract is what tools can act on. If two changes cannot safely ship independently, group them or agree an explicit compatibility contract.

## Example: count quote requests correctly

1. A signal suggests retries inflate conversions. While delivery proposes a fix, QA confirms the signal and pins two requirements: A,A counts once; A,B counts twice.
2. A candidate returning one for every non-empty input passes the retry check and fails the distinct-request regression. Only that affected candidate is held.
3. A corrected candidate must rerun impacted checks for its own digest. The relevant cross-component check validates the reporting path; a success toast alone does not.
4. After an authorized rollout, compare the metric and operational guardrails. Monitor this release while assurance starts on the next one.

[Machine-readable example](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/examples/change-unit.json) · [Implementation detail](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/IMPLEMENTATION-PLAN.md) · [Visual demos](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/demos/README.md) · [Wiki home](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki)