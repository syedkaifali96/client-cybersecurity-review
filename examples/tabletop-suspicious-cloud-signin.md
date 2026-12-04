# Incident Tabletop Exercise: Suspicious Cloud Email Sign-In

A fictional discussion exercise for an organization that uses a cloud email service. It tests decision-making and coordination; it does not involve live accounts, real customer data, or technical attack steps.

## Setup

- **Duration:** 30–45 minutes, plus a short debrief.
- **Participants:** incident lead, IT/admin, service owner, communications contact, privacy/legal contact as appropriate.
- **Facilitator:** reads the situation updates below and records decisions.
- **Rules:** discussion only. Do not test controls on production systems. Use fictional names and records. Identify who has authority; the exercise itself is not approval for real changes.

## Scenario and timed updates

### Start — 0 minutes

An employee reports an unexpected sign-in alert for their cloud email account. They are not sure whether they approved it. No one has checked the admin logs yet.

**Discuss:** Who owns the response? What scope is approved for initial read-only checks? What do you need to know before calling this a confirmed compromise? How will you contact the employee if their email may be affected?

### Update 1 — 10 minutes

An authorized admin sees one successful sign-in the employee does not recognize, but device and location context are inconclusive. The account has access to shared work files.

**Discuss:** Which records should be preserved? What additional checks are proportionate? Who can approve containment? What service and user impact could containment cause?

### Update 2 — 20 minutes

A mail rule forwarding some messages to an unfamiliar external address is found. The organization has not yet confirmed when it was created or whether files were accessed.

**Discuss:** How will you preserve relevant evidence and establish the time range? Who decides whether to disable the rule, secure sessions, or take other containment steps? What needs a separate approval? Who assesses possible data exposure and notification duties?

### Update 3 — 30 minutes

The employee can no longer access email after an admin change. The team is unsure whether the recovery method is trustworthy. The business asks for service restoration immediately.

**Discuss:** How do you verify the authorized recovery path? What checks are required before restoring access? What is the safe rollback or escalation option if the change caused lockout?

## Success criteria

The group can:

- Separate suspected activity from confirmed facts and record evidence gaps.
- Identify the incident lead, authorized decision-makers, communications path, and escalation triggers.
- Preserve useful records and avoid putting private data into unapproved AI tools.
- Choose proportionate, authorized containment with business impact, verification, and recovery in view.
- Identify who handles privacy/legal notification decisions without guessing about law.
- Document actions, owners, timestamps/time zone, unresolved risks, and follow-up.

## Debrief

- What worked well? What was unclear or delayed?
- Were authority, contact methods, evidence storage, and service recovery defined?
- Which plan, access, logging, or vendor guidance needs updating?
- Assign an owner and due date for each improvement. Store the exercise record in the approved client system.
