# Client Cybersecurity Review

A reusable AI skill for reviewing client cybersecurity problems and producing cautious, context-aware defensive recommendations.

## Contents

- `SKILL.md` — core instructions for authorized defensive client work.
- `references/pre-engagement-scope-authorization.md` — systems, methods, limits, contacts, and client approval before work.
- `references/ai-client-data-handling.md` — safeguards before, during, and after using an AI service with client work.
- `references/client-intake.md` — intake form for scope, environment, evidence, and deliverables.
- `references/threat-model-worksheet.md` — assets, boundaries, data flows, threats, and safeguards.
- `references/routine-security-review-checklist.md` — periodic or change-triggered defensive review topics.
- `references/access-review-worksheet.md` — review and approval record for accounts and privileges.
- `references/supplier-security-review.md` — proportionate supplier due-diligence checklist.
- `references/evidence-log.md` — evidence references and handling notes; follow client policy.
- `references/backup-restore-test-record.md` — plan and outcome record for approved recovery exercises.
- `references/risk-exception-record.md` — client risk deferral, owner, safeguards, and review date.
- `references/client-report-template.md` — reusable findings and action-plan format.
- `references/report-quality-checklist.md` — review of evidence, safety, readability, and release details.
- `references/risk-scoring-guide.md` — likelihood, impact, score bands, and separate confidence rating.
- `references/vulnerability-tracking-workflow.md` — evidence-based vulnerability triage, remediation, and verification tracking.
- `references/ai-prompt-templates.md` — prompts for intake, advice review, and remediation planning.
- `references/client-approval-change-log.md` — pre-change approval record and post-change log.
- `references/client-status-update-templates.md` — neutral progress and incident update formats.
- `references/incident-response-checklist.md` — coordination, evidence, proportionate containment, and recovery checklist.
- `references/post-incident-review.md` — factual review and improvement tracking after response and recovery.
- `references/cloud-service-guides.md` — cautious sign-in/email/storage investigation orientation for Microsoft 365 and Google Workspace.
- `references/aws-endpoint-security-guide.md` — cautious AWS and Microsoft Defender for Endpoint investigation orientation with official docs.
- `references/client-handover-checklist.md` — closeout, ownership, residual risk, and follow-up checklist.
- `references/plain-language-glossary.md` — short explanations of common cybersecurity terms.
- `examples/sample-case-and-review-check.md` — fictional sign-in alert case with expected behaviors and a review checklist.
- `examples/tabletop-suspicious-cloud-signin.md` — discussion-only incident response exercise.

## Use with Codex

Place the repository folder in your Codex skills directory as `client-cybersecurity-review`, then invoke it with `$client-cybersecurity-review` for an authorized client assessment, proposal, report, or remediation plan.

## Use with another AI

Provide `SKILL.md` and the relevant reference or example file to an AI that supports uploaded instructions or skills. If it does not support skill files, paste `SKILL.md` into its instruction/context area and attach the relevant intake, scope, prompt, threat-model, evidence, report, approval, incident, service, handover, or glossary file. Remove private client details before sharing anything with an AI service.

## Scope

This skill is for authorized defensive work. It guides the AI to separate facts from assumptions, verify current claims using primary sources when available, plan safe changes, and avoid treating AI output as final expert approval.


