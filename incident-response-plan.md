# Incident Response Plan — Outline (SAMPLE)

> **SAMPLE DOCUMENT.** This is a practice plan outline written for a fictional small organization. It demonstrates structure and decision-making, not a live operational plan.

## 1. Purpose and Scope

Establish a repeatable process for detecting, responding to, and recovering from cybersecurity incidents affecting the organization's systems and data, minimizing harm and restoring normal operations as quickly and safely as possible.

**Applies to:** All staff, contractors, systems, and data — including suspected incidents. When in doubt, report it. A false alarm costs minutes; a missed incident costs far more.

## 2. Incident Response Team (roles, not just names)

| Role | Responsibility |
|---|---|
| Incident Lead | Declares an incident, coordinates response, makes containment decisions |
| IT / Technical Responder | Investigates, preserves evidence, executes containment and recovery |
| Management Sponsor | Approves business-impacting actions (shutdowns, notifications, spending) |
| Communications Lead | Internal updates and any external/customer notification |
| Scribe | Maintains the incident timeline and decision log in real time |

*In a small organization one person may hold two roles — but the Scribe role is never skipped. If it wasn't written down, it didn't happen.*

## 3. Severity Levels

| Level | Description | Examples | Response Time |
|---|---|---|---|
| SEV-1 | Critical | Ransomware, confirmed data breach, core systems down | Immediate |
| SEV-2 | High | Compromised account, malware on a server, suspicious data transfer | Within 1 hour |
| SEV-3 | Medium | Malware on one workstation, repeated phishing targeting staff | Same business day |
| SEV-4 | Low | Single blocked phishing email, policy violation with no compromise | Next business day |

## 4. Response Phases (aligned to NIST SP 800-61)

### 4.1 Preparation
- Maintain this plan, contact list, and asset inventory; review quarterly.
- Ensure backups exist, are isolated, and restores are **tested**.
- Staff know how to report: one phone number, one email, no blame for reporting.

### 4.2 Detection and Analysis
- Record: who reported it, when, what was observed, affected systems/users.
- Preserve evidence before cleaning anything (logs, email headers, disk/memory where practical).
- Incident Lead assigns severity and declares the incident.

### 4.3 Containment
- **Short-term:** Isolate affected systems from the network; disable compromised accounts; block malicious senders/domains.
- **Long-term:** Apply temporary fixes that let the business operate safely while eradication proceeds.
- Document every containment action and who approved it.

### 4.4 Eradication
- Identify root cause. Remove malware, close the exploited vulnerability, reset credentials for all potentially affected accounts.
- Confirm no persistence mechanisms remain before recovery begins.

### 4.5 Recovery
- Restore from known-good backups; monitor restored systems closely for recurrence.
- Return systems to production in stages, with Management Sponsor approval for SEV-1/SEV-2.

### 4.6 Lessons Learned
- Hold a review within 10 business days of closure.
- Answer: What happened? What worked? What slowed us down? What changes prevent recurrence?
- Every action item enters the **remediation tracker** with an owner and a due date.

## 5. Communication Rules

- Internal updates at a set cadence (e.g., every 2 hours for SEV-1) from the Communications Lead only.
- No speculation about attribution or scope outside the response team.
- External notification (customers, regulators, law enforcement) is decided by the Management Sponsor with legal guidance — never improvised by technical staff.
- If personal data may be involved, start the breach-assessment clock immediately; notification deadlines may apply by law.

## 6. Key Contacts (template)

| Contact | Name | Phone | Email |
|---|---|---|---|
| Incident Lead | (SAMPLE) | (SAMPLE) | (SAMPLE) |
| IT Support / MSP | (SAMPLE) | (SAMPLE) | (SAMPLE) |
| Internet Service Provider | (SAMPLE) | (SAMPLE) | (SAMPLE) |
| Cyber Insurance Carrier | (SAMPLE) | (SAMPLE) | (SAMPLE) |
| Legal Counsel | (SAMPLE) | (SAMPLE) | (SAMPLE) |

## 7. Plan Maintenance

- Reviewed quarterly and after every SEV-1/SEV-2 incident.
- One tabletop exercise per year, minimum — a plan nobody has practiced is a document, not a capability.

*Sample outline created for a GRC practice portfolio. All organizations and contacts are fictional.*
