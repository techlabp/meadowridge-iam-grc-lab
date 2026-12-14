# NIST CSF 2.0 Identity and Access (`PR.AA`) Gap Assessment — Meadowridge Healthcare

**Document ID:** `RPT-MRHC-GAP-01`  
**Version:** 1.1
**Date:** December 2026  
**Assessor:** Lab operator (self-assessment)  
**Framework Reference:** NIST Cybersecurity Framework (CSF) 2.0, Category `PR.AA` (Identity Management, Authentication, and Access Control)  
**Policy Baseline:** [`POL-MRHC-AC-01`](../policies/pol-mrhc-ac-01.md)

---

## 1. Purpose and Scope

This document is a self-assessment of the Meadowridge Healthcare home lab—covering on-premises Windows Server 2022 Active Directory (`corp.meadowridge.test`), Windows NTFS/SMB file shares, Okta Workforce Identity (including the IAMShowcase SAML 2.0 test integration), and Microsoft Entra ID—against the six `PR.AA` subcategory outcomes in NIST CSF 2.0. It maps the controls built and tested across these separate lab environments to each outcome and records honest gaps where lab scope or technical controls fall short. This is a portfolio self-assessment, not a formal audit or certification, and it does not claim regulatory compliance. All users and records are fictional, and the cloud tenants use real domains that are redacted. Statements are grounded in evidence in this repository. **Out of scope:** All other NIST CSF 2.0 functions and categories outside `PR.AA`.

---

## 2. Status Definitions

| Status | Meaning |
| :--- | :--- |
| **Met** | The control is implemented across the applicable lab scope, tested, and backed by linked repository evidence. |
| **Partial** | A control exists and is tested, but covers only part of the subcategory outcome (e.g., user identities only, manual execution, or cloud-only scope). |
| **Gap** | No control exists in the lab environment, or existing controls do not satisfy the core requirement. |
| **Not assessed** | Out of scope for a virtualized home lab, with the specific reason documented in the assessment matrix. |

---

## 3. Assessment Matrix

