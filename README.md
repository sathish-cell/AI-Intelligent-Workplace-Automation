# AI-assisted Intune deployment troubleshooting with Microsoft Graph and Copilot Studio

The project focuses on AI-assisted Intune deployment troubleshooting using Microsoft Graph and Copilot Studio. The first implemented use case is a required Win32 application that fails to install because a prerequisite is missing. Copilot Studio analyzes deployment evidence and proposes an approved fix. After engineer approval, the workflow automatically dispatches the Intune remediation and verifies the result.

## The real-world scenario

Imagine an internal application deployed as a required Win32 app. Most devices install it. A few report failure because a required runtime is absent. The Intune installation report identifies the failed devices, but a status or error code alone does not prove the cause. The engineer also needs the device's prerequisite state, installer evidence, application detection result, and a way to confirm that a repair worked.

For a repeatable lab, this repository uses a harmless **Application** stand-in. Its installer expects a simulated runtime marker. Without that marker, it records a missing-prerequisite failure and returns exit code 1603. The repair creates only that marker. A subsequent application installation and health check complete the recovery scenario. The lab does not alter a real shared runtime.

## Solution architecture

```mermaid
flowchart TD
  A[Scheduled monitor] --> B[Graph: Intune app installation report]
  A --> C[Graph: diagnostic run states]
  B --> D[Validated case and evidence]
  C --> D
  D --> E[Copilot Studio agent via authenticated connector]
  F[Approved application runbook] --> E
  E --> G[Structured repair proposal]
  G --> H[Separate engineer approval]
  H --> I[Independent execution policy checks]
  I --> J[Graph: on-demand Intune Remediation]
  J --> K[Approved endpoint repair package]
  K --> L[Fresh endpoint and Intune verification]
  L --> M{Application healthy and reported installed?}
  M -->|Yes| N[Close case with evidence]
  M -->|No or timed out| O[Engineer investigation]
```

The monitor and executor are separate Azure Function Apps with separate managed identities. Copilot receives sanitized case evidence and can submit a proposal. The executor holds the privileged Graph permission, checks current evidence and fixed allowlists, and dispatches only a precreated Intune Remediations package. [Detailed architecture and state machine](docs/ARCHITECTURE.md)

## How one case moves through the system

1. **Detect:** A scheduled workflow exports `DeviceInstallStatusByApp` through Microsoft Graph. It creates a case only for the configured application and allowlisted lab devices.
2. **Collect evidence:** A detection-only Intune package checks the simulated runtime, application detection, and the installer failure record. The monitor reads its run-state output through Graph.
3. **Analyze:** Copilot Studio reads the sanitized case and approved Application runbook. It submits a structured diagnosis with evidence IDs and a proposed runbook ID. Incomplete or conflicting evidence goes to an engineer.
4. **Approve:** A different engineer identity approves a supported proposal. The agent's connector has no approval operation.
5. **Authorize and repair:** The executor independently checks device scope, application revision, evidence age, prerequisite state, package ID, attempt count, and kill switch. It then asks Graph to run the existing repair package.
6. **Verify:** The workflow waits for fresh diagnostics and a later Intune report. It requires the prerequisite to be present, application detection and health checks to pass, and the report to show installed. An accepted Graph request or successful repair script alone does not close the case.

The initial lab monitors at a proposed 15-minute interval and checks approved cases for dispatch every five minutes. These are configuration choices, not Intune response-time guarantees. Offline devices and delayed reporting remain pending until the case deadline. [API details](docs/APIS.md) Â· [Operations guide](docs/OPERATIONS.md)

## Where Copilot adds value

Copilot's job is to **connect evidence to an approved recovery procedure and explain that choice**. It does not choose arbitrary Graph URLs, write production PowerShell, or decide its own permissions. The first lab scenario has structured evidence and one known runbook, so a deterministic rule can also classify it. That gives the project a baseline for comparing the agent's decisions with engineering review before adding varied installer logs or more applications.

Microsoft 365 Copilot Chat alone does not run this workflow. The integration uses a **Copilot Studio agent**, its recurrence trigger, and an authenticated custom connector. The connector definition, agent instructions, and runbook knowledge are in `copilot/`. An existing Copilot Studio agent has been fine-tuned and reused for this solution; its behavior is included in final testing. [Connectivity setup](docs/CONNECTIVITY.md)

## Security model

Enterprise device repair needs an independent control boundary around AI recommendations:

| Control | How this lab applies it |
| --- | --- |
| Limited agent access | The connector exposes case reading and proposal submission; it exposes no approval or execution tool. |
| Separate identities | Monitor, executor, agent connection, and engineer reviewer have distinct roles. |
| Fixed action scope | Device IDs, application revision, runbook, and remediation package come from trusted configuration. |
| Fresh evidence | Diagnostics must match the current revision and be recent enough for the case. |
| Duplicate protection | A case is claimed before dispatch; an ambiguous network outcome is never blindly resent. |
| Safe defaults | Live Graph and remediation flags start disabled; the kill switch starts enabled. |
| Data minimization | Copilot receives structured facts rather than full device logs or Graph credentials. |
| Verified result | Endpoint health and a fresh Intune installed status are required before closure. |

