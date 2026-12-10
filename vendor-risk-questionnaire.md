# Vendor Risk Questionnaire — SAMPLE

> **SAMPLE DOCUMENT.** A due-diligence questionnaire for evaluating third-party vendors before (and during) a business relationship. All vendor names and answers are fictional.

## Instructions

- Completed by the vendor for any service that will **store, process, transmit, or access** organizational or customer data, or that is critical to operations.
- The internal reviewer scores each section and records the overall risk tier in the vendor register.
- Reassess **annually**, and immediately after any vendor security incident.

**Vendor (SAMPLE):** Blue Ridge Payroll Services, LLC (fictional)
**Service:** Payroll processing (SAMPLE)
**Data involved:** Employee names, SSNs, bank account details — *Restricted*
**Reviewer:** Finance Manager (SAMPLE) · **Date:** January 2027 (SAMPLE)

---

## Section 1 — Company and Service Overview

1. Describe the service provided and the data it requires. Why is each data element necessary?
2. Where (countries/regions) is data stored and processed?
3. List all subprocessors with access to our data, and how we are notified of changes.
4. How long have you provided this service, and how many customers of similar size do you serve?

## Section 2 — Security Program and Certifications

5. Do you maintain a written information security program? Who owns it (title, not name)?
6. Do you hold any of the following? Provide report dates: SOC 2 Type II, ISO 27001, PCI DSS, other.
7. When was your last independent penetration test? Will you share an executive summary or attestation letter?
8. How are vulnerabilities managed? State your patch SLAs for critical and high findings.
9. Is data encrypted in transit (TLS 1.2+) and at rest (AES-256 or equivalent)? Who manages the keys?

## Section 3 — Access Control and Authentication

10. Is MFA enforced for all employee access to production systems? For administrative access?
11. How are employee accounts provisioned and removed? How quickly are terminated employees' access revoked?
12. Do you perform background checks on staff with access to customer data?
13. Is customer data ever accessed by your support staff? Under what approval and logging?

## Section 4 — Incident Response and Notification

14. Describe your incident response process and who leads it.
15. **Within how many hours will you notify us of a confirmed or suspected breach involving our data?** (Contract target: 72 hours or less.)
16. Have you experienced a security incident affecting customer data in the past 3 years? If yes, describe the impact and corrective actions.
17. Will you cooperate with our investigation and preserve forensic evidence?

## Section 5 — Privacy and Data Handling

18. Do you ever sell, share, or use customer data for your own purposes (including model training)? 
19. What is your data retention period after contract termination, and how is deletion verified?
20. How do data-subject requests (access/deletion) involving our data get routed to us?

## Section 6 — Business Continuity and Operations

21. What are your documented RTO and RPO for this service?
22. When were backups last restore-tested? When was your disaster recovery plan last exercised?
23. What is your uptime commitment (SLA), and what service credits apply?
24. Do you carry cyber insurance? At what limit?

## Section 7 — Compliance and Contract Terms

25. Which regulations apply to your service (e.g., GLBA, HIPAA, state privacy laws), and how do you comply?
26. Will you sign our Data Processing Addendum and security exhibit?
27. Do you agree to flow these requirements down to your subprocessors?
28. What is your process for notifying us of material changes to your security posture or ownership?

---

## Internal Review Summary (completed by reviewer)

| Item | Result (SAMPLE) |
|---|---|
| Overall risk tier | **High** (Restricted data — payroll) |
| Certifications reviewed | SOC 2 Type II report, dated within last 12 months (SAMPLE) |
| Key strengths | MFA enforced, encryption in transit/at rest, tested backups (SAMPLE) |
| Key concerns | Breach notification at 72 hours is the contractual maximum, not a target; subprocessor list changes with 30-day notice only (SAMPLE) |
| Conditions of approval | Signed DPA; notification clause tightened to 48-hour target; annual reassessment scheduled (SAMPLE) |
| Decision | **Approved with conditions** (SAMPLE) |
| Next review date | January 2028 (SAMPLE) |

*Sample questionnaire created for a GRC practice portfolio. The vendor, answers, and review are entirely fictional.*
