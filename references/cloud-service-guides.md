# Cloud Email and Storage Investigation Guides

These are orientation guides, not click-by-click procedures. Exact portals, log names, permissions, retention, and available features vary by provider, tenant configuration, license/edition, and date. Confirm the live official documentation and the client's authorized scope before acting. Prefer read-only review first; never make containment or configuration changes just because a log looks unusual.

## Before using either guide

- Confirm written or otherwise documented authorization and the tenant/services in scope.
- Ask for sanitized symptoms and time range. Do not paste raw logs, credentials, private keys, or customer content into a general AI service.
- Use a named client admin or responder with only the permissions needed. Do not ask for or handle a client's password or MFA code.
- Note the time zone, retention limits, relevant log sources, evidence references, and what is not available.
- Treat location, IP reputation, device labels, and user-agent details as clues that need context; none alone proves who used an account.

## Microsoft 365 / Microsoft Entra

For an authorized sign-in or access review:

1. Use Microsoft Entra **sign-in logs** to review relevant sign-in activity and context. Microsoft documents the log types, fields, access path, and interpretation considerations in [Sign-in logs in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins).
2. Use Entra **audit logs** to review relevant directory changes, and the Microsoft 365 admin center's activity/audit views for workload activity where appropriate. Microsoft notes that Entra and Microsoft 365 activity logs do not provide identical complete views; check the relevant service's official documentation.
3. If mail or file access is in scope, have an authorized administrator check relevant mailbox forwarding/rules, delegates, application consent, sharing changes, and access events in the appropriate Microsoft service logs. Confirm exact data source and required license/role first.
4. Preserve relevant records in the client's approved evidence store. Establish whether the logs cover the time period before concluding no activity occurred.
5. If suspicious successful access is supported by evidence, escalate to the incident lead and use current Microsoft response guidance to choose proportionate containment. Record impact, approval, verification, and recovery steps.

Reference: [Audit logs in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs). Both Microsoft pages are official documentation; check their current contents and tenant-specific prerequisites before use.

## Google Workspace

For an authorized sign-in or access review:

1. Review available **User log events** and relevant sign-in details for the account and time range. Check the current Admin Help for required role, edition, data fields, and retention.
2. Review **Admin log events** for relevant administrative changes. If mail or Drive is in scope, consider relevant Gmail and Drive log events or the investigation tool, when available and authorized.
3. Check whether available events cover the requested time period and whether the organization's edition/role exposes the required source. Missing results do not by themselves prove nothing happened.
4. For file-sharing concerns, review the relevant Drive activity and sharing records. Do not remove access or change sharing broadly until an authorized owner approves the precise scope and impact.
5. Preserve relevant records in the client's approved evidence store. If evidence supports unauthorized access, escalate and follow current Google Workspace incident guidance before taking account actions.

Official Google Workspace Admin Help starting points (confirm article availability and applicability for the tenant): [User log events](https://support.google.com/a/answer/4580120), [Admin log events](https://support.google.com/a/answer/4579579), [Gmail log events](https://support.google.com/a/answer/11479100), and [Drive log events](https://support.google.com/a/answer/7061566).

## Avoid these conclusions

- “No logs found” does not mean “no incident”; access, retention, configuration, and edition can limit visibility.
- A foreign or unfamiliar IP/location does not by itself identify an attacker or prove compromise.
- An alert or failed sign-in does not necessarily indicate a successful account takeover.
- Do not tell the client to delete evidence, disable all accounts, or change tenant-wide policies without authorization, context, and a recovery plan.
