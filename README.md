# Intune Application Recovery with Microsoft Graph and Copilot Studio

> **Project status: Lab design and development in progress.**
>
> I am currently designing and developing this solution in my lab. This repository documents the proposed architecture, implementation steps, security controls, and validation plan. It does not claim a completed implementation, successful lab results, or production readiness.

The goal is to investigate failed Intune application deployments, select a permitted recovery procedure, and verify recovery through an automated workflow.

**Microsoft Graph provides the management interface. Copilot Studio interprets evidence. Controlled automation executes approved repairs.**

## Read the guide

[Detailed architecture and lab implementation guide](docs/implementation-guide.md)

The guide covers:

- A finance application deployment that fails because a prerequisite is missing.
- Monitoring through Intune report exports and Microsoft Graph.
- Endpoint diagnostics and Copilot Studio evidence analysis.
- Policy-controlled execution of an existing Intune Remediations package.
- Application recovery verification, escalation, and audit records.
- Security boundaries, API limitations, and a reproducible lab test plan.

## What is available today

| Deliverable | Status |
| --- | --- |
| Architecture and scenario documentation | Draft available |
| Lab implementation instructions | Proposed; require tenant validation |
| HTTP and JSON examples | Illustrative; not executed |
| Diagnostic and remediation scripts | Planned; not included |
| Deployed Copilot agent and automation | Not supplied by this repository |
| End-to-end test evidence and performance results | Not yet recorded |

The scenario uses a fictional application. No customer data or claimed customer incident is included.

