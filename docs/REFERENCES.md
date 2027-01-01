# Microsoft references

Reviewed for this project on 31 December 2026. Recheck API contracts and tenant availability before implementation. These references describe platform capabilities; they are not proof that this project was deployed.

- [Export Intune reports through Graph](https://learn.microsoft.com/en-us/intune/device-management/reports/export-graph-apis) — export job flow, formats and limits.
- [Available report schemas](https://learn.microsoft.com/en-us/intune/device-management/reports/ref-graph-available-reports) — DeviceInstallStatusByApp columns and filter.
- [Create export job permissions](https://learn.microsoft.com/graph/api/intune-reporting-devicemanagementexportjob-create?view=graph-rest-1.0) — documented write-level permission options.
- [List diagnostic run states](https://learn.microsoft.com/en-us/graph/api/intune-devices-devicehealthscriptdevicestate-list?view=graph-rest-beta) — beta run-state list and script permissions.
- [Run-state resource and managedDevice relationship](https://learn.microsoft.com/en-us/graph/api/resources/intune-devices-devicehealthscriptdevicestate?view=graph-rest-beta) — output fields and relationship.
- [On-demand remediation action](https://learn.microsoft.com/en-us/graph/api/intune-devices-manageddevice-initiateondemandproactiveremediation?view=graph-rest-beta) — action body, permission and 204 response.
- [Intune Remediations](https://learn.microsoft.com/en-us/intune/device-management/tools/deploy-remediations) — licensing, script behavior, output limits and device connectivity.
- [Graph access for Intune](https://learn.microsoft.com/en-us/intune/intune-service/developer/intune-graph-apis) — permission guidance and script API changes.
- [Copilot Studio event triggers](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers-about) — recurrence/event operation and connection identity considerations.
- [Copilot Studio data policies](https://learn.microsoft.com/en-us/power-virtual-agents/admin-data-loss-prevention) — connector and trigger controls.
- [Copilot Studio security governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance) — administrative controls.
- [Copilot Studio data locations](https://learn.microsoft.com/en-us/microsoft-copilot-studio/data-location) — geography and exceptions.
- [Cross-geography generative AI data settings](https://learn.microsoft.com/en-us/microsoft-copilot-studio/manage-data-movement-outside-us) — processing-location considerations.
- [Functions infrastructure as code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code?tabs=linux) — Function App resource configuration.
- [Azure Storage roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage) — Table Data Contributor scope and authority.
