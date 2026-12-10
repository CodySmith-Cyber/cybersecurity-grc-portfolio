# Control Mapping Example — NIST Cybersecurity Framework 2.0 (SAMPLE)

> **SAMPLE DOCUMENT.** Maps the practical safeguards of a fictional small organization to the six NIST CSF 2.0 Functions. It demonstrates how everyday controls connect to a recognized framework — the core translation work of GRC.

## How to Read This Table

- **Function / Category** — NIST CSF 2.0 organizing structure.
- **Sample Control** — What the (fictional) organization actually does.
- **Evidence** — The artifact an auditor or assessor would ask for. *If there is no evidence, the control is an intention, not a control.*
- **Status** — Honest self-assessment: Implemented / Partially Implemented / Planned.

## GOVERN (GV) — Organizational context, roles, and oversight

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| GV.OC — Organizational Context | Leadership documents mission, risk appetite, and the systems critical to operations | Signed risk-appetite statement; critical systems list | Partially Implemented |
| GV.RM — Risk Management Strategy | Risks scored on a 5×5 likelihood/impact matrix; scores above threshold require a treatment plan | Risk register; scoring guide | Implemented |
| GV.RR — Roles, Responsibilities, and Authorities | Named owners for security policy, incident response, and access reviews | RACI chart; policy approval signatures | Implemented |
| GV.PO — Policy | Core policies (access control, acceptable use, incident response) approved and reviewed annually | Policy documents with revision history | Implemented |
| GV.SC — Cybersecurity Supply Chain Risk Management | Vendors handling sensitive data complete a risk questionnaire before contract and annually | Completed questionnaires; vendor register | Partially Implemented |

## IDENTIFY (ID) — Know the environment and its risks

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| ID.AM — Asset Management | Hardware, software, data, and SaaS inventoried with owners and criticality | Asset inventory (quarterly review log) | Implemented |
| ID.RA — Risk Assessment | Risk register maintained; new systems assessed before deployment | Risk register; assessment notes | Implemented |
| ID.IM — Improvement | Lessons learned from incidents and exercises feed control updates | After-action reports; remediation tracker | Partially Implemented |

## PROTECT (PR) — Safeguards that reduce likelihood and impact

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| PR.AA — Identity Management, Authentication, and Access Control | Unique accounts, least privilege, MFA on remote/email/admin access, 4-hour leaver deprovisioning | Access control policy; MFA coverage report; access review sign-offs | Partially Implemented (MFA rollout in progress) |
| PR.AT — Awareness and Training | Annual security training plus quarterly phishing-awareness reminders | Training completion records | Implemented |
| PR.DS — Data Security | Encryption in transit and at rest for cloud services; data classified Public/Internal/Confidential/Restricted | Classification standard; vendor confirmations | Partially Implemented |
| PR.PS — Platform Security | Automated patching with a 14-day SLA for critical vulnerabilities; unsupported software removed or isolated | Patch compliance report | Partially Implemented |
| PR.IR — Technology Infrastructure Resilience | Nightly backups with an offline/immutable copy; quarterly restore tests | Backup logs; restore test results | Implemented |

## DETECT (DE) — Find events quickly

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| DE.CM — Continuous Monitoring | Endpoint protection on all workstations; email filtering; firewall logs retained 90 days | Console reports; log retention settings | Implemented |
| DE.AE — Adverse Event Analysis | Alerts triaged daily by IT; unusual events escalated under the Incident Response Plan | Alert/ticket records | Partially Implemented |

## RESPOND (RS) — Act when something happens

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| RS.MA — Incident Management | Incident Response Plan with severity levels, roles, and containment authority | Approved IR plan | Implemented |
| RS.AN — Incident Analysis | Scribe maintains timeline and decision log during every declared incident | Incident reports | Implemented |
| RS.CO — Incident Response Reporting and Communication | Single communications lead; management sponsor approves external notification | Communication templates | Partially Implemented |
| RS.MI — Incident Mitigation | Compromised accounts disabled and affected systems isolated before eradication | Incident reports | Implemented |

## RECOVER (RC) — Restore and improve

| Category | Sample Control | Evidence | Status |
|---|---|---|---|
| RC.RP — Incident Recovery Plan Execution | Systems restored from known-good backups in stages, with management approval for high-severity incidents | Recovery records | Implemented |
| RC.IM — Incident Recovery Communication / Improvement | Lessons-learned review within 10 business days; action items enter the remediation tracker with owners and dates | After-action reports; remediation tracker | Implemented |

## What This Mapping Shows

- **Coverage is uneven, and that's normal.** The honest "Partially Implemented" entries are the roadmap — they become risk-register items and remediation tasks, not embarrassments to hide.
- **Govern is not paperwork for its own sake.** The GV function is what makes the other five functions someone's actual job, with budget and authority behind them.
- **Evidence is the difference between a control and a claim.** Every row names the artifact that proves the control operates.

*Sample mapping created for a GRC practice portfolio, based on the NIST Cybersecurity Framework 2.0. The organization and its control states are fictional.*
