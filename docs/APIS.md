# API reference

## Microsoft Graph calls made by the project

| Purpose | Method and path | Used by |
| --- | --- | --- |
| Start app report export | `POST /v1.0/deviceManagement/reports/exportJobs` | Monitor |
| Read export job | `GET /v1.0/deviceManagement/reports/exportJobs/{id}` | Monitor |
| Confirm managed-device identity | `GET /v1.0/deviceManagement/managedDevices/{id}?$select=id,operatingSystem` | Monitor and executor |
| Read diagnostic output | `GET /beta/deviceManagement/deviceHealthScripts/{policyId}/deviceRunStates` | Monitor and executor |
| Resolve a run-state target | `GET /beta/deviceManagement/deviceHealthScripts/{policyId}/deviceRunStates/{stateId}/managedDevice?$select=id` | Monitor and executor |
| Dispatch an approved package | `POST /beta/deviceManagement/managedDevices/{id}/initiateOnDemandProactiveRemediation` | Executor only |

The report API version is configurable between v1.0 and beta; validate the report in the chosen version. Export downloads use a separate HTTPS destination returned by Graph, validated against an exact host allowlist. The Graph bearer token is never attached to that download.

### Export body

```json
{
  "reportName": "DeviceInstallStatusByApp",
  "filter": "(ApplicationId eq '<app-guid>')",
  "select": ["DeviceId", "ApplicationId", "AppInstallState", "LastModifiedDateTime"],
  "format": "json"
}
```

Schema assumptions are explicit. The parser supports a JSON list of objects, Schema/Values JSON, CSV and a single-file ZIP containing one of those formats. Unknown shapes fail closed. It has an 8 MB size limit and does not extract ZIP paths to disk.

Record the actual failed/installed values from your lab report before setting the configuration mapping. The template's readable values are illustrative. Conflicting user-context report rows for the same device stop that cycle rather than picking a favorable state.

### Diagnostic output

```json
{
  "schemaVersion": 1,
  "revision": "finance-lab-v1",
  "collectedAtUtc": "2026-12-31T10:00:00Z",
  "runtimePresent": false,
  "missingPrerequisite": true,
  "appDetected": false,
  "appHealthy": false,
  "evidenceIds": ["E1", "E2", "E3"]
}
```

This example is synthetic. The collector reads `preRemediationDetectionScriptOutput` from the detection-only package. The code checks the schema, source revision and timestamp. The device relationship request and output availability must be proven in the actual tenant. An endpoint administrator can falsify local evidence; this is operational telemetry, not hardware-backed attestation.

### Dispatch body

```json
{"scriptPolicyId":"<approved-existing-repair-policy-guid>"}
```

The endpoint and package IDs come from trusted configuration and the case record, never the model. The action is currently beta. HTTP 204 means accepted; it does not establish script delivery or successful recovery. The project does not automatically retry POST requests. A network failure after dispatch is treated as an ambiguous outcome.

## Recovery API exposed by the monitor

All routes require an Entra v2 access token, correct tenant/issuer/audience, allowlisted calling application and the named app role. The API validates the token with PyJWT and Microsoft's signing keys. Authentication is not replaced by a function key.

| Method/path | Required role | Request/result |
| --- | --- | --- |
| `GET /api/cases?state=ReadyForAnalysis` | `Cases.Read` | Returns `{cases:[{id,state}]}` |
| `GET /api/cases/{case_id}` | `Cases.Read` | Sanitized case, revision and evidence; no actual device ID |
| `POST /api/cases/{case_id}/proposal` | `Proposals.Write` | Validates proposal, then records AwaitingApproval or ReviewRequired |
| `POST /api/cases/{case_id}/approve` | `Cases.Approve` | Requires `{"approve":true}` and a different actor from the proposer |

The connector includes only the first three operations. It deliberately omits approval. There is no public execute-script endpoint, diagnostic-upload endpoint or arbitrary Graph proxy.

Example proposal:

```json
{
  "diagnosis": "missing_prerequisite",
  "runbookId": "FINANCEAPP-LAB-PREREQ-V1",
  "evidenceIds": ["E1", "E2"],
  "recommendHumanReview": false
}
```

Extra properties, invalid runbook IDs and nonexistent evidence references are rejected. A recommendation for review moves the case to ReviewRequired. This first version has no automatic path out of that state.

The API returns 400 for malformed data, 403 for denied requests/policy checks, 404 for unavailable resources, 409 for conflicting updates, and 500 for unexpected errors with sensitive details suppressed. Reread a case after 409; do not blindly repeat an action.

## Connection parameters

| Setting | Meaning |
| --- | --- |
| `TENANT_ID` | Entra tenant expected in API tokens |
| `API_AUDIENCE` | API application client ID for v2 tokens, not the Graph audience |
| `ALLOWED_CALLER_IDS` | Comma-separated connector/reviewer client IDs, with no spaces |
| `COMPONENT` | `monitor` or `executor` |
| `TABLE_ENDPOINT` / `TABLE_NAME` | Case table, accessed using workload identity |
| `LAB_CONFIG_PATH` | Config file packaged with the deployment |
| `LIVE_GRAPH_ENABLED` | Enables live tenant polling for that app |
| `LIVE_REMEDIATION_ENABLED` | Allows executor dispatch after approval |
| `KILL_SWITCH` | Any value other than literal `false` blocks new dispatch |

See [CONNECTIVITY.md](CONNECTIVITY.md) for identity registration and [REFERENCES.md](REFERENCES.md) for the Microsoft contracts.