| Subcategory | Outcome (NIST Wording) | Existing Controls | Evidence | Status | Notes (Why This Status) | Related Risk or Finding |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`PR.AA-01`** | Identities and credentials for authorized users, services, and hardware are managed by the organization | Unique user accounts and OUs in AD (`Users`, `Disabled Users`); baseline GPOs (14-char minimum password, 5-attempt lockout); onboarding/transfer/offboarding workflows (`HD-003`–`HD-005`, `SOP-MRHC-OFF-01`); offboarding suspension in Okta (`sokafor`); separate admin/user accounts in Entra ID (`bg-admin`, `admin-arivera`, `arivera`, `mlee`). | [`docs/helpdesk-tickets.md`](helpdesk-tickets.md)<br>[`docs/offboarding-checklist.md`](offboarding-checklist.md)<br>[`evidence/grc-controls/06-offboarding-suspension.png`](../evidence/grc-controls/06-offboarding-suspension.png)<br>[`evidence/entra-id/02-entra-users-rbac.png`](../evidence/entra-id/02-entra-users-rbac.png) | **Partial** | User identities and credentials are created across AD, Okta, and Entra ID and revoked in AD and Okta (Entra ID offboarding has not been performed), but directories are not synchronized (`Entra Connect` not deployed), requiring manual multi-tenant offboarding, and service or hardware/machine identities are not managed. | `RSK-MRHC-03` |
| **`PR.AA-02`** | Identities are proofed and bound to credentials based on the context of interactions | User-bound app authenticators enrolled in Okta (`Okta Verify` / passkey) and Entra ID (`Microsoft Authenticator`). `HD-002` records an operational note that caller identity would be verified out of band in production; no verification step was performed or tested in the lab. | [`docs/helpdesk-tickets.md`](helpdesk-tickets.md)<br>[`evidence/grc-controls/01-admin-mfa.png`](../evidence/grc-controls/01-admin-mfa.png) | **Partial** | Authenticators are bound to specific user accounts in Okta and Entra ID, but no identity-proofing step was performed or tested in the lab, and the production note in `HD-002` is not an implemented control. | `None` |
| **`PR.AA-03`** | Users, services, and hardware are authenticated | **On-prem AD:** GPO password complexity/length (14 chars) and lockout (5 attempts).<br>**Okta:** App-based MFA (`AP-MRHC-01`) + U.S. network zone (`NZ-MRHC-US-Allowed`; configured, not tested from outside the U.S.).<br>**Entra ID:** App-based MFA (`CA-MRHC-01`, `CTL-MRHC-07`) + legacy auth block (`CA-MRHC-02`, `CTL-MRHC-08`). | [`evidence/grc-controls/06-password-rejected.png`](../evidence/grc-controls/06-password-rejected.png)<br>[`evidence/grc-controls/06-account-locked.png`](../evidence/grc-controls/06-account-locked.png)<br>[`evidence/grc-controls/02-auth-policy.png`](../evidence/grc-controls/02-auth-policy.png)<br>[`evidence/entra-id/04-ca-mrhc-01-policy-config.png`](../evidence/entra-id/04-ca-mrhc-01-policy-config.png)<br>[`evidence/entra-id/05-ca-mrhc-01-signin-log-success.png`](../evidence/entra-id/05-ca-mrhc-01-signin-log-success.png)<br>[`evidence/entra-id/07-ca-mrhc-02-what-if-block.png`](../evidence/entra-id/07-ca-mrhc-02-what-if-block.png) | **Partial** | Cloud user sign-ins require MFA in Okta and Entra ID and a policy blocking legacy protocols is configured in Entra ID (simulated with What-If, not tested with a real legacy client), but on-premises Windows domain logons (`MRHC-CL01`) remain password-only, break-glass `bg-admin` uses password-only protection, and service and hardware authentication was not assessed. | `RSK-MRHC-01`<br>`RSK-MRHC-06` |
| **`PR.AA-04`** | Identity assertions are protected, conveyed, and verified | Custom SAML 2.0 integration in Okta (Okta configured to sign assertions with `RSA-SHA256`, uploaded IdP metadata XML, group attribute filtering `GG-.*`) tested against IAMShowcase SP for both IdP-initiated and SP-initiated flows. | [`evidence/saml-sso/`](../evidence/saml-sso/)<br>[`README.md`](../README.md) (SAML 2.0 section) | **Partial** | Okta is configured to sign assertions (`RSA-SHA256`) and sign-ins are recorded in Okta System Logs (`user.authentication.sso`); the parsed-assertion screenshot shows user and group attributes but not the signature; whether the test SP validated the signature was not confirmed; testing was limited to a single non-production SAML test SP (IAMShowcase); OIDC/OAuth token validation and AD Kerberos ticket hardening were not assessed. | None |
| **`PR.AA-05`** | Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties | Defined in `POL-MRHC-AC-01` (§4.3, §4.5); role-based groups in AD/Okta (`GG-*`) and Entra ID (`SG-MRHC-*`); NTFS share permissions (`\\MRHC-DC01\Finance`); group-based SAML assignment; manual access review in Okta (`GG-IT`); automated Access Review in Entra ID (`AR-MRHC-01`, `CTL-MRHC-09`); separated `admin-arivera` vs. `arivera` in Entra ID and scoped administrative roles assigned to `admin-arivera`. | [`policies/pol-mrhc-ac-01.md`](../policies/pol-mrhc-ac-01.md)<br>[`evidence/grc-controls/04-rbac-groups.png`](../evidence/grc-controls/04-rbac-groups.png)<br>[`evidence/grc-controls/05-access-review-remediation.png`](../evidence/grc-controls/05-access-review-remediation.png)<br>[`evidence/entra-id/03-entra-role-separation.png`](../evidence/entra-id/03-entra-role-separation.png)<br>[`evidence/entra-id/10-access-review-remediated.png`](../evidence/entra-id/10-access-review-remediated.png) | **Partial** | RBAC, least-privilege file shares, and access reviews are implemented and verified (including automated revocation in Entra ID), but on-premises AD lacks dedicated per-admin accounts (relying on built-in `Administrator`) and AD/Okta reviews remain manual point-in-time checks; separation of duties was not tested, and the same lab operator created the drift and performed the review. | `FND-MRHC-02`<br>`FND-MRHC-04`<br>`RSK-MRHC-02`<br>`RSK-MRHC-04`<br>`GAP-MRHC-ADMIN-SEP` |
| **`PR.AA-06`** | Physical access to assets is managed, monitored, and enforced commensurate with risk | None (virtualized Hyper-V home lab hosted on a personal Windows 11 workstation with no physical facility or server room). | N/A | **Not assessed** | Out of scope for a virtualized home lab; badge readers, visitor logs, and physical server room controls do not exist in this environment. | N/A |

