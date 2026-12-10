# Access Control Policy — SAMPLE

> **SAMPLE POLICY.** Written for a fictional small organization ("the Organization") to demonstrate policy structure and content. Not an active policy of any real employer.

| | |
|---|---|
| **Policy owner** | IT Manager (SAMPLE) |
| **Approved by** | Operations Director (SAMPLE) |
| **Effective date** | January 1, 2027 (SAMPLE) |
| **Review cycle** | Annual, or after any access-related incident |
| **Applies to** | All employees, contractors, and vendors with access to Organization systems or data |

## 1. Purpose

To ensure access to the Organization's systems and information is limited to authorized individuals, granted at the minimum level necessary, and removed promptly when no longer needed.

## 2. Policy Statements

### 2.1 Unique Accounts
- Every user must have a unique, individually assigned account. Shared accounts are prohibited except for documented break-glass emergency accounts (see 2.7).
- Users are accountable for all activity under their account and must never share credentials.

### 2.2 Least Privilege
- Access is granted based on job role and limited to the systems and data required to perform that role.
- Administrative privileges are granted through separate admin accounts, used only for administrative tasks — never for email or web browsing.

### 2.3 Authentication
- Passwords must be at least 12 characters and not reused from any other service. A password manager is provided and its use is encouraged.
- **Multi-factor authentication (MFA) is required** for: all remote access, all email access, all administrative access, and all systems holding Confidential or Restricted data.
- Legacy authentication protocols that cannot support MFA must be disabled.

### 2.4 Account Lifecycle (Joiner / Mover / Leaver)
- **Joiner:** Accounts are created only on a documented request from the hiring manager, approved before the start date.
- **Mover:** When a user changes roles, access from the previous role is removed before or at the same time new access is granted — access is never simply accumulated.
- **Leaver:** HR notifies IT of departures through the standard checklist. Accounts are **disabled within 4 business hours** of the termination effective time, and removed after 30 days.
- Contractor and vendor accounts must have an expiration date set at creation, not exceeding the contract end date.

### 2.5 Access Reviews
- Managers review their team's system access **quarterly**, confirming each access is still required.
- Privileged (administrative) access is reviewed **monthly**.
- Review results are documented and retained; unconfirmed access is removed.

### 2.6 Remote Access
- Remote access is permitted only through the Organization's approved VPN or managed access tools, from devices meeting baseline security requirements (supported OS, disk encryption, active anti-malware).

### 2.7 Break-Glass Accounts
- Emergency administrative accounts exist for recovery scenarios only. Credentials are stored in the password vault, their use triggers an alert, and every use is reviewed within one business day.

### 2.8 Exceptions
- Any exception to this policy requires a written request, a documented business justification, compensating controls, and an expiration date not exceeding 90 days. Exceptions are recorded in the risk register.

## 3. Enforcement

Violations of this policy may result in access revocation and disciplinary action up to and including termination. Suspected compromise of any account must be reported immediately under the Incident Response Plan.

## 4. Related Documents

- Incident Response Plan
- Asset Inventory
- Risk Register
- Acceptable Use Policy (SAMPLE — companion document)

## 5. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2027-01-01 (SAMPLE) | IT Manager (SAMPLE) | Initial adoption |

*Sample policy created for a GRC practice portfolio. All organizations, roles, and dates are fictional.*
