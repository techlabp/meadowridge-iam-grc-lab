# Access Control Policy (`POL-MRHC-AC-01`)

**Document ID:** `POL-MRHC-AC-01`  
**Version:** `1.1`  
**Effective Date:** December 2026  
**Owner:** Security & Compliance Lead (fictional role), IT & Security Operations  
**Applies To:** Windows Server 2022 Active Directory (`corp.meadowridge.test`), domain-joined endpoints (`MRHC-CL01`), departmental file shares (`\\MRHC-DC01`), Okta Workforce Identity, and Microsoft Entra ID  
**Related Artifacts:** [Control Assessment Matrix](../docs/grc-controls.md) | [GRC Findings Log](../docs/grc-findings.md) | [Risk Register](../docs/risk-register.md) | [NIST CSF 2.0 `PR.AA` Gap Assessment](../docs/compliance-gap-assessment.md) | [Multi-IdP Control Comparison](../docs/multi-idp-comparison.md) | [Employee Offboarding Checklist](../docs/offboarding-checklist.md) | [Helpdesk and IAM Tickets](../docs/helpdesk-tickets.md)

---

## 1. Purpose

This policy establishes baseline identity, authentication, authorization, lifecycle, and audit logging requirements for **Meadowridge Healthcare** (fictional organization). It defines the governance standards against which technical configurations, operational procedures, and control tests are evaluated.

## 2. Scope

This policy applies to all workforce accounts, administrative accounts, role-based security groups, domain-joined systems, and identity policies maintained across Meadowridge Healthcare's decoupled on-premises and cloud identity environments:

- **On-Premises Directory & File Services:** `MRHC-DC01` (`corp.meadowridge.test`) and domain-joined workstation `MRHC-CL01`
- **Cloud Identity Providers:**
  - **Okta Workforce Identity:** Authentication policy `AP-MRHC-01` and Dynamic Network Zone `NZ-MRHC-US-Allowed`
  - **Microsoft Entra ID:** Conditional Access policies (`CA-MRHC-01`, `CA-MRHC-02`) and Access Reviews (`AR-MRHC-01`)

## 3. Roles and Responsibilities

- **IT Administrator:** Implements and maintains Active Directory Organizational Units, Group Policy Objects, share/NTFS permissions, Okta Workforce Identity policies, and Microsoft Entra ID Conditional Access and Access Review configurations; executes onboarding, role transfer, and offboarding requests.
- **IT & Compliance Analyst:** Conducts and oversees periodic User Access Reviews, validates control evidence, and tracks remediation of audit findings.
- **HR Coordinator:** Initiates and authorizes onboarding, department transfer, and employee separation requests through documented tickets.
- **Security & Compliance Lead:** Maintains this policy, reviews policy exception requests, and oversees the [Risk Register](../docs/risk-register.md).

---

## 4. Policy Requirements

### 4.1 Password and Account Lockout Standards
- **Minimum Password Length:** At least **14 characters** enforced via Default Domain Policy on `MRHC-DC01`.
- **Complexity and History:** Passwords must meet Windows complexity requirements and cannot reuse any of the previous **24 passwords**.
- **Temporary Passwords:** New-hire and password-reset temporary credentials must require a password change at next logon.
- **Account Lockout:** Accounts lock automatically after **5 consecutive failed logon attempts** for a **15-minute** lockout duration.

### 4.2 Multi-Factor Authentication (MFA) and Sign-In Controls
- **Cloud MFA Requirement:** All workforce and administrative cloud sign-ins must require multi-factor authentication (**Okta Verify / Passkey** under Okta policy `AP-MRHC-01`; **Microsoft Authenticator** under Entra ID Conditional Access policy `CA-MRHC-01`).
- **Weak Factors & Legacy Protocols Prohibited:** Legacy SMS and voice call authenticators must not be enabled in Okta, and legacy authentication protocols (`Exchange ActiveSync clients` and `Other clients`) that bypass modern MFA prompts must be blocked in Microsoft Entra ID (`CA-MRHC-02`).
- **Geographic Sign-In Restrictions:** Okta authentication requests are restricted to **U.S. locations** via Dynamic Network Zone `NZ-MRHC-US-Allowed`. A U.S.-location restriction has not been configured in Microsoft Entra ID.
- **Emergency Break-Glass Access:** Dedicated cloud break-glass accounts (such as `bg-admin` in Entra ID) may be excluded from routine Conditional Access policies only when protected by a long, complex password, restricted from daily operational use, and subject to periodic review.
- **Active Directory Logon Scope:** On-premises Active Directory domain logons currently rely on password-only authentication; extending MFA to Windows domain logons is tracked as an open planned improvement (`RSK-MRHC-06`).

