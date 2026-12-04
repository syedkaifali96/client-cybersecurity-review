# Threat-Model Worksheet

Use this for a scoped, defensive discussion of what matters, how it could be harmed, and what safeguards fit. Keep diagrams and descriptions sanitized before using AI. This is a planning worksheet, not proof that every threat has been found.

## 1. Goal and boundaries

- Business/service goal:
- In-scope system and trust boundaries:
- Out-of-scope systems and third parties:
- Authorized reviewers and assumptions:

## 2. Important assets

| Asset / data category | Owner role | Confidentiality need | Integrity need | Availability need | Sensitive-data notes |
|---|---|---|---|---|---|
| [asset] | [role] | [low/med/high + why] | [low/med/high + why] | [low/med/high + why] | [category only] |

## 3. Data flows and entry points

For each flow, note source, destination, identity used, transport/storage boundary, and controls. Identify internet-facing services, identity providers, integrations, admin paths, backups, and vendor dependencies where relevant.

| Flow / entry point | Source → destination | Identity / trust boundary | Existing safeguards | Unknowns |
|---|---|---|---|---|
| [flow] | [systems] | [boundary] | [controls] | [unknowns] |

## 4. Threat scenarios

| Scenario | Asset at risk | Preconditions / evidence | Likelihood | Impact | Existing safeguards | Gap / open question |
|---|---|---|---|---|---|---|
| [e.g., account misuse, accidental exposure, service outage, supplier compromise] | [asset] | [facts vs. assumptions] | [use risk guide] | [use risk guide] | [controls] | [question] |

Consider relevant categories without assuming they all apply: identity misuse, phishing/social engineering, misconfiguration, unintended sharing, vulnerable software, malicious insider, supplier/integration risk, data loss, and service disruption.

## 5. Response and priorities

- Top risks and why they matter:
- Preventive, detective, and recovery safeguards to consider:
- Safe validation method and required approval:
- Owner role and priority:
- Evidence or client decision needed next:
- Residual risk after verified safeguards:

Use the risk-scoring guide where a consistent rating is helpful. Keep confidence separate; note what evidence could change the analysis.
