# Intune deployment troubleshooting documentation

The project focuses on AI-assisted Intune deployment troubleshooting using Microsoft Graph and Copilot Studio. The first implemented use case is a required Win32 application that fails to install because a prerequisite is missing. The existing Copilot Studio agent was fine-tuned to analyze deployment evidence and propose an approved fix. After engineer approval, the workflow automatically dispatches the Intune remediation and verifies the result. Final end-to-end testing is in progress.

This package contains Markdown documentation only. Start with [README](README.md), then read the [architecture](docs/ARCHITECTURE.md), [implementation plan](docs/PLAN.md), and [API and connectivity guide](docs/CONNECTIVITY.md).

I completed implementation and integration in my lab. The existing Copilot Studio agent has been fine-tuned for this solution. Final end-to-end testing is in progress.

The scenario is a generic application deployment failure. Existing code filenames and technical identifiers are preserved where needed for compatibility with the source project; they do not restrict the solution to a finance application.

Source code, PowerShell scripts, deployment templates and configuration files are intentionally excluded from this Markdown-only distribution. Commands and paths in these documents refer to the full project repository. Review the security and validation documents before adapting the design to your environment.