### 4.3 Least Privilege, Role Separation, and Role-Based Access Control
- **Role-Based Security Groups:** Access to resources is assigned through departmental security groups maintained separately across decoupled identity planes (`GG-IT`, `GG-HR`, `GG-Finance`, `GG-ClinicalSupport` in AD and Okta; `SG-MRHC-IT`, `SG-MRHC-HR`, `SG-MRHC-Finance`, `SG-MRHC-ClinicalSupport` in Entra ID), rather than direct per-user permissions.
- **Administrative Role Separation:** In Microsoft Entra ID, personnel with administrative duties must use separate accounts for privileged administration versus daily standard work (for example, `admin-arivera` for scoped IT administration versus `arivera` for daily clinical access in Entra ID).
- **Departmental File Shares:** While SMB share permissions may permit `Authenticated Users`, effective **Modify** access on departmental file shares (`\\MRHC-DC01`)—controlled by NTFS permissions—is limited to the owning department's security group (for example, `GG-Finance` on `\\MRHC-DC01\Finance`), excluding built-in `SYSTEM` and administrative accounts.
- **Role Transfers:** When personnel transfer departments, prior security group memberships must be revoked across all applicable identity planes at the same time new department access is granted.

### 4.4 Employee Offboarding and Deprovisioning
- **Prompt Revocation:** Upon receiving a written HR separation notice, the **IT Administrator** must execute the [Employee Offboarding Checklist (`SOP-MRHC-OFF-01`)](../docs/offboarding-checklist.md) promptly to revoke both on-premises and cloud access.
- **Active Directory Actions:** Disable the user account, reset the password to a random value so the old password cannot be used, remove all `GG-*` security groups (leaving default `Domain Users`), and move the object to the `Disabled Users` OU.
- **Cloud Identity Actions:** Remove assigned role groups (`GG-*` in Okta; `SG-MRHC-*` in Entra ID), revoke active user sessions, suspend or disable the cloud accounts to block sign-in while preserving audit records, and verify authentication denial.

### 4.5 Periodic User Access Reviews
- **Quarterly Reconciliation:** Active memberships across departmental security groups (`GG-*` in AD/Okta and `SG-MRHC-*` in Entra ID) must be reviewed at least quarterly against HR role records using manual reconciliation or automated platform access reviews (such as `AR-MRHC-01` in Entra ID with auto-apply enabled). To maintain review independence, the reviewer must not be the person who made the access changes being reviewed.
- **Drift Remediation:** Any unauthorized or lingering group membership identified during review must be removed promptly and documented with verification evidence.

### 4.6 Audit Logging and Retention
- **Directory Auditing:** Domain controllers must audit **account management** events (including user account and security group membership changes) via Group Policy.
- **Log Capacity Enforcement:** `GPO-MRHC-EventLog-Retention` must remain linked to the `Domain Controllers` OU on `MRHC-DC01`, enforcing a minimum Security Event Log maximum size of **`196,608` KB (192 MB)** (selected as an elevated lab baseline over the default Windows Server setting to prevent premature circular overwrite).
- **Cloud Audit Trail:** Okta System Log events and Microsoft Entra ID interactive sign-in and audit logs for MFA enforcement, Conditional Access evaluations, group updates, access reviews, and account status changes are captured as evidence during control testing; underlying retention follows each cloud platform's default tier.

---

## 5. Exceptions

Any temporary deviation from this policy requires documented business justification, compensating controls, an expiration date, and written approval from the **Security & Compliance Lead** prior to implementation.

## 6. Compliance and Enforcement

- **Control Testing:** Technical adherence to Section 4 is validated and recorded in the [Control Assessment Matrix](../docs/grc-controls.md).
- **Findings & Risk Management:** Control gaps or misconfigurations identified during reviews or testing are tracked to closure in the [GRC Findings Log](../docs/grc-findings.md) and scored in the [Risk Register](../docs/risk-register.md).
- **Violations:** Unapproved modifications to access controls, security groups, or audit policies are treated as security findings and tracked in the GRC Findings Log.

## 7. Review Cycle and Revision History

This policy is reviewed **annually**, or promptly following significant changes to identity architecture, operational procedures, or audit findings.

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| `1.0` | December 2026 | Security & Compliance Lead | Initial baseline Access Control Policy governing Active Directory (`MRHC-DC01`) and Okta Workforce Identity. |
| `1.1` | December 2026 | Security & Compliance Lead | Expanded scope and requirements (§2, §4.2–§4.6) to include Microsoft Entra ID Conditional Access (`CA-MRHC-01`, `CA-MRHC-02`), administrative role separation, break-glass governance, and automated Access Reviews (`AR-MRHC-01`). |
