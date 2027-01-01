# Entra, Microsoft Graph and Copilot connectivity

These are tenant setup instructions. No registration, consent or connection is created by the local demo.

## 1. Identity map

| Identity | Access |
| --- | --- |
| Monitor Function managed identity | Report export, device/read-state lookups; case-table access |
| Executor Function managed identity | Device/read-state lookups and privileged remediation action; case-table access |
| Recovery API application registration | Defines scopes, roles, audience and single-tenant token policy |
| Copilot connector client application | Requests delegated access to the recovery API; no Graph permissions |
| Dedicated agent connection user | Assigned Cases.Read and Proposals.Write on the API enterprise application |
| Reviewer client application and engineer user | Interactive API access; user assigned Cases.Read and Cases.Approve |

A connector client ID identifies the calling application (`azp`). The user/object ID (`oid`) identifies the actor. The code checks both. Do not assign the approval role to the agent connection user.

## 2. Create the recovery API registration

Create a single-tenant app registration. Configure its Application ID URI as `api://<api-client-id>` and request v2 access tokens. Use `infra/api-registration.fragment.json` as a reference fragment for its scope and app roles; merge the relevant properties into the existing manifest, not by replacing all app settings blindly.

Expose `access_as_user` and define Cases.Read, Proposals.Write and Cases.Approve. Enable assignment requirements on the enterprise application according to your tenant policy, then assign the dedicated connection and reviewer users the appropriate roles.

Set the Function Apps' `TENANT_ID` and `API_AUDIENCE` to this tenant and API application's client ID. Keep the tenant single-purpose for initial tests. The code accepts only v2 tokens issued by the configured public-cloud authority.

## 3. Create and configure the connector client

Create a separate confidential client app registration for the custom connector. Add the delegated `access_as_user` permission on the recovery API and obtain required admin consent. Configure the connector's returned OAuth redirect URI exactly as shown in its configuration page. Do not guess or reuse an unrelated redirect URI.

Copy `copilot/connector.swagger.json` to ignored `copilot/connector.local.json`. Replace:

- `REPLACE-MONITOR-APP.azurewebsites.net` with the deployed monitor host.
- `REPLACE-TENANT` with the tenant GUID.
- `REPLACE-API-CLIENT-ID` with the API app client ID.

In Power Platform/Copilot Studio, import the Swagger as a custom connector. Configure Microsoft Entra OAuth with the connector client's ID and approved credential, the configured tenant's v2 authorization/token URLs and the API scope. If the UI uses a resource field rather than a scope field, use the API Application ID URI as instructed by that connector UI, then inspect the resulting token's non-sensitive claims in a restricted environment. The API requires the API client ID as `aud`, the connector client ID as `azp`, the assigned roles and `ver=2.0`.

Store the client credential only in the connector's secured connection configuration, never in the Swagger, repo, agent instructions or PowerShell examples. Add the connector client ID to `ALLOWED_CALLER_IDS`.

Sign in to the connection as the dedicated agent connection user. Test ListCases and GetCase, then SubmitProposal on a lab case. A successful OAuth sign-in without role claims is not sufficient.

## 4. Configure Copilot Studio

Use the existing agent in the approved environment and fine-tune it for this use case. Readers without an agent can create one first. Add `copilot/agent-instructions.md` as its instructions and `copilot/knowledge/application-runbook.md` as its approved knowledge source. Add the connector operations ListCases, GetCase and SubmitProposal as tools. Configure input mapping so the proposal's four fields are passed as the API body and the current case ID is the path input.

Enable generative orchestration where required for event triggers. Add a recurrence trigger supported in your tenant (for example every 15 minutes). Its instruction is: inspect ReadyForAnalysis cases and process no more than three using the defined tools. Test manually first and avoid repeatedly triggering the agent when no work is pending if cost is a concern.

Current Microsoft documentation describes event-trigger execution using the author's connection credentials. Review each connection and avoid broad personal administrator credentials. DLP policies can block the required triggers or connectors. Validate this setup in the tenant; the repository is not an exported Copilot Studio solution.

For subsequent distribution, export your tested agent and connector as a managed/unmanaged Power Platform solution according to your ALM policy. Keep environment-specific connection references external. Do not commit credentials.

## 5. Graph permissions for the managed identities

Assign Graph **application permissions** to the correct Function App service principals through approved administrator procedures. Graph permissions are separate from Azure RBAC permissions on the case table.

| Operation | Monitor | Executor |
| --- | --- | --- |
| Create report export | `DeviceManagementApps.ReadWrite.All` as one documented option | Not required |
| Read script run states | `DeviceManagementScripts.Read.All` | `DeviceManagementScripts.Read.All` |
| Read managed devices | `DeviceManagementManagedDevices.Read.All` | `DeviceManagementManagedDevices.Read.All` |
| Initiate on-demand remediation | Not granted | `DeviceManagementManagedDevices.PrivilegedOperations.All` |

Microsoft's create-export reference currently lists write-level permissions despite the reporting purpose. Do not describe the monitor's credential as strictly read-only. Validate the selected scope against each actual request. Script API permission documentation has changed; if a relationship request returns 403, investigate the exact contract before adding permissions. Do not grant all listed permissions as a shortcut.

The privileged operation permission is broad. The code's device/policy allowlists constrain this service's behavior, but do not shrink the token's inherent authority. Restrict who can modify the executor deployment, identity, configuration and storage.

The deployed code uses `ManagedIdentityCredential`. Local integration uses `DefaultAzureCredential` with interactive-browser fallback disabled; log in through an approved developer mechanism and verify the actual principal before enabling live access. Never copy a production token into source code.

## 6. Reviewer connection

Create an approved public/native reviewer client app with the API delegated scope and an interactive redirect configuration appropriate to MSAL.PS. Assign the engineer the API's Cases.Read and Cases.Approve roles and add this client ID to `ALLOWED_CALLER_IDS`.

Install your approved MSAL.PS version separately. `Invoke-RecoveryApproval.ps1` obtains an interactive token and sends only the approval body. Use `-Confirm` and review the case before approving. The API rejects self-approval if the proposer and approver have the same object ID.

## 7. Expected validation evidence

Capture redacted results proving: a valid connector can read/propose, an unassigned user cannot read, the agent cannot approve, a reviewer can approve, a different tenant/audience is rejected, the monitor cannot dispatch using its identity, and the executor can dispatch only the configured package through this implementation.

Do not upload token strings as evidence. Document claim names and redacted identifiers only. See [SECURITY.md](SECURITY.md) for boundaries not covered by this lab.
