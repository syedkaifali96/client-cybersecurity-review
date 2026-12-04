# Routine Security Review Checklist

Use this as a discussion guide for an authorized periodic or change-triggered review. Tailor it to the client's scope, risk, and policy. A checklist does not prove a system is secure; record unavailable evidence and exclusions.

## Identity and access

- [ ] Admin and service accounts have named owners and appropriate, limited access.
- [ ] MFA and recovery methods are reviewed against client policy.
- [ ] Departed users, stale accounts, guests, and third-party app grants are reviewed where in scope.
- [ ] Privileged access changes and sign-ins are logged and reviewed where available.

## Assets and change

- [ ] In-scope assets, owners, versions, and critical dependencies are reasonably current.
- [ ] Internet-facing services and major integrations are known to the client.
- [ ] Configuration changes and exceptions have an approver and review/expiry date.

## Vulnerabilities and endpoint protection

- [ ] Vulnerability and patch work follows the client’s approved process and is tracked to verification.
- [ ] Endpoint protection coverage, health, alerts, and high-value device safeguards are reviewed where available.
- [ ] Unsupported software and unresolved high-risk findings have owners and plans.

## Data, backups, and recovery

- [ ] Sensitive-data categories and storage/sharing boundaries are understood.
- [ ] External/public sharing and application access are reviewed within scope.
- [ ] Backups are protected and restoration is tested under an approved plan.
- [ ] Recovery dependencies and responsible roles are known.

## Detection and response

- [ ] Relevant logs, alerts, permissions, and retention windows are understood.
- [ ] Incident contacts, escalation path, and response plan are current.
- [ ] The team has practiced a relevant scenario or scheduled an exercise.
- [ ] Recent incidents, near misses, and lessons learned have assigned follow-up owners.

## Close the review

- [ ] Findings include evidence, confidence, risk rationale, and limits.
- [ ] Changes are separately authorized and recorded; the review itself is not change approval.
- [ ] Deferred items have an authorized owner, safeguards, and revisit date.
- [ ] Client receives the agreed summary and next review trigger/date.
