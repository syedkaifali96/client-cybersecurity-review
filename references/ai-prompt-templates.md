# Ready-Made AI Prompts

Replace bracketed fields with sanitized information. Remove names, passwords, tokens, private keys, customer records, and other sensitive data before sending anything to an AI service. These prompts support review; they do not grant authorization or approve changes.

## 1. Intake and first-pass triage

> Help me triage this client cybersecurity request using only authorized defensive analysis.
>
> **Reported problem:** [sanitized summary]  
> **Client goal:** [goal]  
> **Systems and environment in scope:** [systems; production/test/unknown]  
> **Authorization and allowed actions:** [confirmed scope, or say unknown]  
> **Known evidence:** [sanitized observations]  
> **Constraints:** [uptime, privacy, dependencies, time]
>
> Separate confirmed facts, assumptions, and unknowns. Do not infer that an alert proves compromise. Identify the few missing details that materially change the advice. If authorization or scope is unclear, do not recommend hands-on changes. Give safe read-only checks first, then conditional next steps with impact, approval needs, verification, and recovery considerations. Mark current product-specific claims that need verification against official documentation. Do not request secrets or unnecessary personal data.

## 2. Review an AI answer or report

> Review the following sanitized cybersecurity advice for this authorized client scope:
>
> **Client context and scope:** [brief, sanitized context]  
> **Advice to review:** [paste sanitized advice]
>
> Separate factual claims, assumptions, and recommended actions. Flag unsupported or outdated claims, advice mismatched to the client, excessive privileges, destructive or production-impacting steps, missing approval, missing rollback, and sensitive-data exposure. For each issue, explain the concern and propose a safer correction. Identify what must be checked in current primary sources; cite those sources if available, otherwise mark the claim unverified. Do not call the system secure based only on this text.

## 3. Build a safe remediation plan

> Draft a defensive remediation plan only within this confirmed authorization:
>
> **Problem and desired outcome:** [summary]  
> **Authorized systems and actions:** [scope and approval]  
> **Environment:** [production/test]  
> **Known facts and evidence:** [sanitized]  
> **Constraints and dependencies:** [details]  
> **Backup/rollback capability:** [known status]
>
> First list assumptions and unresolved questions. Then order actions by priority. For every proposed change include the reason, owner role, prerequisites and approval, user/service impact, a test plan, success verification, and rollback or recovery steps. Prefer reversible tests before production changes. Do not invent product settings or provide disruptive steps outside scope. Verify current product-specific instructions using official sources where possible and cite them; otherwise label them unverified. Do not request or expose secrets.
