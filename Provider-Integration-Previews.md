## Keep your CI. Add an advisory evidence report.

| Provider | What was demonstrated | Public starting point |
| --- | --- | --- |
| GitHub Actions | Two hosted runs in a private pilot accepted current evidence and held a prior green receipt with identical build bytes. | [Read-only adapter and workflow template](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/integrations/github-actions/README.md) |
| Azure DevOps | A manually launched private observer matched one Boards revision, the exact native test result, job attempt and build bytes. | [Observer template](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/integrations/azure-pipelines/README.md) |
| Jira Cloud and Xray Cloud | Mocked API responses exercised the read adapter and fail-closed paths. No live tenant is verified. | [Provider adapter and fixture tests](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/integrations/provider-adapters/README.md) |

## What these previews do not authorize

The existing CI still builds and executes tests. AV² associates a reviewed assertion with the exact candidate and publishes an advisory result. Start with one requirement and one PR; keep the observer non-blocking and the release decision with an accountable human. The portable templates are not claims of a drop-in production gate, authenticated deployment approval or universal provider support. Private inputs, logs and access details stay private.

[Read the validation notes](https://github.com/kakoczkaroly/AV2-Adaptive-AI-Verification-and-Validation/blob/main/docs/INTEGRATION-VALIDATION.md) · [Interactive architecture (Hungarian)](https://kakoczkaroly.github.io/AV2-Adaptive-AI-Verification-and-Validation/architecture-hu.html)
