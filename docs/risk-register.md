# Risk Register — Meadowridge Healthcare

**Version:** 1.2 
**Date:** December 14, 2026  
**Review frequency:** Quarterly  
**Document Owner:** Security & Compliance Lead (fictional role), IT & Security Operations  
**Scope:** Windows Server 2022 Active Directory (`MRHC-DC01`), File Shares (`\\MRHC-DC01`), and Cloud IAM (Okta Workforce Identity and Microsoft Entra ID)  
**Out of scope:** Email content, third-party/downstream production applications, physical devices and facilities, network perimeter security, and backups  
**Governance Reference:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md)  

## About Meadowridge

Meadowridge Healthcare is a fictional healthcare organization of about six employees. Staff sign in to cloud identity platforms (Okta Workforce Identity and Microsoft Entra ID) from the internet and to Windows from the internal network, and the Finance files on the file share are treated as the most sensitive data. This register covers identity and access risks only, based on what I built and tested in my lab. There is no incident history, so all scores are qualitative estimates based on these assumptions. No real data is used.

All users, systems, and records are fictional. Risks `RSK-MRHC-01` through `RSK-MRHC-05` map to findings in the [GRC Findings & Remediation Log](grc-findings.md), and `RSK-MRHC-06` tracks the open Active Directory domain logon MFA gap from the [Control Assessment Matrix](grc-controls.md), building on the [Repository Overview](../README.md), [NIST CSF 2.0 `PR.AA` Gap Assessment (`RPT-MRHC-GAP-01`)](compliance-gap-assessment.md), and [Multi-IdP Control Comparison (`RPT-MRHC-CMP-01`)](multi-idp-comparison.md).

