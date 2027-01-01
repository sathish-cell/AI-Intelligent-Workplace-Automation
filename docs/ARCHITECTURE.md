# Architecture

The project focuses on AI-assisted Intune deployment troubleshooting using Microsoft Graph and Copilot Studio. The first implemented use case is a required Win32 application that fails to install because a prerequisite is missing. The existing Copilot Studio agent was fine-tuned to analyze deployment evidence and propose an approved fix. After engineer approval, the workflow automatically dispatches the Intune remediation and verifies the result. Final end-to-end testing is in progress.

I completed implementation and integration in my lab. Final end-to-end testing is in progress.

## Problem and scenario

An internal application fails on devices missing a prerequisite. A deployment error alone does not establish why. The workflow gathers endpoint facts, associates them with the current deployment, asks Copilot to propose an approved procedure, and validates the proposal before any repair.

The included Application is a harmless stand-in. Its installer requires `runtime.version` containing `1.0`. Without it, installation returns 1603 and writes structured failure evidence. The remediation restores that marker. A later installation creates the application and its health probe. Nothing here claims to install a genuine Microsoft runtime.

## Logical architecture

```mermaid
flowchart TD
  A[Monitor timer: 15 minutes] --> B[Graph report export]
  A --> C[Graph diagnostic run states]
  B --> D[Validated case and evidence]
  C --> D
  D --> E[Azure Table case store]
  F[Copilot Studio recurring trigger] --> G[Entra-authenticated custom connector]
  G --> H[ListCases / GetCase / SubmitProposal]
  H --> E
  K[Approved runbook knowledge] --> F
  R[Separate engineer identity] --> S[Approve API]
  S --> E
  E --> T[Executor timer: 5 minutes]
  T --> U[Fresh Graph evidence and policy checks]
  U --> V[Atomic dispatch claim]
  V --> W[Graph on-demand remediation]
  W --> X[Intune repair package]
  X --> Y[Required-app retry / scheduled diagnostics]
  Y --> A
  D --> Z[Fresh health plus installed status: recovered]
```

## Identity and trust boundaries

Two Function Apps run the same source with different `COMPONENT` settings. The monitor exposes API routes and collects Graph evidence. The executor exposes no usable HTTP routes and owns the privileged remediation permission. Each has a separate system-assigned managed identity.

Copilot calls the monitor API through a custom connector authenticated to a dedicated Entra API application. It receives sanitized case evidence and cannot choose device IDs, URLs, script contents or Graph paths. A separate engineer has the approval role.

Both services are trusted writers of the lab case table. Table ETags enforce compare-and-swap updates. This prevents accidental concurrent dispatch; it is not protection against a compromised trusted writer. Production separation of approval authority would require a separately controlled approval store/service and an independent durable audit sink.

## Workflow details

1. The monitor creates a `DeviceInstallStatusByApp` export with selected columns and a single application filter.
2. Export data is normalized; only exact allowlisted device IDs are eligible. Device IDs are confirmed against `managedDevices` before case creation.
3. Each device/application/configuration revision has one case. Duplicate report observations reuse it.
4. The monitor reads the preassigned detection-only package's run-state output. It resolves the run-state's `managedDevice` relationship rather than treating a run-state ID as a device ID.
5. Evidence must match the configured revision, be recent, and postdate the recorded failure. Cases become `ReadyForAnalysis`.
6. Copilot calls the three connector operations and submits an evidence-backed runbook proposal. Its output is schema-checked.
7. An engineer with a different identity approves a permitted proposal. The agent's identity lacks this role.
8. The executor rereads diagnostics from Graph and reevaluates fixed eligibility rules. With live flags enabled and the kill switch off, it atomically claims the action before calling Graph.
9. A 204 response moves the case to verification. A timeout becomes `DispatchUnknown`; the system never blindly resends a possibly accepted action.
10. Monitoring closes the case only when new evidence shows prerequisite present, application detected and healthy, and a fresh report says installed.

The first lab is intentionally small: one application revision, one runbook, at most three device IDs and one repair attempt per case. Completed/escalated cases do not automatically reopen. A reviewed revision change creates a new generation.

## State machine

```mermaid
stateDiagram-v2
  [*] --> CollectingEvidence
  CollectingEvidence --> ReadyForAnalysis
  ReadyForAnalysis --> AwaitingApproval: supported proposal
  ReadyForAnalysis --> ReviewRequired: unclear evidence
  AwaitingApproval --> Approved: different engineer
  Approved --> DispatchRequested: policy checks and atomic claim
  DispatchRequested --> Verifying: Graph accepts
  DispatchRequested --> DispatchUnknown: ambiguous outcome
  Verifying --> Recovered: new endpoint and report evidence
  DispatchUnknown --> Recovered: new endpoint and report evidence
  CollectingEvidence --> Escalated: deadline
  Approved --> Escalated: deadline
  Verifying --> Escalated: deadline
  DispatchUnknown --> Escalated: deadline
```

## What AI does and does not do

The agent maps evidence to a curated recovery procedure and routes uncertain cases to review. The included structured scenario can also be classified deterministically; it establishes plumbing and safety controls before introducing diverse log formats. Do not advertise a measured AI benefit until you compare it against the rule-based/manual baseline.

Scheduling, authorization, scope enforcement, locks, retries and verification belong to conventional code. AI does not write or run new production PowerShell. No continuously running model is needed: timers collect state and trigger the agent when analysis is required.
