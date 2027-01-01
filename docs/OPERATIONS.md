# Operations and troubleshooting

## Start and stop

The monitor polls every 15 minutes by default. The executor checks approved cases every 5 minutes. Copilot's recurrence is configured separately in its tenant environment.

To stop new repairs, set executor `KILL_SWITCH=true`. To stop tenant polling too, set `LIVE_GRAPH_ENABLED=false` on both apps. The kill switch does not recall an action already accepted by Intune. Inspect in-flight cases and endpoint state separately.

An Azure redeployment from the included Bicep resets live execution flags to their safe defaults. Revalidate configuration after every deployment rather than assuming old live settings remain enabled.

## Case interpretation

| State | Meaning / next action |
| --- | --- |
| CollectingEvidence | Failure observed; waiting for fresh, matching diagnostic output |
| ReadyForAnalysis | Copilot may read the case and submit a proposal |
| ReviewRequired | Evidence insufficient; engineer investigation required |
| AwaitingApproval | Supported proposal exists; a different reviewer must approve |
| Approved | Eligible for executor checks, not yet dispatched |
| DispatchRequested | Atomic claim acquired; dispatch completion is not yet known |
| DispatchUnknown | Request may have reached Intune; do not resend automatically |
| Verifying | Request accepted; waiting for new endpoint and report evidence |
| Recovered | Fresh health and installed status confirmed |
| Escalated | Configured deadline exceeded; manual handling needed |

The current deadline is 24 hours from case creation. Monitoring/executor cycles enforce it; if scheduling is broken, no deadline worker runs. Configure external health alerts for missed cycles before wider operation.

## Common failures

**No case appears:** check live monitor flag, table access, app filter, exact device ID, report enum mapping and source timestamps. Confirm there is a Windows managed device at the configured ID. The first implementation ignores failures outside the evidence freshness window.

**Export host rejected:** inspect the authentic Graph job response in a restricted admin session. Validate ownership and add only the exact expected download hostname to configuration. Never broaden to all hosts to bypass the check.

**No diagnostics:** confirm detection-only package assignment, system/64-bit settings, last execution, output length and JSON validity. Verify the run-state relationship call. Repair-package output is not the diagnostic source in this version.

**403 from Graph:** identify the failed endpoint and actual identity. Export creation has write-level permission requirements; script APIs have changed permissions. Do not add blanket permissions without review.

**403 from recovery API:** verify tenant, API audience, token v2 issuer, allowed caller ID and app roles. A Graph access token is the wrong audience. OAuth consent does not replace enterprise app-role assignment.

**App repaired but case not recovered:** distinguish prerequisite repair from application installation. Wait for the real required-app retry, then fresh diagnostic collection and reporting. A successful remediation exit is not application success.

**DispatchUnknown:** inspect Intune and the endpoint before considering another attempt. The design deliberately consumes the single attempt before dispatch. Do not edit the database to reset attempts without an audited investigation.

**Source output changed:** reject unknown schemas. Update parsers and tests using redacted samples, then increment the documented configuration revision when appropriate.

## Resetting a lab scenario

Use a VM snapshot/rebuild for repeatable test setup. The included lab uninstaller removes only the application files; it leaves the simulated runtime and evidence. To test missing-prerequisite behavior again, use a fresh VM or deliberately remove the lab marker in your isolated test procedure.

A new `revision` changes the case key, but it must match the endpoint diagnostic source, installer evidence and Copilot knowledge. Search all occurrences of `finance-lab-v1`, update them consistently, rebuild standalone scripts and packages, and redeploy. Do not use a revision bump merely to bypass an ambiguous in-flight dispatch.

## Observability and retention

Read case history from the case table through an approved administrator workflow. API views intentionally omit real device IDs and audit actors. Current timer logging records bounded summaries and generic failures without payloads; add secure request correlation and an approved alert sink before shared deployment.

Archive sanitized test results in the repository. Keep raw exports, credentials, actual device mappings and transcripts in approved restricted storage. Establish retention and deletion policies before processing employee devices.

## Dependency maintenance

`requirements.lock.txt` records the versions resolved for local validation. Run dependency review/scanning using your organization's approved tooling before deployment, and test upgrades. No claim is made that the dependency set has passed a vulnerability audit or Linux Azure integration.
