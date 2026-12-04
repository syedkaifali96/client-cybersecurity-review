# AWS and Endpoint Security Guide

Orientation for authorized defensive investigations. Exact tools, events, permissions, retention, response actions, and platform support vary by account, region, license, device, and configuration. Check current official docs and the client's approved plan. Use read-only review first where appropriate; no alert alone authorizes containment.

## AWS accounts and workloads

- Confirm the specific AWS account(s), region(s), workload(s), and authorized action scope. Check whether an account is part of an organization and who owns response decisions.
- Use CloudTrail Event history as one source for recent management activity. AWS documents that it is regional and limited to 90 days of management events; it does not include data events or network activity. Confirm whether trails, event data stores, GuardDuty, and relevant service logs are configured for the question and time range.
- Review GuardDuty findings as potential security issues. Validate the finding context, affected resource, region, timing, and evidence with authorized owners and other relevant records.
- If considering a response such as disabling credentials, changing IAM policies, isolating a workload, or modifying storage access, require explicit approval and a scoped impact/recovery plan. Record the change and verify its result.
- Preserve relevant evidence in the approved location. Do not infer that a clean Event history means no activity if required event types or periods are not covered.

Official starting points: [CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html), [GuardDuty findings](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html), and [AWS incident response guidance](https://docs.aws.amazon.com/security-ir/latest/userguide/incident-response.html). AWS documents CloudTrail Event history's 90-day, regional, management-event limits; data events require a configured trail or event data store. Confirm current product details before use.

## Endpoint security / Microsoft Defender for Endpoint

- Confirm device ownership, onboarding status, operating system, management group, authorized role, and whether it is a critical/high-value device.
- Review the incident/alert context, device inventory, device timeline, and related evidence. Check what the tenant's plan and retention settings make available.
- Treat response actions such as isolation, app restriction, or automated remediation as potentially disruptive. Assess business dependencies, approval, supported platform/version, recovery, and how to verify or undo the action before using it.
- Record action status and evidence in the change/evidence logs. A pending or completed action should be verified in the provider portal and with the service owner.

Official starting points: [Investigate devices](https://learn.microsoft.com/en-us/defender-endpoint/investigate-machines) and [Take response actions on a device](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/respond-machine-alerts?view=o365-worldwide). Microsoft documents plan, role, and device/platform prerequisites; isolation can interrupt network access, so verify applicability and impact for the client before proposing it.

## For another provider or endpoint product

Use the vendor's current official administrator and incident-response documentation. Confirm exact feature names, plan, permissions, event coverage/retention, and supported actions. If the official source cannot be checked, label procedural details unverified and ask the client/vendor to confirm them. Do not invent a click path or issue commands from memory.
