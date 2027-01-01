# My lab implementation plan

The project focuses on AI-assisted Intune deployment troubleshooting using Microsoft Graph and Copilot Studio. The first implemented use case is a required Win32 application that fails to install because a prerequisite is missing. The existing Copilot Studio agent was fine-tuned to analyze deployment evidence and propose an approved fix. After engineer approval, the workflow automatically dispatches the Intune remediation and verifies the result. Final end-to-end testing is in progress.

I completed stages 1 through 6 in my lab. Stages 7 and 8 make up the final testing and evaluation phase, which is in progress. The acceptance checks below describe what I verify in my lab. Readers can use the separate lab setup guide to adapt the workflow to their own environment.

| Phase | Work and source files | Acceptance gate |
| --- | --- | --- |
| 1 â€” Local baseline | `recovery/demo.py`, `tests/`, `endpoint/`, `scripts/Test-EndpointLab.ps1` | Offline case reaches Recovered; endpoint failure and repair reproduced |
| 2 â€” Intune package | Build standalone scripts; package Application; assign to lab devices only | Required install fails as expected; diagnostic output matches schema |
| 3 â€” Graph access | Configure identities and consent; validate report export and run states | Correct IDs, state values, timestamps and output confirmed using actual tenant data |
| 4 â€” Hosted monitor | Deploy infrastructure and source with repair disabled | New failed deployment creates one case; duplicate and stale observations are rejected |
| 5 â€” Copilot | Import connector; configure OAuth, roles, knowledge and recurring trigger | Agent submits supported/uncertain proposals correctly; cannot approve |
| 6 â€” Approval and executor | Assign distinct reviewer; test denied actions; enable scoped repair | One approved case causes one action; timeout does not cause a resend |
| 7 â€” End-to-end verification | Observe real Intune retry and diagnostics/report refresh | Case closes only after fresh endpoint health and installed status |
| 8 â€” Evaluation | Inject adverse cases; measure costs, latency and diagnosis agreement | Document results and limitations; no unsupported production claims |

## Before each live phase

Confirm device scope and application revision; retain a clean snapshot or rebuild path for test devices. Keep an engineer present for the first live dispatch. Use a valid maintenance period for the lab; this version has no calendar integration or automatic maintenance-window policy.

## Test matrix

- Healthy device: no prerequisite repair.
- Missing runtime plus matching installer evidence: correct proposal.
- Generic error without supporting evidence: review required.
- Different application revision: reject.
- Stale/future diagnostics: reject.
- Wrong or missing permissions: no action.
- Unknown device, policy or runbook: reject.
- Same proposer and approver identity: reject.
- Duplicate event/concurrent workers: no duplicate dispatch.
- Graph 204 without endpoint execution: remain pending.
- Network timeout during POST: unknown outcome; no automatic resend.
- Offline device: pending until deadline, then escalation.
- Runtime repaired but application not installed: not recovered.
- Application healthy but report stale: not recovered.
- Kill switch enabled: no new dispatch.
- Instructions embedded in evidence: cannot grant access or add an action.

## Results to measure

Record detection latency, analysis agreement with an engineer, false repair proposals, approval wait time, dispatch-to-execution delay, app retry delay, report refresh delay, verified recovery rate and cost per case. A successful local test is not a measurement of Intune service latency or AI accuracy.

## Future scope, not implemented

Real MSI/runtime adapters, multi-runbook selection, controlled log excerpts, ITSM integration, persistent alerts, immutable audit export, network isolation, separate approval storage, automated safe approvals, deployment rings and production support procedures require further work. Keep these out of current capability claims.
