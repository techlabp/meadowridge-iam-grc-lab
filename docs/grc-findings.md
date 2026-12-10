# GRC Findings & Remediation Log — Meadowridge Healthcare

Audit findings identified during baseline security reviews and fault simulations across Windows Server 2022 Active Directory (`corp.meadowridge.test`), Okta Workforce Identity, and Microsoft Entra ID, evaluated against the [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md). All systems, users, and records are fictional.

## Findings Summary

| Finding ID | Title | Control & Risk | Pre-Fix Rating | Post-Fix Rating | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FND-MRHC-01** | Missing MFA on Workforce & Admin Accounts | `CTL-MRHC-01`, `CTL-MRHC-07`, `CTL-MRHC-08` / `RSK-MRHC-01` | Critical (`20`) | Low (`4`) *(Cloud scope)* | **Partially remediated** *(Cloud scope done; AD gap open in `RSK-MRHC-06`)* |
| **FND-MRHC-02** | Incorrect Permissions on Finance Share (`\\MRHC-DC01\Finance`) | `CTL-MRHC-02` / `RSK-MRHC-02` | Critical (`15`) | Low (`3`) | **Remediated** |
| **FND-MRHC-03** | Unstandardized Offboarding Workflow (`sokafor`) | `CTL-MRHC-03` / `RSK-MRHC-03` | High (`12`) | Medium (`8`) | **Partially remediated** *(Baseline AD/Okta run; Entra & fresh timed test pending)* |
| **FND-MRHC-04** | Privilege Creep Across Departmental Security Groups (`GG-IT` & `SG-MRHC-IT`) | `CTL-MRHC-04`, `CTL-MRHC-09` / `RSK-MRHC-04` | High (`12`) | Low (`3`) | **Remediated** *(Baseline reviews completed; quarterly cadence planned)* |
| **FND-MRHC-05** | Insufficient Windows Security Event Log Retention Size | `CTL-MRHC-05` / `RSK-MRHC-05` | Medium (`9`) | Low (`3`) | **Remediated** |

---

## FND-MRHC-01: Missing Multi-Factor Authentication (MFA) on Workforce & Admin Accounts
*(Maps to `RSK-MRHC-01` in [Risk Register](risk-register.md) | Controls `CTL-MRHC-01`, `CTL-MRHC-07`, and `CTL-MRHC-08` in [Control Assessment Matrix](grc-controls.md))*

*Baseline IAM gap remediated for cloud sign-ins via Okta Workforce Identity; Microsoft Entra ID was built with equivalent controls from the start.*

- **Condition:** Meadowridge Healthcare workforce and administrative accounts previously lacked MFA enforcement and geographic sign-in boundaries before Okta policies were configured. The Entra ID tenant was built with Conditional Access from the start, so no pre-fix Entra state was captured. On-premises AD domain logons remain password-only.
- **Criteria:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.2 — All workforce and administrative cloud sign-ins must require MFA (Okta Verify or passkey in Okta; Microsoft Authenticator in Entra ID), restrict sign-ins to authorized U.S. locations where supported, and block legacy authentication protocols that bypass modern MFA prompts.
- **Cause:** Windows Server 2022 Active Directory (`MRHC-DC01`) was initially deployed with default password-only authentication and no centralized Cloud IdP enforcing Conditional Access or MFA.
- **Risk:** Valid credentials compromised via phishing, credential stuffing, or legacy protocol spray grant immediate unauthorized access to cloud systems and sensitive healthcare/financial records.
- **Rating:** Critical Pre-Fix (`Likelihood: 5 × Impact: 4 = 20`) → **Partially remediated (Cloud Scope) / Low Post-Fix (`1 × 4 = 4`)** *(On-premises AD domain logon MFA remains an open planned improvement under `GAP-MRHC-AD-MFA` / `RSK-MRHC-06`)*
- **Remediation:**
  - **Okta Workforce Identity (`CTL-MRHC-01`):** Configured policy `AP-MRHC-01` requiring Okta Verify / Passkey MFA, verified Okta Verify enrollment on the Super Admin account, and configured U.S.-only Dynamic Network Zone `NZ-MRHC-US-Allowed` *(zone configured in policy; non-U.S. IP block not separately tested)*.
  - **Microsoft Entra ID (`CTL-MRHC-07`, `CTL-MRHC-08`):** Configured Conditional Access policy `CA-MRHC-01` (report-only first, then enabled) requiring Microsoft Authenticator MFA for `All users` (1 user excluded: break-glass account `bg-admin`; the screenshot shows the count but not the name) across `All cloud apps` and verified interactive sign-in enforcement for `arivera`. Configured `CA-MRHC-02` blocking `Exchange ActiveSync clients` and `Other clients` for `All users` (1 user excluded: `bg-admin`; the screenshot shows the count but not the name) and verified `Block access` via Entra ID What-If simulation.
