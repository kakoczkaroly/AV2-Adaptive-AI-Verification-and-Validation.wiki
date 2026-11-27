## Start with the QA gap you already have

Keep existing delivery, test and monitoring tools. Pick one change type with a clear business rule, a staging path, a known good baseline, and a credible rollback. Avoid starting with irreversible migrations or approvals in regulated workflows. Name a delivery owner, independent QA owner, and release authority; one person may cover multiple low-risk roles, but nobody should silently approve a change to their own evidence or the gate.

| Step | Do this with your existing process | Move forward when… |
| --- | --- | --- |
| 1. Define the contract | Pick one recurring regression. Write the outcome, negative examples, any incompatible changes and rollout limits in the tracker. | A second person or QA agent can check the examples without reverse-engineering the implementation. |
| 2. Run QA in parallel | On the proposal, open a QA task for the same Change Unit. Prepare the expected results before or alongside the first diff. Reuse current API, unit, accessibility or UI checks where they fit. | The QA stream can falsify the proposal and detect a seeded failure before late test handoff. |
| 3. Run a shadow gate | Attach build digest, contract version, suite version and test receipts to CI. Show a verdict without blocking the real pipeline. Compare the verdict to the existing release process. | Wrong-build green, missing evidence and a known regression hold; the known-good reference does not. Outcomes can be reproduced. |
| 4. Enforce in staging | Make the gate required for the pilot scope. Test retry/rebase, missing attestations, outages and rollback. Run proposed QA changes in shadow mode against the same corpus. | One bounded stage release and one rollback are demonstrated; bypass requires a recorded exception. |
| 5. Enable bounded production exposure | Keep approval at the release boundary for the agreed scope. Start small, monitor guardrails, retain a kill switch and make rollback ownership explicit. | Release authority, scope, abort conditions, telemetry and audit trail are clear before any live exposure. |
| 6. Expand based on evidence | Broaden risk tiers and tool integrations after there is a measured baseline. Treat escaped defects and noisy rules as inputs to improve QA. | Detection is earlier or more reliable without unmanageable false holds, and critical regressions remain covered. |

## Measure the pilot

Compare time from meaningful delta to actionable finding, known faults missed, false holds, critical invariants covered, and time to detect or recover from a rollout problem. Record sample sizes and gaps; a fast simulation is not proof of production performance. Give every new check an owner, a trigger and an explanation in the receipt. Required checks that cannot run should hold the affected release, not unrelated work.

**First week:** nominate owners and one flow, run the offline fixtures, then connect one trusted test job read-only. Keep normal approval and deployment unchanged until the team can show where the new gate adds value.

[Full adoption guide](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/ADOPTION-GUIDE.md) · [Adoption diagram](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/demos/av2-adoption-roadmap.svg) · [Wiki home](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/wiki)