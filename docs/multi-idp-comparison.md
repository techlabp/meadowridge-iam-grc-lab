# Multi-IdP Control Comparison & Observations — Meadowridge Healthcare

**Document ID:** `RPT-MRHC-CMP-01`  
**Scope:** On-Premises Active Directory (`corp.meadowridge.test`), Okta Workforce Identity, and Microsoft Entra ID *(tenant domain redacted)*  
**Policy Baseline:** [`POL-MRHC-AC-01`](../policies/pol-mrhc-ac-01.md)  
**Target Framework:** NIST CSF 2.0 — Identity Management, Authentication, and Access Control (`PR.AA-03`, `PR.AA-05`)

---

## 1. Executive Summary

Meadowridge Healthcare operates three separate, non-synchronized lab identity environments: on-premises Windows Server 2022 Active Directory (`MRHC-DC01`), Okta Workforce Identity (Integrator Plan), and Microsoft Entra ID (Microsoft 365 trial tenant licensed for Entra ID Access Reviews).

This document compares what each environment enforces against internal policy `POL-MRHC-AC-01` and NIST CSF 2.0 `PR.AA` (`PR.AA-03`, `PR.AA-05`), noting where cloud-native Conditional Access and automated Access Reviews differ from standalone on-premises Active Directory, and where the on-premises logon gap (`RSK-MRHC-06`) remains open.

### Key Takeaways
* **MFA & Legacy Protocol Enforcement:** On-premises domain workstations authenticate via Kerberos/NTLM passwords without MFA (`RSK-MRHC-06`). Okta (`AP-MRHC-01`) and Entra ID (`CA-MRHC-01`) enforce app-based MFA for cloud sign-ins, while Entra ID (`CA-MRHC-02`) is also configured to block legacy client protocols that bypass MFA (tested with What-If only).
* **Privilege Separation & Emergency Access:** Entra ID separates scoped administrative duties (`admin-arivera`) from daily clinical access (`arivera`), while AD and Okta have no equivalent separation (`GAP-MRHC-ADMIN-SEP`); Entra also isolates a break-glass account (`bg-admin`) excluded from Conditional Access policies to prevent tenant lockout.
* **Manual vs. Automated Access Reviews:** In this lab, on-premises AD and Okta were reviewed manually, with manual removal (`GG-IT`), whereas Entra ID Access Reviews (`AR-MRHC-01`) automatically revoke group membership (`SG-MRHC-IT`) upon reviewer denial.

---

## 2. Cross-Environment Control Comparison (`PR.AA`)

*Note: All three environments operate independently with no directory synchronization (`Entra Connect` / `Cloud Sync` not deployed). Controls listed below reflect only configurations built in each lab environment, with test limits noted in each cell.*

| Control Area | NIST CSF 2.0 | On-Premises AD (`MRHC-DC01`) | Okta Workforce Identity | Microsoft Entra ID |
| :--- | :--- | :--- | :--- | :--- |
| **Role-Based Access Control (RBAC)** | `PR.AA-05` | Global Security Groups (`GG-IT`, `GG-HR`, `GG-Finance`, `GG-ClinicalSupport`) | Separate `GG-*` groups assigned to SAML 2.0 app integration | Cloud Security Groups (`SG-MRHC-IT`, `SG-MRHC-HR`, `SG-MRHC-Finance`, `SG-MRHC-ClinicalSupport`) |
| **Privileged Account Separation** | `PR.AA-05` | **Gap:** Built-in `Administrator` account used for domain admin tasks; dedicated per-admin accounts not created | **Gap:** Tenant Super Admin (the initial signup account) is separate from workforce test user `arivera`; no dedicated lab admin account was created for `arivera` | Scoped `admin-arivera` account separated from standard `arivera` user; `bg-admin` break-glass account isolated |
| **Multi-Factor Authentication (MFA)** | `PR.AA-03` | **Gap (`RSK-MRHC-06`):** Password-only domain logons (14-char minimum, 5-attempt lockout via GPO) | App-based MFA (`Okta Verify` / passkey) enforced on sign-in policy `AP-MRHC-01` | App-based MFA (`Microsoft Authenticator`) enforced via `CA-MRHC-01` (excludes `bg-admin`; verified on `arivera`) |
| **Legacy Protocol Blocking** | `PR.AA-03` | Not assessed (NTLM and other legacy settings were not reviewed) | Not assessed (Okta legacy authentication settings were not reviewed) | `CA-MRHC-02` blocks Exchange ActiveSync and Other legacy clients (excludes `bg-admin`; simulated via What-If) |
| **Periodic Access Reviews** | `PR.AA-05` | Manual group membership inspection (baseline review; no drift found, no changes needed) | Manual reviewer inspection and removal (`mlee` removed from `GG-IT`) | Automated Access Review (`AR-MRHC-01`) with auto-apply removal (`mlee` denied and stripped from `SG-MRHC-IT`) |

---

## 3. Observations & Architectural Notes

