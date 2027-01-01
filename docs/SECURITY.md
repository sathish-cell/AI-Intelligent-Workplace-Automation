# Security design and boundaries

This is a constrained lab implementation, not a production security certification. The design restricts what the agent can request and what the executor can do; tenant policy and infrastructure hardening still matter.

## Implemented controls

- Single configured tenant, audience and v2 issuer; PyJWT validates token signatures and expiry with Microsoft's published signing keys.
- Calling application allowlist plus API app-role checks.
- Separate proposer and approver object IDs; approval is not present in the Copilot connector.
- Separate Function managed identities for monitoring and privileged execution.
- Exact device/policy/runbook allowlists and maximum three lab devices.
- No arbitrary command, script, package URL or Graph route accepted from the agent.
- Live flags off and kill switch on by default.
- Fresh evidence, application revision and prerequisite-state checks before dispatch.
- Atomic state claim before the external side effect, using SQLite transactions locally or Table ETags in Azure.
- One attempt per case; ambiguous POST outcome is never blindly retried.
- Graph token sent only to graph.microsoft.com; export download uses a different request with no bearer token.
- Export host allowlist, HTTPS, redirect rejection, bounded responses and ZIP processing in memory.
- No externally callable evidence-upload endpoint; endpoint summaries are read through Graph.
- Sanitized agent view, limited schema and bounded local case history.

## Data flow

The monitor reads minimal app status fields and a compact diagnostic JSON object. The included script emits no user names, tokens, full paths or raw logs. Copilot sees case IDs, revision, evidence flags and evidence references. Actual Intune IDs remain in the trusted case store/configuration.

For real applications, redesign evidence collection deliberately. Redact secrets and personal data at collection time and retain necessary source references. Do not send whole endpoint log directories to the agent by default.

## Threat scenarios and response

| Scenario | Control or limitation |
| --- | --- |
| Model invents a command or package | Proposal schema rejects it; executor selects configured package |
| Agent asks to approve its own proposal | Role check and different actor requirement |
| Stale telemetry supports the wrong fix | Timestamp/revision validation and fresh Graph read |
| Replayed trigger or concurrent executor | Stable case key and compare-and-swap claim |
| Dispatch response lost | DispatchUnknown; manual investigation before a new revision |
| Malicious download/next-page URL | Exact destination validation; no automatic redirects |
| Compromised managed endpoint | Telemetry may be forged; this is not trusted attestation |
| Compromised monitor/table writer | Can tamper with cases/approval records; lab trusts both service writers |
| Compromised privileged executor identity | Token authority exceeds app allowlists; protect deployment and identity administration |

## What remains for production

The Bicep template uses public HTTPS endpoints and a simple shared case table. It does not configure private endpoints, restricted ingress, WAF/APIM, private DNS or a fully private Power Platform connection path. The code only supports public-cloud Graph/Entra authorities. National cloud adaptation is not implemented.

Both services can write the same table. App-role checks protect API callers, but are not an independent approval trust boundary against compromised infrastructure. A production design should separate proposal, approval and execution authority, add immutable audit export, and define recovery from storage tampering.

The embedded audit trail is bounded to 60 entries; it is operational history, not immutable evidence. Host storage uses generated connection strings in Azure app settings; case-table access uses managed identity. Rotate/restrict host storage credentials and move to identity-based host storage if required by your platform baseline.

Configure Power Platform DLP, connector destination policy, knowledge-source permissions, transcript retention, region/data-movement settings, reviewer access reviews, and alerting. The repository does not enable these tenant controls automatically.

Do not equate "Microsoft tenant" with guaranteed same-region processing. Review Copilot processing, connector destinations, stored transcripts and Azure resources independently. See [Microsoft references](REFERENCES.md).

## Safe operating scope

Keep the initial scenario isolated and synthetic. No automatic reboot, arbitrary uninstall, security-agent disablement, cache purge or generated script execution is included. The repair writes only the lab runtime marker. Real runtime changes require a separate package validation, dependency impact review and rollback design.