- **Evidence:** [Admin MFA](../evidence/grc-controls/01-admin-mfa.png) | [Auth Policy & Zone](../evidence/grc-controls/02-auth-policy.png) | [CA-MRHC-01 Config](../evidence/entra-id/04-ca-mrhc-01-policy-config.png) | [Sign-In Log Success](../evidence/entra-id/05-ca-mrhc-01-signin-log-success.png) | [CA-MRHC-02 Config](../evidence/entra-id/06-ca-mrhc-02-block-legacy-auth.png) | [What-If Block](../evidence/entra-id/07-ca-mrhc-02-what-if-block.png)

---

## FND-MRHC-02: Incorrect Permissions on the Finance Share (`\\MRHC-DC01\Finance`)
*(Maps to `RSK-MRHC-02` in [Risk Register](risk-register.md) | Control `CTL-MRHC-02` in [Control Assessment Matrix](grc-controls.md))*

*Deliberate misconfiguration for testing.*

- **Condition:** `GG-HR` (`dbrooks`) held Modify access to the `\\MRHC-DC01\Finance` folder instead of `GG-Finance` (`mlee`).
- **Criteria:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.3 — Effective Modify access on departmental file shares, controlled by NTFS permissions, must be limited to the owning department's security group (`GG-Finance`), excluding `SYSTEM` and administrative accounts.
- **Cause:** `GG-Finance` was replaced with `GG-HR` on the folder's NTFS Security tab during a simulated access misconfiguration.
- **Risk:** HR users had Modify access, allowing them to read, change, or delete Finance files, while authorized Finance personnel lost access to their own departmental records.
- **Rating:** Critical Pre-Fix (`Likelihood: 5 × Impact: 3 = 15`) → **Remediated / Low Post-Fix (`1 × 3 = 3`)**
- **Remediation:** Restored `GG-Finance` with NTFS Modify permissions, removed `GG-HR`, and verified effective access for both `dbrooks` (denied) and `mlee` (allowed).
- **Evidence:** [Break and Fix Log](break-and-fix.md) | [Finance Retest](../evidence/break-and-fix/07-perm-retest-finance.png) | [HR Retest](../evidence/break-and-fix/07-perm-retest-hr.png)

---

## FND-MRHC-03: Unstandardized Offboarding Workflow (`sokafor`)
*(Maps to `RSK-MRHC-03` in [Risk Register](risk-register.md) | Control `CTL-MRHC-03` in [Control Assessment Matrix](grc-controls.md))*

*Lifecycle governance gap partially remediated across AD and Okta; Entra ID offboarding step and timed retest planned.*

- **Condition:** Account deprovisioning previously lacked a standardized checklist covering on-premises Active Directory disablement on `MRHC-DC01`, Okta account suspension, and Microsoft Entra ID deprovisioning across decoupled identity planes.
- **Criteria:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.4 — Upon receiving a written HR separation notice (`HD-005`), the IT Administrator must execute the [Employee Offboarding Checklist (`SOP-MRHC-OFF-01`)](offboarding-checklist.md) promptly to disable accounts, strip role group memberships, revoke active sessions, and verify sign-in denial across all in-scope identity providers.
- **Cause:** No standardized offboarding checklist existed linking on-premises AD disablement to cloud IdP suspension, session revocation, and sign-in verification.
- **Risk:** A terminated employee (`sokafor`) could retain active cloud access or valid sessions after HR separation.
- **Rating:** High Pre-Fix (`Likelihood: 3 × Impact: 4 = 12`) → **Partially remediated / Medium Post-Fix (`2 × 4 = 8`)**
- **Remediation:** Created an [Offboarding Checklist (`SOP-MRHC-OFF-01`)](offboarding-checklist.md) covering AD and Okta, verified AD offboarding (`Disabled Users` OU), removed `sokafor` from `GG-ClinicalSupport` in Okta, suspended the Okta account so it remains available for review, attempted a sign-in to confirm access denial, and captured the sequence in Okta System Log. Explicit session clearing was not performed in the baseline run, and `SOP-MRHC-OFF-01` has not yet been updated to include Microsoft Entra ID deprovisioning; updating the SOP and executing a timed end-to-end test run across AD, Okta, and Entra ID are planned.
- **Evidence:** [Offboarding Checklist](offboarding-checklist.md) | [AD Offboarded Account](../evidence/grc-controls/06-offboarded-account.png) | [Okta Offboarding & Denied Login](../evidence/grc-controls/06-offboarding-suspension.png)

