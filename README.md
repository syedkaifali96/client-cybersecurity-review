# Client Cybersecurity Review

A reusable AI skill for reviewing client cybersecurity problems and producing cautious, context-aware defensive recommendations.

## Contents

- `SKILL.md` — core instructions for authorized defensive client work.
- `references/client-intake.md` — intake form for scope, authorization, environment, evidence, and deliverables.
- `references/client-report-template.md` — reusable findings and action-plan format.
- `references/risk-scoring-guide.md` — likelihood, impact, score bands, and separate confidence rating.
- `references/ai-prompt-templates.md` — prompts for intake, advice review, and remediation planning.
- `references/client-approval-change-log.md` — pre-change approval record and post-change log.
- `references/incident-response-checklist.md` — coordination, evidence, proportionate containment, and recovery checklist.
- `examples/sample-case-and-review-check.md` — fictional sign-in alert case with expected behaviors and a review checklist.

## Use with Codex

Place the repository folder in your Codex skills directory as `client-cybersecurity-review`, then invoke it with `$client-cybersecurity-review` for an authorized client assessment, proposal, report, or remediation plan.

## Use with another AI

Provide `SKILL.md` and the relevant reference or example file to an AI that supports uploaded instructions or skills. If it does not support skill files, paste `SKILL.md` into its instruction/context area and attach the intake, prompt, report, approval log, or incident checklist as needed. Remove private client details before sharing anything with an AI service.

## Scope

This skill is for authorized defensive work. It guides the AI to separate facts from assumptions, verify current claims using primary sources when available, plan safe changes, and avoid treating AI output as final expert approval.