These are application controls, not a claim that the lab has completed a production security review. The current Azure template uses public HTTPS endpoints and a shared case table. Private networking, immutable audit storage, and stronger separation of approval authority remain future work. [Security design and remaining risks](docs/SECURITY.md)

## My lab implementation plan

| Phase | Goal | Current status |
| --- | --- | --- |
| 1. Local baseline | Reproduce failure, collect evidence, simulate the case and test repair | **Completed in my lab** |
| 2. Intune package | Upload Application and diagnostic/repair packages to isolated test devices | **Completed in my lab** |
| 3. Graph access | Validate export schema, IDs, report states, run-state output, and permissions | **Completed in my lab** |
| 4. Hosted monitor | Deploy Azure resources with repair disabled and observe real failures | **Completed in my lab** |
| 5. Copilot agent | Connect the custom connector, knowledge, and recurring analysis | **Completed in my lab** |
| 6. Approved repair | Test engineer approval and a single controlled Graph dispatch | Under final testing |
| 7. Recovery verification | Measure actual app retry, diagnostic refresh, and report latency | **Under final testing** |
| 8. Evaluation | Compare Copilot proposals with engineer findings and record cost/safety results | **Under final testing** |

Each phase has acceptance checks in the [detailed implementation plan](docs/PLAN.md). The [step-by-step lab setup](docs/LAB-SETUP.md) gives the build sequence and tenant configuration steps.

## What is included

| Folder/file | Purpose |
| --- | --- |
| `recovery/` | Python workflow engine, Graph adapter, optimistic-concurrency stores, authorization and offline demonstration |
| `function_app.py` | Azure Functions HTTP API and separate monitoring/execution timers |
| `endpoint/` | PowerShell diagnostic, detection and repeat-safe repair scripts; a reproducible test application |
| `copilot/` | Importable custom connector definition, agent instructions, proposal schema and approved knowledge |
| `infra/` | Bicep deployment template, parameters and Entra API registration fragment |
| `scripts/` | Script bundling, Win32 packaging, Function packaging, Graph inspection, approval and test helpers |
| `tests/` | Workflow, dispatch safety, parsing and authorization tests |
| `config/` | Lab configuration template with live scope empty by default |
| `docs/` | Architecture, implementation plan, API details, connectivity, security and operations |

## Run locally

Use Python 3.12 and Windows PowerShell for the endpoint tests. Commands run from this directory; the ampersand in its name is safe when the path is quoted.

```powershell
Set-Location -LiteralPath 'C:\AI_SCCM&Intune Projects\Copilot & Graph Implementation'
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m recovery.demo
.\scripts\Invoke-Tests.ps1 -Python '.\.venv\Scripts\python.exe'
.\scripts\Build-EndpointScripts.ps1
```

If the virtual environment already exists, skip its creation. The offline demo and core tests use standard-library Python only; Azure/API tests require the listed packages. The demo uses a **simulated proposal and simulated Graph response**. It does not call an AI model or modify endpoints.

The PowerShell test creates a unique folder under `artifacts/`, exercises the lab application there, and retains its evidence. It does not install a real shared runtime.

## Important implementation boundaries

- The initial application and prerequisite are deliberately simulated. A production application needs its own tested diagnostic and remediation adapters.
- An existing Copilot Studio agent has been fine-tuned and connected for this use case. Readers can adapt their own agent using the supplied instructions and connector definition.
- Live Graph access and remediation are disabled by default; the kill switch defaults on.
- Automatic dispatch follows a human approval. Unattended repair approval is not implemented.
- Intune's normal required-app retry path is observed. No unsupported forced-reinstall mechanism is used.
- The on-demand remediation and diagnostic run-state APIs use Graph beta.
- No tenant credentials, cloud resources, Graph consents, or Git hosting are provisioned by creating these files.

## Current validation

I completed deployment and integration in my lab using an existing Copilot Studio agent that I fine-tuned for Intune troubleshooting, and I am running final end-to-end tests.

Local checks have passed **44 Python tests**, the PowerShell endpoint scenario, Azure Functions module registration, and Bicep compilation. No measured AI accuracy, recovery-time improvement, or production reliability is claimed. [Full validation record](docs/VALIDATION.md)

The on-demand remediation action and diagnostic run-state APIs currently use Microsoft Graph **beta**. Microsoft documents write-level permission options for creating a report export job, so the monitor identity cannot be described as purely read-only. The repair action does not provide a universal immediate reinstall of a failed Win32 app; the lab must observe the application's normal required-install retry and subsequent reporting. [Microsoft platform references](docs/REFERENCES.md)

## Documentation

- [Architecture and workflow](docs/ARCHITECTURE.md)
- [Implementation phases and acceptance gates](docs/PLAN.md)
- [Local and tenant lab setup](docs/LAB-SETUP.md)
- [Graph and project API reference](docs/APIS.md)
- [Entra, Graph and Copilot connectivity](docs/CONNECTIVITY.md)
- [Security boundaries and threat scenarios](docs/SECURITY.md)
- [Operations, troubleshooting and recovery](docs/OPERATIONS.md)
- [Validation record](docs/VALIDATION.md)
- [Microsoft references](docs/REFERENCES.md)


