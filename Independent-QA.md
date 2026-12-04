## What independent QA owns

QA begins at the proposal. It can challenge conflicting business objectives, dependencies already in the pipeline and relevant versioned rules before the affected work starts. It defines expected behaviour, negative cases and regression obligations independently from the implementation. A different agent name is not independence: keep expected results, trusted fixtures and gate configuration outside the builder's write authority. Unclear rules or contradictory outcomes go to an accountable owner rather than being silently marked green.

## How a false green is stopped

- **Wrong target:** a green report for revision A cannot be reused for revision B after an impacted change. Match the built artifact's immutable digest, not just a branch name or tag.
- **Wrong evidence:** require known check IDs, expected outcomes and the approved versions of the contract and suite. Missing, stale, duplicate or failing required evidence holds the candidate.
- **Wrong trust:** an asserted source label is not proof of who ran a check. A production integration needs independently authenticated producers, protected policy and tamper-resistant evidence storage.
- **Wrong signal:** a check that finds a success toast cannot by itself prove two distinct requests were counted correctly. Run a deliberately faulty variant and confirm that the specific check fails for the intended reason.

## QA has its own improvement loop

An escaped defect, a misleading hold, a new requirement or repeated flaky results can open a QA change. Run the approved and proposed suites against the same known-good reference and same faulty corpus under the same contract. Require the new check to catch the target fault, keep prior critical regressions, and avoid blocking known-good behaviour. Record what changed and why. Keep the existing suite authoritative until a separate reviewer approves the new version. Pin the approved suite and retain a way to roll back a bad QA change.

**Confirmation and regression are different obligations.** Confirmation reruns the original failure. Regression checks that things that already worked still do. Run targeted checks for each meaningful delta; widen on shared interfaces, unclear impact or changes to fixtures, policy or dependencies. Slow journey tests can run in parallel without allowing an affected release to skip required evidence.

[Methodology](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/METHODOLOGY.md) · [Proposal challenge rules](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/PROPOSAL-CHALLENGE.md) · [Wiki home](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki)

## Optional mutation testing

The [optional mutation-testing exercise](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki/Optional-Mutation-Testing) shows a reviewed requirement-to-source mapping and compares the old and new suite on the same business logic. Preserve independently reviewed historical faults in addition to generated mutations.