*Format note: The column structure is adapted from the free Risk Register tool by [Cyber Compliance Academy](https://free-tools.cyber-compliance-academy.com/tools/?tool=risk). The risks, controls, and evidence links are mine, drafted with AI assistance and checked against my lab evidence. The scoring scales were adopted and adapted for this lab.*

---

## Risk Scoring Methodology

### Likelihood Scale (1–5)

| Score | Likelihood | Definition |
| :--- | :--- | :--- |
| **1** | **Rare** | Not expected within a 12-month timeframe; would require a highly skilled attacker and/or unusual conditions. |
| **2** | **Unlikely** | Could potentially occur, but no known weakness is currently present; would require multiple failures to coincide. |
| **3** | **Possible** | Plausible within a 12-month timeframe; a known weakness exists but requires a motivated and skilled attacker to exploit it. |
| **4** | **Likely** | Expected within a 12-month timeframe; the weakness is common, and commodity tools or automated scanning would find it. |
| **5** | **Almost Certain** | Already observed, or exploitable by default configuration or an unskilled attacker. |

### Impact Scale (1–5)

| Score | Impact | Definition |
| :--- | :--- | :--- |
| **1** | **Minor** | Affects a single non-critical account or workstation; no data exposure; immediate rollback. |
| **2** | **Limited** | Affects a small group; internal-only, low-sensitivity data; hours of disruption. |
| **3** | **Moderate** | Department-level disruption; internal data exposure; re-imaging or multiple password resets required. |
| **4** | **Major** | Domain-wide service disruption; privileged credential exposure; potential notification obligations. |
| **5** | **Severe** | Full domain compromise; loss of Domain Admin control; complete rebuild required; sensitive data exposed. |

### Rating Bands (`Risk Score = Likelihood × Impact`)

| Score Range | Rating | Remediation Target |
| :--- | :--- | :--- |
| **1–4** | **Low** | Monitor during periodic review |
| **5–9** | **Medium** | Remediate within 90 days |
| **10–14** | **High** | Remediate within 30 days |
| **15–25** | **Critical** | Immediate containment / remediate within 7 days |

*The scales, rating bands, and the 7, 30, and 90 day remediation targets were adopted and adapted for this lab and are not taken from a formal standard.*

---

## Risk Register

| Risk ID | Risk Statement (Cause / Event / Impact) | Category | Likelihood (1–5) | Impact (1–5) | Risk Score | Existing Controls | Planned Action | Risk Owner | Status | Source Ref |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-MRHC-01** | **Cause:** Workforce and administrative accounts previously relied solely on single-factor passwords, and legacy authentication protocols can bypass modern MFA prompts. **Event:** An external attacker compromises valid credentials via phishing, credential stuffing, or legacy protocol spray. **Impact:** Unauthorized access to cloud systems, privileged credential exposure, and potential notification obligations. | Identity & Access Management (IAM) | 1 *(Pre-fix: 5)* | 4 | **4 (Low)** *(Pre-fix: 20)* | **Okta (`CTL-MRHC-01`):** Policy `AP-MRHC-01` requiring Okta Verify / Passkey MFA plus U.S.-only Dynamic Network Zone (`NZ-MRHC-US-Allowed`, configured).<br>**Entra ID (`CTL-MRHC-07`, `CTL-MRHC-08`):** Conditional Access policy `CA-MRHC-01` enforcing Microsoft Authenticator MFA for all users (excluding break-glass account `bg-admin`) and `CA-MRHC-02` blocking legacy protocols (`Exchange ActiveSync clients` and `Other clients`; tested with What-If only). | Review Okta and Entra ID sign-in policies, Conditional Access exclusions (`bg-admin`), and authenticator enrollments semi-annually (see `RSK-MRHC-06` for on-premises AD domain logon MFA). | IT Administrator | Mitigated *(Cloud scope)* | [FND-MRHC-01](grc-findings.md#fnd-mrhc-01-missing-multi-factor-authentication-mfa-on-workforce--admin-accounts) / [RPT-MRHC-CMP-01](multi-idp-comparison.md) |
| **RSK-MRHC-02** | **Cause:** Misconfigured NTFS permissions on `\\MRHC-DC01\Finance`. **Event:** Users outside Finance (tested with `dbrooks` / `GG-HR`) gain Modify access to Finance files while authorized Finance users (tested with `mlee` / `GG-Finance`) lose access. **Impact:** Internal financial data exposure and department-level work disruption. | Access Control / Data Protection | 1 *(Pre-fix: 5)* | 3 | **3 (Low)** *(Pre-fix: 15)* | NTFS permissions audited on `\\MRHC-DC01\Finance`; `GG-HR` removed, `GG-Finance` granted least-privilege NTFS Modify access, and effective access verified (`CTL-MRHC-02`). | Include `\\MRHC-DC01` share and NTFS permissions in quarterly access control reviews. | IT Administrator | Mitigated | [FND-MRHC-02](grc-findings.md#fnd-mrhc-02-incorrect-permissions-on-the-finance-share-mrhc-dc01finance) |
| **RSK-MRHC-03** | **Cause:** Manual deprovisioning across decoupled identity planes (on-premises Active Directory, Okta, and Microsoft Entra ID) without automated HR-driven lifecycle sync or explicit session revocation. **Event:** A terminated employee's account (`sokafor`) remains active in a cloud IdP or retains an active session after AD disablement. **Impact:** Unauthorized access by a former employee and potential exposure of internal or sensitive records. | Identity Lifecycle & Offboarding | 2 *(Pre-fix: 3)* | 4 | **8 (Medium)** *(Pre-fix: 12)* | [Offboarding Checklist (`SOP-MRHC-OFF-01`)](offboarding-checklist.md) covering AD `Disabled Users` OU (`HD-005`), `GG-ClinicalSupport` removal, Okta suspension, and sign-in denial verification (`CTL-MRHC-03`, rated Partial: baseline run only, sessions not cleared, timing not measured). | Update `SOP-MRHC-OFF-01` to include Entra ID account disablement and explicit session revocation across Okta/Entra, and execute a timed end-to-end test run on a fresh test user within 90 days. | IT Administrator (with HR Coordinator) | Partially Mitigated *(Baseline AD/Okta run; Entra ID step, session clearing, and timed test planned)* | [FND-MRHC-03](grc-findings.md#fnd-mrhc-03-unstandardized-offboarding-workflow-sokafor) / [RPT-MRHC-GAP-01](compliance-gap-assessment.md) |
| **RSK-MRHC-04** | **Cause:** Ad-hoc role changes and lack of scheduled user access reviews across decoupled security groups (`GG-*` in AD/Okta and `SG-MRHC-*` in Entra ID). **Event:** Standard users retain temporary or unauthorized elevated group memberships (for example, `mlee` added to `GG-IT` in Okta and `SG-MRHC-IT` in Entra ID). **Impact:** A Finance user with IT group membership has more access than their role needs, increasing blast radius if compromised. | Governance & Access Reviews | 1 *(Pre-fix: 4)* | 3 | **3 (Low)** *(Pre-fix: 12)* | **AD & Okta (`CTL-MRHC-04`):** Role-based `GG-*` groups maintained separately; baseline manual review completed and `mlee` removed from `GG-IT` in Okta.<br>**Entra ID (`CTL-MRHC-09`):** Role-aligned `SG-MRHC-*` groups and separated admin/standard accounts (`admin-arivera` vs. `arivera`); automated Access Review `AR-MRHC-01` executed on `SG-MRHC-IT` with auto-apply enabled, removing `mlee` (simulated drift test). | Conduct recurring quarterly User Access Reviews across AD, Okta, and Entra ID rosters against HR role records. | IT & Compliance Analyst | Mitigated *(Baseline reviews completed; quarterly cadence planned)* | [FND-MRHC-04](grc-findings.md#fnd-mrhc-04-privilege-creep-across-departmental-security-groups-gg-it--sg-mrhc-it) / [RPT-MRHC-CMP-01](multi-idp-comparison.md) |
| **RSK-MRHC-05** | **Cause:** Default Windows Server security log retention capacity on `MRHC-DC01`. **Event:** Authentication failures, privilege escalations, or security group changes are overwritten before an investigation occurs. **Impact:** Loss of audit trail accountability and delayed incident investigation across internal systems. | Logging & Audit Accountability | 1 *(Pre-fix: 3)* | 3 | **3 (Low)** *(Pre-fix: 9)* | `GPO-MRHC-EventLog-Retention` linked to `Domain Controllers` OU on `MRHC-DC01` enforcing `196608` KB (192 MB, a lab-chosen value) maximum Security log size (`CTL-MRHC-05`), verified via `gpupdate /force` and Event Viewer Properties. | Verify GPO Security log capacity during quarterly compliance checks and evaluate centralized log forwarding. | IT Administrator | Mitigated | [FND-MRHC-05](grc-findings.md#fnd-mrhc-05-insufficient-windows-security-event-log-retention-size-mrhc-dc01) |
| **RSK-MRHC-06** | **Cause:** On-premises Active Directory (`MRHC-DC01`) domain logons rely on single-factor passwords without a Windows MFA credential provider. **Event:** An attacker with valid domain credentials signs into a domain-joined endpoint (`MRHC-CL01`). **Impact:** Unauthorized workstation or internal file share access despite Okta and Entra ID cloud MFA protections. | Identity & Access Management (IAM) | 3 *(Possible)* | 3 *(Moderate)* | **9 (Medium)** | Complex 14-character domain password policy (`CTL-MRHC-BASE-01`) and 5-attempt account lockout (`CTL-MRHC-BASE-02`) on `MRHC-DC01`; MFA enforced on cloud sign-ins via Okta (`AP-MRHC-01`) and Entra ID (`CA-MRHC-01`). | Evaluate an MFA option for Windows domain logons and document a decision by February 5, 2027 (within the 90-day target for Medium risks). | IT Administrator | Open *(Planned Improvement)* | [GAP-MRHC-AD-MFA](grc-controls.md) / policy §4.2 |

*Post-fix scores assume the listed controls are followed. With no incident history in this lab, all scores are qualitative estimates.*

## Why I Scored RSK-MRHC-06 This Way

- **Likelihood 3 (Possible):** Domain logons use passwords only, so one stolen or guessed password is enough to sign in. Account lockout limits repeated guessing, and an attacker would still need valid credentials and access to the internal network, so I did not rate it likely.
- **Impact 3 (Moderate):** A compromised standard account could expose that user's workstation and department file shares. That is department-level exposure, not domain-wide.
- **Result:** 3 × 3 = 9, which falls in the Medium band, so the 90-day target applies.
- **What would change the score:** If the account were a domain administrator, impact would rise. Adding MFA for Windows logons would lower the likelihood.
