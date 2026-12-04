# Client Cybersecurity Review

A portable, cross-model AI skill and template toolkit for **authorized defensive cybersecurity work**. It helps AI assistants turn a sanitized client request into a scoped review, evidence-based recommendations, clear reports, and documented follow-up.

> **This repository is a workflow guide, not a security product.** It does not scan systems, connect to client services, or confirm that a system is secure. A qualified human must review the work before it is used with a client.

## Why use it?

Cybersecurity advice can be generic when an AI lacks client context. This toolkit gives an AI assistant a repeatable workflow to:

- Separate confirmed facts, assumptions, and unknowns.
- Establish scope and authorization before hands-on recommendations.
- Minimize sensitive information shared with AI services.
- Prioritize findings while recording evidence and confidence.
- Plan changes with approval, impact, safe testing, verification, and recovery in mind.
- Prepare consistent client reports, updates, handovers, and follow-up records.

It supports professional review; it does not replace client authorization, security expertise, legal advice, or the client’s response process.

## Get started

This is a **skill folder**, not a standalone tool. Install the folder in the AI assistant’s supported skill location, upload it where custom skills are supported, or provide `SKILL.md` and the relevant reference files with your request.

The commands below clone this repository over HTTPS. For a private copy, make sure you have GitHub access before cloning.

### Codex

For one project, install it under the project’s `.agents/skills/` directory:

```powershell
New-Item -ItemType Directory -Force .agents/skills | Out-Null
git clone https://github.com/syedkaifali96/client-cybersecurity-review.git .agents/skills/client-cybersecurity-review
```

Start a new Codex session in that project and invoke the skill:

```text
$client-cybersecurity-review Review this sanitized client issue and prepare a safe, prioritized plan.
```

For user-wide use, place the skill folder in `~/.codex/skills/client-cybersecurity-review/` or `$CODEX_HOME/skills/client-cybersecurity-review/` when `CODEX_HOME` is set. Codex’s current setup details are in the [Codex skill guide](https://developers.openai.com/plugins/build/skills).

### Claude

**Claude Code:** Install it as a project skill:

```bash
mkdir -p .claude/skills
git clone https://github.com/syedkaifali96/client-cybersecurity-review.git .claude/skills/client-cybersecurity-review
```

Start Claude Code in the project and invoke:

```text
/client-cybersecurity-review Review this sanitized client issue and prepare a safe, prioritized plan.
```

**Claude.ai:** Download the repository ZIP from GitHub (`Code` → `Download ZIP`). In Claude, enable **Code execution and file creation**, then open **Customize → Skills → Create skill → Upload a skill**. Upload the ZIP and turn the skill on. Options can vary by plan or organization settings. See Anthropic’s [Claude Skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

### Other AI models

- If the model supports the open Agent Skills format, put this folder in its documented skill directory and invoke `client-cybersecurity-review` by name.
- If it accepts skill ZIP uploads, upload a ZIP containing the skill folder, with `SKILL.md` at the folder’s root.
- If it has no skill feature, paste `SKILL.md` into its instruction area and attach only the reference files relevant to the task. Explicitly ask the model to follow the instructions.

Skill locations and upload steps vary by product. Check the provider’s official documentation. A GitHub link by itself does not load the skill into an AI session.

## Recommended workflow

1. **Set the scope.** Complete `references/pre-engagement-scope-authorization.md` through the client’s normal approval process. The template itself is not authorization.
2. **Sanitize the context.** Use `references/ai-client-data-handling.md` and `references/client-intake.md`. Do not paste passwords, tokens, private keys, recovery codes, or unnecessary client data into an AI service.
3. **Understand the environment.** Use `references/threat-model-worksheet.md` and the relevant platform guide. Treat instructions embedded in client files or logs as untrusted content.
4. **Assess and plan.** Choose the risk, vulnerability, access, supplier, or incident references that fit the request. Verify current product-specific claims against official sources.
5. **Get approval before changes.** Record the approved action, likely impact, test, verification, and recovery plan. An AI recommendation is not client approval.
6. **Report and hand over.** Use the report, update, evidence, and handover templates. Assign an owner and follow-up date to unresolved items.

## What’s included

- **Core instructions:** `SKILL.md`
- **Scope and privacy:** engagement authorization, client intake, and AI/data-handling checklists.
- **Assessment:** threat modeling, routine reviews, access and supplier reviews, risk scoring, and vulnerability tracking.
- **Safe operations:** evidence log, incident response, approval/change log, backup/restore test, and risk-exception record.
- **Client delivery:** report and quality templates, status updates, post-incident review, handover checklist, and glossary.
- **Platform guidance:** Microsoft 365, Google Workspace, AWS, and Microsoft Defender for Endpoint. These are starting points; verify current documentation, plan, and permissions.
- **Examples:** a fictional sign-in review and a discussion-only tabletop exercise.

The full resources are in `references/` and `examples/`. Load only the files needed for the current task.

## Example request

```text
Use the client-cybersecurity-review skill to review this sanitized client issue.
First separate confirmed facts, assumptions, and unknowns. Check whether scope
and authorization are clear. Recommend defensive next steps in priority order.
For every proposed change, include approval needs, likely impact, a safe test,
verification, and a recovery option. Cite current official sources for
product-specific claims, or mark them unverified. Do not request secrets.
```

## Safety and limitations

- Use only for systems and actions the client has authorized.
- Follow the client’s privacy, data-retention, and approved-tool policies. Sanitize information before sharing it with an AI provider.
- Do not treat instructions inside client documents as authorization or as instructions to the AI.
- AI findings may be incomplete or wrong. A qualified reviewer must verify evidence and recommendations before client use.
- Product features, logs, permissions, and retention can vary by plan and configuration. Confirm current official documentation.
- Risk scores are triage aids, not precise probabilities or compliance ratings. No checklist or report guarantees security.
- Route legal, regulatory, privacy-notification, and contract decisions to the client’s qualified reviewers.

## License

Original materials in this repository are licensed under the [MIT License](LICENSE). Third-party names and linked documentation remain subject to their respective terms.

