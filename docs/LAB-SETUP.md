# Lab setup and execution

## 1. Local prerequisites

Use Windows for endpoint tests, Python 3.12, PowerShell, and Git if publishing. Azure CLI/Bicep or Functions Core Tools are needed only when deploying cloud resources. A suitable Intune/Remediations license, Copilot Studio access and approved connector capacity are tenant prerequisites. Review [Microsoft references](REFERENCES.md).

From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m recovery.demo --output artifacts/demo-result.json
.\scripts\Invoke-Tests.ps1 -Python '.\.venv\Scripts\python.exe'
.\scripts\Build-EndpointScripts.ps1
```

The demo is synthetic. The endpoint test uses `artifacts/endpoint-test-<unique-id>` via a child-process environment override. Outside the test harness, endpoint scripts default to `C:\ProgramData\IntuneRecoveryLab`.

## 2. Create the Intune lab packages

Use an isolated enrolled Windows test VM with no production users. Create a device group containing only the lab VM. Add further devices only after the initial end-to-end run.

### Application Win32 package

Obtain Microsoft's Win32 Content Prep Tool through your organization's approved process, then run:

```powershell
.\scripts\Build-LabWin32Package.ps1 -IntuneWinAppUtilPath 'C:\ApprovedTools\IntuneWinAppUtil.exe'
```

Upload the resulting `.intunewin` file. Configure:

- Install behavior: **System**.
- Install command: `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File .\Install-LabFinanceApp.ps1`.
- Uninstall command: `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File .\Uninstall-LabFinanceApp.ps1`.
- Detection: generated `Detect-LabApp.ps1` as the custom detection script.
- Assignment: Required, lab device group only.
- Return codes: retain the expected failed status for exit 1603; do not map it to success.

The package command uses execution-policy bypass for this unsigned lab package only. Sign scripts and use your organization's approved execution policy before wider use. No real runtime dependency is configured during the deliberate failure test. Add a proper dependency when adapting the finished application package; don't preserve the defect just to exercise automation.

The lab uninstaller removes only the two installed application files. It retains the runtime marker and evidence; it does not recursively delete a directory or remove a shared prerequisite.

### Diagnostic package

Under Scripts and remediations, create a package using generated `Collect-LabDiagnostics.ps1` as detection only. Use system context and 64-bit PowerShell. Assign it to the same lab group on an appropriate test schedule (for example hourly). If signature enforcement is on, sign the generated file with an approved certificate.

### Repair package

Create another package with generated `Detect-LabPrerequisite.ps1` and `Repair-LabPrerequisite.ps1`. Do **not** give this repair package an automatic scheduled remediation assignment that would fix the device before the controlled dispatch. Validate on-demand applicability on the lab device according to your tenant's supported behavior. Record its script policy ID.

The scripts are bundled because Intune uploads each script independently and will not automatically provide `Lab.Common.ps1` next to it.

## 3. Confirm the baseline failure

Install the required app on a fresh lab VM without the runtime marker. Check the actual failed deployment and the local `install-evidence.json`. Wait for diagnostic collection and reporting. Do not manually create a fake success record.

Because installer evidence expires after 120 minutes, arrange a fresh failed attempt while validating the workflow. If real Intune timing exceeds that window, deliberately revise both diagnostic logic and configuration, and document why. Do not simply accept stale evidence.

## 4. Configure identities and Graph access

Follow [CONNECTIVITY.md](CONNECTIVITY.md) before live calls. For an interactive schema inspection:

```powershell
.\scripts\Get-GraphLabSnapshot.ps1 -TenantId '<tenant-guid>' -AppId '<app-guid>' -DiagnosticPolicyId '<diagnostic-policy-guid>'
```

This helper creates a report job and reads the first diagnostics page. It does not dispatch a repair. Inspect the export response, temporary download host, state values and device mapping in a restricted session. Do not copy tokens or download URLs into Git or Copilot.

Copy `config/lab.example.json` to ignored `config/lab.local.json`. Fill in the actual app ID, diagnostic and repair policy IDs and exact Intune managed-device IDs. Set `downloadHosts` to the verified exact export host(s), with no wildcard. Confirm report state values before editing `reportFailedValues` and `reportInstalledValues`; numeric enum strings vary by schema and must not be guessed.

Only after these checks set `tenantValidated` and `reportStateMappingValidated` to true. These flags attest to your checks; they do not perform them.

## 5. Deploy the Azure lab

The Bicep template creates two Linux Consumption Function Apps, separate host-storage accounts and a shared case table with identity-based access. It does not create Entra application registrations, grant Graph permissions or deploy code. Azure resources can incur charges.

Copy `infra/parameters.example.json` to ignored `infra/parameters.local.json` and fill approved values. After signing in to the correct Azure subscription:

```powershell
az bicep build --file infra/main.bicep
az deployment group what-if --resource-group '<lab-resource-group>' --template-file infra/main.bicep --parameters '@infra/parameters.local.json'
az deployment group create --resource-group '<lab-resource-group>' --template-file infra/main.bicep --parameters '@infra/parameters.local.json'
.\scripts\Build-FunctionPackage.ps1 -ConfigPath '.\config\lab.local.json'
```

Use the printed source ZIP for a remote Python build on each generated app:

```powershell
az functionapp deployment source config-zip --resource-group '<lab-resource-group>' --name '<monitor-app>' --src '<printed-source-zip>' --build-remote true
az functionapp deployment source config-zip --resource-group '<lab-resource-group>' --name '<executor-app>' --src '<printed-source-zip>' --build-remote true
```

Alternatively publish the printed staging folder using Functions Core Tools and its remote-build workflow. Do not zip the local Windows `.venv` for Linux deployment. Validate that all six functions load, even though each app runs only its assigned role.

Review current plan/runtime availability in your subscription. The template is a public-endpoint lab topology, not a production private-network design. Build/what-if and actual deployment are separate gates.

Grant the documented Graph application permissions to the correct managed identities, using approved administration procedures. Set monitor `LIVE_GRAPH_ENABLED=true`; leave executor execution flags unchanged. Confirm cases appear before proceeding.

## 6. Connect Copilot

Follow the connector and agent steps in [CONNECTIVITY.md](CONNECTIVITY.md). The source includes the Swagger definition, instructions and knowledge entry. Test all three tool operations interactively before enabling a recurrence trigger. Start with one lab case.

## 7. Approve and dispatch

Use a distinct reviewer account assigned `Cases.Read` and `Cases.Approve`. Read the case and supporting endpoint facts before approving. The helper uses MSAL.PS for interactive authentication:

```powershell
.\scripts\Invoke-RecoveryApproval.ps1 -MonitorUrl 'https://<monitor-app>.azurewebsites.net' -CaseId '<32-character-case-id>' -TenantId '<tenant-guid>' -ApiClientId '<api-app-client-id>' -ReviewClientId '<review-client-id>' -Confirm
```

During the controlled lab window, set executor `LIVE_GRAPH_ENABLED=true`, `LIVE_REMEDIATION_ENABLED=true` and `KILL_SWITCH=false`. It will process approved cases on its timer. Do not enable these settings before permissions, scope, diagnostics and the repair package have been tested.

## 8. Verify and record

Observe actual endpoint execution, then the application's normal required-install retry. The repair script intentionally does not call an undocumented IME retry mechanism. A forced device sync is not claimed to force immediate Win32 retry.

Wait for new diagnostic output and Intune installed status. The case should move to Recovered only after both are available. If not, leave it pending or let it escalate at the configured deadline. Record measured timings in the [validation record](VALIDATION.md).

Return `KILL_SWITCH=true` after the test session. Keep all raw tenant artifacts out of the public repository.
