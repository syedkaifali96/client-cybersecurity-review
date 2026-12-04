# Incident Response Checklist

A concise coordination aid for a suspected or confirmed cybersecurity incident. Follow the organization's incident response plan and current official product guidance. This checklist is not a substitute for a qualified incident responder, legal counsel, or required reporting process.

## 1. Recognize and coordinate

- Record the report, time observed, affected service, and current impact. Label the situation **suspected** or **confirmed** based on available evidence; an alert alone may not prove compromise.
- Notify the designated security/IT lead and follow the organization's escalation plan. Assign an incident lead and a note-taker when available.
- Confirm who may authorize investigation and containment. Use an approved out-of-band contact method if the affected email or messaging account may be compromised.
- If safety, critical operations, or active widespread damage may be at risk, escalate promptly to the organization's emergency/security contacts and qualified responders.

## 2. Preserve and assess

- Keep a time-stamped record of observations, decisions, people/roles involved, and actions taken, with timezone.
- Preserve relevant alerts and logs in the approved evidence system, following the organization's retention and evidence-handling rules. Do not delete, alter, or publicly share evidence.
- Gather only information needed to understand scope and impact. Do not paste raw logs, personal data, or secrets into a general AI chat.
- Use authorized, preferably read-only checks first. Compare observations with official provider guidance and known-good context.

## 3. Contain proportionately

- Select containment actions with the incident lead and authorized system owner. Consider business impact, dependencies, evidence preservation, and whether the action could alert an attacker.
- Use the provider's current official response instructions for account or service controls. For suspected account compromise, an authorized administrator may need to secure access and sessions; decide the exact actions from verified evidence and provider guidance.
- Avoid unapproved mass resets, broad shutdowns, wiping/reimaging, deleting suspicious items, or other irreversible steps. If a pre-approved emergency playbook applies, document the trigger and action.
- Record approval, action, timestamp, expected impact, verification, and rollback/recovery plan using the change log.

## 4. Recover and learn

- Confirm the cause and affected scope as far as evidence allows; fix the underlying issue before returning affected services to normal.
- Restore only from trusted sources and approved backups. Verify service function and security controls, then monitor for recurrence.
- Document unresolved risks, client decisions, lessons learned, and follow-up owners. Legal, privacy, insurance, regulator, or law-enforcement notifications depend on facts and jurisdiction; route these decisions to qualified client counsel and leadership.

## Reference

Use the current NIST incident-response guidance as a general planning reference: [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (published April 2025; accessed December 4, 2026). Product-specific response steps should come from that provider's current official documentation.