### Observation 1: On-Premises Password-Only Logons (`RSK-MRHC-06`)
* **Finding:** While `MRHC-DC01` enforces 14-character passwords and 5-attempt account lockouts via GPO, Windows workstation logons (`MRHC-CL01`) remain password-only.
* **Related Cloud Controls (Do Not Cover AD Logons):** Okta (`AP-MRHC-01`) and Entra ID (`CA-MRHC-01`) enforce app-based MFA on interactive cloud sign-ins (`evidence/grc-controls/01-admin-mfa.png`, `evidence/entra-id/05-ca-mrhc-01-signin-log-success.png`), but neither cloud policy covers local or domain Windows logons on `MRHC-CL01`.
* **Production Consideration:** Closing endpoint logon gaps in a production environment would involve options such as Windows Hello for Business or dedicated endpoint MFA; cloud-only Conditional Access does not cover it.

### Observation 2: Legacy Authentication Protocols (`CTL-MRHC-08`)
* **Context:** Legacy mail and client protocols (POP, IMAP, SMTP, Exchange ActiveSync) do not support modern MFA prompts and expose cloud tenants to password-spray attacks ([Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/block-legacy-authentication)).
* **Implementation:** Deployed `CA-MRHC-02 - Block Legacy Authentication` targeting **All users** (excluding `bg-admin`) across **Exchange ActiveSync clients** and **Other clients** with **Block access**. Policy evaluation was simulated using the Entra ID What-If tool (`evidence/entra-id/07-ca-mrhc-02-what-if-block.png`) for `arivera` targeting `Office 365 Exchange Online` over `Exchange ActiveSync clients (supported)`, confirming `CA-MRHC-02` evaluates to **Block access**.

### Observation 3: Manual vs. Automated Privilege Drift Remediation (`CTL-MRHC-09`)
* **Context:** In the on-premises AD and Okta lab environments, detecting and removing unauthorized group membership (`mlee` in `GG-IT`) required manual administrator action.
* **Implementation:** Configured Entra ID Access Review `AR-MRHC-01` on `SG-MRHC-IT` with **Auto apply results to resource** enabled; the non-response action was not configured or tested (`mlee` was actively denied). After reviewer denial of `mlee` with documented justification, Entra ID automatically removed him from `SG-MRHC-IT` (`evidence/entra-id/10-access-review-remediated.png`).

### Observation 4: Emergency Break-Glass Account Trade-Off
* **Context:** `bg-admin` is excluded from `CA-MRHC-01` and `CA-MRHC-02` (the screenshots show 1 excluded user but not the name) to prevent complete tenant lockout if Conditional Access policies are misconfigured.
* **Current Lab State & Caveats:** In this lab, `bg-admin` relies on a long, complex password without Conditional Access MFA; sign-in logs can be reviewed manually, though no automated alerting is configured, signing in directly as `bg-admin` was not tested, and only one emergency access account exists (Microsoft recommends at least two). In production, [Microsoft's emergency-access guidance](https://learn.microsoft.com/azure/active-directory/roles/security-emergency-access) recommends a distinct, strong authentication method for these accounts, such as a FIDO2 security key, and alerts whenever an emergency access account is used.

---

## 4. Entra ID Evidence Index (`evidence/entra-id/`)

| Artifact | Control / Baseline Reference | Verification Summary |
| :--- | :--- | :--- |
| `01-entra-security-groups.png` | Baseline RBAC (`POL-MRHC-AC-01`) | Provisioned `SG-MRHC-IT`, `SG-MRHC-HR`, `SG-MRHC-Finance`, and `SG-MRHC-ClinicalSupport` |
| `02-entra-users-rbac.png` | Baseline Identity (`POL-MRHC-AC-01`) | Baseline user roster (`bg-admin`, `admin-arivera`, `arivera`, `mlee`) aligned to department roles |
| `03-entra-role-separation.png` | Baseline Separation (`POL-MRHC-AC-01`) | Scoped administrative role assignment separating `admin-arivera` from daily user `arivera` |
| `04-ca-mrhc-01-policy-config.png` | `CTL-MRHC-07` (`PR.AA-03`) | Conditional Access policy requiring MFA for all cloud apps (1 user excluded; name not shown) |
| `05-ca-mrhc-01-signin-log-success.png` | `CTL-MRHC-07` (`PR.AA-03`) | Interactive sign-in log confirming `CA-MRHC-01` evaluated with **Success** for `arivera` |
| `06-ca-mrhc-02-block-legacy-auth.png` | `CTL-MRHC-08` (`PR.AA-03`) | Conditional Access policy blocking Exchange ActiveSync and Other legacy clients (1 user excluded; name not shown) |
| `07-ca-mrhc-02-what-if-block.png` | `CTL-MRHC-08` (`PR.AA-03`) | Simulated What-If evaluation confirming `CA-MRHC-02` applies **Block access** to legacy client requests |
| `08-access-review-drift-setup.png` | `CTL-MRHC-09` (`PR.AA-05`) | Simulated privilege drift showing Finance user `mlee` added to `SG-MRHC-IT` alongside `admin-arivera` |
| `09-access-review-decisions.png` | `CTL-MRHC-09` (`PR.AA-05`) | Reviewer approval of `admin-arivera` and documented denial justification for `mlee` |
| `10-access-review-remediated.png` | `CTL-MRHC-09` (`PR.AA-05`) | `SG-MRHC-IT` membership post-review confirming automated removal of `mlee` |