---

## 4. Remediation Roadmap

*Only subcategories marked **Partial** or **Gap** are listed below, prioritized using the scoring bands in [`docs/risk-register.md`](risk-register.md) where a related risk is scored, and by lab-operator judgment where it is not.*

| Priority | Subcategory | Action | Owner (Role) | Target Date | Related Risk / Finding |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Medium** | `PR.AA-01` | Add Entra ID steps to `SOP-MRHC-OFF-01` (it currently covers AD and Okta), then execute a timed offboarding drill across all three environments on a fresh test user. | Lab Operator (IAM / Helpdesk) | January 15, 2027 | `RSK-MRHC-03` |
| **Medium** | `PR.AA-03` | Evaluate Windows Hello for Business or endpoint MFA options for `MRHC-CL01` to document a concrete mitigation path for password-only domain workstation logons, and add stronger authentication (for example, a FIDO2 security key) and sign-in alerting guidance for `bg-admin`. | Lab Operator (IAM / Security) | February 5, 2027 | `RSK-MRHC-06` |
| **Medium** | `PR.AA-05` | Create dedicated named administrative accounts in on-premises Active Directory (removing routine administrative use of the built-in `Administrator` account) to match the Entra ID role-separation model (`admin-arivera`). | Lab Operator (AD Admin) | February 19, 2027 | `GAP-MRHC-ADMIN-SEP` (not in the risk register) |
| **Low** | `PR.AA-02` | Document a formal simulated HR identity-proofing checklist step inside the onboarding workflow (`HD-003`) before initial credential and MFA enrollment tokens are issued. | Lab Operator (GRC / IAM) | April 30, 2027 | None |
| **Low** | `PR.AA-04` | Expand federation testing beyond the IAMShowcase SAML test SP to include an OIDC/OAuth 2.0 test application in Entra ID or Okta to verify token signing and claim validation. | Lab Operator (IAM) | May 28, 2027 | None |

---

## 5. Summary

* **Subcategories assessed:** 5 of 6 (`PR.AA-01` through `PR.AA-05`; `PR.AA-06` excluded as Not assessed)
* **Counts:** **Met:** 0 / **Partial:** 5 / **Gap:** 0 / **Not assessed:** 1
* **Top three priorities:**
  1. Address the on-premises password-only domain logon gap (`PR.AA-03` / `RSK-MRHC-06`) and document stronger emergency account protection for `bg-admin`.
  2. Eliminate routine use of the built-in on-premises `Administrator` account by creating dedicated per-admin AD accounts (`PR.AA-05`).
  3. Add Entra ID steps to `SOP-MRHC-OFF-01`, then validate offboarding across AD, Okta, and Entra ID with a timed drill (`PR.AA-01` / `RSK-MRHC-03`).
* **Limits of this assessment:** This is a single-operator lab self-assessment with no independent third-party review. All control mappings use **"mapped to"** rather than **"compliant,"** and findings reflect point-in-time test configurations in a fictional environment.

---

## 6. References

* NIST, [*The NIST Cybersecurity Framework (CSF) 2.0*](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final) (Category `PR.AA`: Identity Management, Authentication, and Access Control)
* Internal Access Control Policy: [`policies/pol-mrhc-ac-01.md`](../policies/pol-mrhc-ac-01.md)
* Control Assessment Matrix: [`grc-controls.md`](grc-controls.md)
* GRC Findings & Remediation Log: [`grc-findings.md`](grc-findings.md)
* Risk Register: [`risk-register.md`](risk-register.md)
* Helpdesk and IAM Tickets: [`helpdesk-tickets.md`](helpdesk-tickets.md)
* Offboarding Checklist: [`offboarding-checklist.md`](offboarding-checklist.md)
* Multi-IdP Control Comparison & Observations (`RPT-MRHC-CMP-01`): [`multi-idp-comparison.md`](multi-idp-comparison.md)
