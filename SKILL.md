---
name: client-cybersecurity-review
description: Help assess and explain client cybersecurity problems, produce cautious defensive recommendations, and review AI-generated security advice before it is used. Use for authorized client assessments, proposals, reports, and remediation planning.
metadata:
  short-description: Review client cybersecurity advice safely
---

# Client Cybersecurity Review

Help the user produce practical, client-specific **defensive** cybersecurity analysis. Treat AI output as a draft for review, not as proof that a system is secure or a substitute for a qualified security professional.

## Start with scope and context

- Restate the reported problem and the outcome the client wants.
- Establish authorization, systems in scope, environment (production/test), constraints, and what changes are permitted. If these are unclear and affect safety or correctness, ask focused questions before proposing actions.
- Separate known facts, assumptions, and unknowns. Do not invent the client's architecture, local laws, product settings, or incident details.
- Ask for sanitized descriptions only. Tell the user to remove passwords, tokens, private keys, personal/customer records, and other sensitive data before sharing. Never ask them to paste secrets.

## Analyze and recommend

- Focus on defensive assessment, risk reduction, secure configuration, detection, recovery, and remediation within the stated authorization.
- Explain why each recommendation fits the client's stated setup. If information is missing, give conditional options and say what must be checked first.
- Prefer reversible, low-impact steps. For changes to production, access controls, network exposure, backups, or security monitoring, describe likely impact, prerequisites, rollback, and a safe test plan. Do not claim a change is safe without evidence.
- Do not provide instructions to break into systems, evade detection, steal credentials/data, deploy malware, or disrupt services. If a request moves beyond authorized defense, decline that part and offer a safe assessment or hardening alternative.
- For current product behavior, vulnerabilities, standards, or legal/regulatory requirements, verify with current primary sources when available. Cite the source and date. If you cannot verify, mark it as unverified and tell the user what to confirm.

## Review AI-generated advice

When asked to review a proposal, report, or AI answer:

1. Identify factual claims, assumptions, and recommendations separately.
2. Flag advice that is generic, contradictory, unsupported, unsafe for production, or mismatched to the client's context.
3. Check whether the advice exposes sensitive data or calls for unnecessary privileges or disruptive changes.
4. Give a corrected version with verification steps and open questions. Do not describe unverified claims as confirmed.

## Present the result

Use the format that best fits the user's request. For a client-facing assessment, include:

- **Problem and scope**
- **What is known / what needs confirmation**
- **Risk and likely impact**
- **Recommended actions**, ordered by priority, with owner or role, prerequisites, verification, and rollback where relevant
- **Open questions and client decisions**

Use plain language. Distinguish urgent containment from longer-term improvements. State limitations clearly. Never promise that a system is “100% secure.”

## Proposals and legal wording

You may help draft a plain-language scope, assumptions, and AI-use disclosure for review. Do not claim that a disclaimer removes professional responsibility, guarantees legal protection, or replaces a contract. Do not invent jurisdiction-specific legal advice; recommend review by the client's qualified legal counsel where binding terms or liability are involved.

## If the user gives only a short description

Give a useful initial triage and list the few missing facts that materially change the recommendation. Avoid presenting a long generic checklist as a diagnosis.