---

## FND-MRHC-04: Privilege Creep Across Departmental Security Groups (`GG-IT` & `SG-MRHC-IT`)
*(Maps to `RSK-MRHC-04` in [Risk Register](risk-register.md) | Controls `CTL-MRHC-04` and `CTL-MRHC-09` in [Control Assessment Matrix](grc-controls.md))*

*Deliberate access drift simulations remediated via baseline manual User Access Review (AD/Okta) and automated Entra ID Access Review (`AR-MRHC-01`).*

- **Condition:** Finance user Marcus Lee (`mlee`) held an unauthorized active membership in `GG-IT` alongside `GG-Finance` in Okta, and was added to `SG-MRHC-IT` in Microsoft Entra ID during a second deliberate privilege-drift test.
- **Criteria:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.3 & §4.5 — Role-based group memberships (`GG-*` in AD/Okta and `SG-MRHC-*` in Entra ID) must match HR role records, separate standard user accounts from privileged admin accounts, and undergo quarterly User Access Reviews.
- **Cause:** Ad-hoc privilege elevation across decoupled identity planes lacked recurring User Access Reviews to detect and revoke lingering elevated group assignments.
- **Risk:** A Finance user holding IT group membership has access beyond what their role needs (a least-privilege violation), increasing blast radius if that account is compromised.
- **Rating:** High Pre-Fix (`Likelihood: 4 × Impact: 3 = 12`) → **Remediated / Low Post-Fix (`1 × 3 = 3`)**
- **Remediation:**
  - **AD & Okta (`CTL-MRHC-04`):** Completed a baseline manual access review across `GG-IT`, `GG-HR`, `GG-Finance`, and `GG-ClinicalSupport` in both AD and Okta. AD showed no drift; in Okta, removed `mlee` from `GG-IT`.
  - **Microsoft Entra ID (`CTL-MRHC-09`):** Enforced administrative separation (`admin-arivera` for scoped IT admin vs. `arivera` for daily Clinical access), configured Access Review `AR-MRHC-01` on `SG-MRHC-IT` with `Auto apply results to resource` enabled, approved `admin-arivera`, denied `mlee` with documented justification in `myaccess.microsoft.com`, and verified automated removal of `mlee` from `SG-MRHC-IT` *(recurring quarterly reviews across AD, Okta, and Entra ID planned)*.
- **Evidence:** [AD Access Review](../evidence/grc-controls/06-access-review.png) | [Okta RBAC Groups](../evidence/grc-controls/04-rbac-groups.png) | [Okta Remediation](../evidence/grc-controls/05-access-review-remediation.png) | [Drift Setup](../evidence/entra-id/08-access-review-drift-setup.png) | [Review Decisions](../evidence/entra-id/09-access-review-decisions.png) | [Remediated Membership](../evidence/entra-id/10-access-review-remediated.png)

---

## FND-MRHC-05: Insufficient Windows Security Event Log Retention Size (`MRHC-DC01`)
*(Maps to `RSK-MRHC-05` in [Risk Register](risk-register.md) | Control `CTL-MRHC-05` in [Control Assessment Matrix](grc-controls.md))*

*Configuration audit finding on Windows Server 2022 Domain Controller.*

- **Condition:** The Windows Security Event Log on `MRHC-DC01` used the default maximum log size (no "before" screenshot was captured), risking premature circular overwrite of authentication and account management audit records.
- **Criteria:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.6 — Domain controllers must enforce a minimum Security Event Log size of `196,608` KB (192 MB, a lab-chosen value) via Group Policy to support incident investigation and audit accountability.
- **Cause:** No custom Group Policy Object (GPO) was configured to override the default Windows Server Security log size limit.
- **Risk:** Critical authentication failures, privilege changes, or security group modifications could be overwritten before security review or audit evidence collection.
- **Rating:** Medium Pre-Fix (`Likelihood: 3 × Impact: 3 = 9`) → **Remediated / Low Post-Fix (`1 × 3 = 3`)**
- **Remediation:** Created and linked `GPO-MRHC-EventLog-Retention` to the `Domain Controllers` OU on `MRHC-DC01`, set **Maximum security log size** to `196608` KB (192 MB), enforced via `gpupdate /force`, and verified the applied setting in Event Viewer Properties.
- **Evidence:** [GPO Security Log Size](../evidence/grc-controls/gpo-security-log-size.png) | [Event Viewer Verified](../evidence/grc-controls/eventviewer-security-log-verified.png)
