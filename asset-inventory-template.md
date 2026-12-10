# Asset Inventory Template — SAMPLE

> **SAMPLE DOCUMENT.** All entries below are fictional examples showing the template in use. An asset inventory is the foundation of a security program: you cannot protect, patch, or govern what you do not know you have.

## Purpose

Maintain a current, authoritative record of the organization's hardware, software, data, and cloud services so that risk assessments, patching, incident response, and audits are based on facts instead of guesswork.

## How to Use This Template

1. One row per asset. If it stores, processes, or transmits organizational data, it belongs on the list.
2. Every asset gets a named **owner** — a person, not a department.
3. Classify data honestly. Over-classifying everything makes the classification meaningless.
4. Review quarterly, and update whenever an asset is purchased, retired, or reassigned.
5. Assets discovered in scans that are **not** on this list are findings, not paperwork errors — investigate them.

## Asset Inventory (sample entries)

| Asset ID | Asset Name | Type | Owner | Location | Data Classification | Criticality | Operating System / Version | Support Status | Notes |
|---|---|---|---|---|---|---|---|---|---|
| HW-001 | FILE-SRV-01 (SAMPLE) | Server | IT Manager (SAMPLE) | Main office server room | Confidential | High | Windows Server 2022 | Supported | Hosts shared drives; backed up nightly |
| HW-002 | FIN-WS-03 (SAMPLE) | Workstation | Finance Manager (SAMPLE) | Finance office | Confidential | High | Windows 11 Pro | Supported | Used for payroll and vendor payments |
| HW-003 | FRONT-DESK-01 (SAMPLE) | Workstation | Office Manager (SAMPLE) | Reception | Internal | Medium | Windows 11 Pro | Supported | Shared-use; auto screen lock enforced |
| HW-004 | FW-EDGE-01 (SAMPLE) | Network device | IT Manager (SAMPLE) | Server room | Internal | High | Vendor firmware, current | Supported | Perimeter firewall; config backed up monthly |
| SW-001 | Microsoft 365 (SAMPLE) | SaaS / Productivity | IT Manager (SAMPLE) | Cloud | Confidential | High | N/A | Supported | Email, documents, collaboration |
| SW-002 | QuickBooks Online (SAMPLE) | SaaS / Finance | Finance Manager (SAMPLE) | Cloud | Restricted | High | N/A | Supported | Accounting and invoicing; MFA enforced |
| SW-003 | CRM Platform (SAMPLE) | SaaS / Business | Operations Manager (SAMPLE) | Cloud | Confidential | Medium | N/A | Supported | Customer contact records |
| DATA-001 | Customer records (SAMPLE) | Data set | Operations Manager (SAMPLE) | CRM + M365 | Confidential | High | N/A | N/A | Names, contact details, service history |
| DATA-002 | Payroll records (SAMPLE) | Data set | HR Lead (SAMPLE) | Finance SaaS | Restricted | High | N/A | N/A | Highest sensitivity; access limited to HR/Finance |

## Blank Template (copy for new assets)

| Asset ID | Asset Name | Type | Owner | Location | Data Classification | Criticality | Operating System / Version | Support Status | Notes |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

## Field Definitions

- **Asset ID** — Unique identifier using a prefix by type (HW, SW, DATA, NET, SVC).
- **Type** — Hardware, software, SaaS, data set, network device, or service.
- **Owner** — The individual accountable for the asset's security and lifecycle.
- **Data Classification** — Public / Internal / Confidential / Restricted (highest sensitivity).
- **Criticality** — How much the business is affected if the asset is unavailable or compromised (High / Medium / Low).
- **Support Status** — Whether the asset still receives vendor security updates. Unsupported = automatic risk-register entry.

## Review Log

| Date | Reviewer | Changes Made | Next Review |
|---|---|---|---|
| 2027-01-05 (SAMPLE) | IT Manager (SAMPLE) | Quarterly review; retired 2 workstations; added CRM platform | 2027-04-05 |

*Template maintained as part of a GRC practice portfolio. All sample data is fictional.*
