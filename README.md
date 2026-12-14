# Active Directory, Okta, and Entra ID Identity Lab — Meadowridge Healthcare

A home lab for practicing identity and access management (IAM), helpdesk operations, and entry-level GRC tasks for a fictional healthcare organization, Meadowridge Healthcare. All users, domains, and data are fictional.

**Why I built this:** I built this lab to gain hands-on experience with Windows Server 2022, Active Directory, DNS, Group Policy, and cloud identity governance using Okta Workforce Identity and Microsoft Entra ID, and to connect that technical work to internal policies, control testing, gap assessments, findings, and risk tracking. I'm targeting entry-level helpdesk, IAM, and GRC analyst roles.

*Methodology note: I built and tested the lab controls first, then wrote [`POL-MRHC-AC-01`](policies/pol-mrhc-ac-01.md) to define what each control is required to enforce.*

## Repository Structure & Documentation

| Category | Document | What it shows |
| :--- | :--- | :--- |
| **Governance** | [Access Control Policy (`POL-MRHC-AC-01`)](policies/pol-mrhc-ac-01.md) | Baseline rules for passwords, MFA, least-privilege RBAC, offboarding workflows, and log retention |
| **Assessment** | [Control Assessment Matrix](docs/grc-controls.md) | Technical and governance controls tested (`CTL-MRHC-BASE-01` – `03`, `CTL-MRHC-01` – `09`) plus one tracked gap (`GAP-MRHC-AD-MFA`), with configuration evidence and open items tracked |
| **Gap Assessment** | [NIST CSF 2.0 `PR.AA` Gap Assessment (`RPT-MRHC-GAP-01`)](docs/compliance-gap-assessment.md) | Self-assessment of AD, Okta, and Entra ID against NIST CSF 2.0 `PR.AA-01` through `PR.AA-05` (`PR.AA-06` not assessed) with remediation roadmap |
| **Comparison** | [Multi-IdP Control Comparison (`RPT-MRHC-CMP-01`)](docs/multi-idp-comparison.md) | Side-by-side comparison of AD, Okta, and Entra ID controls (`PR.AA-03`, `PR.AA-05`) and Entra ID evidence index |
| **Remediation** | [GRC Findings & Remediation Log](docs/grc-findings.md) | 5 documented findings (`FND-MRHC-01` – `05`) tracked with status and open items |
| **Risk Tracking** | [Risk Register](docs/risk-register.md) | Operational risks (`RSK-MRHC-01` – `06`) tracked with controls, owners, and open planned improvements |
| **Operations** | [Helpdesk and IAM Tickets](docs/helpdesk-tickets.md) | Account lockout, password reset, onboarding, department transfer, and offboarding workflows |
| **Procedures** | [Offboarding Checklist (`SOP-MRHC-OFF-01`)](docs/offboarding-checklist.md) | Step-by-step checklist for disabling a leaver across Active Directory and Okta |
| **Troubleshooting** | [Break and Fix Log](docs/break-and-fix.md) | Root-cause troubleshooting for DNS/IP conflict, Print Spooler service, and NTFS share permissions |

## Environment

Hyper-V on a Windows 11 Pro host with 32 GB RAM using an internal virtual switch (`MRHC-Lab`), alongside a free Okta Integrator Plan org and a Microsoft Entra ID trial tenant (licensed for Entra ID Access Reviews) for cloud identity and governance testing.

| System / VM / Tenant | Platform / OS | Role | Specs / Scope | Network / Domain |
| :--- | :--- | :--- | :--- | :--- |
| `MRHC-DC01` | Windows Server 2022 Standard | Domain Controller, DNS, File Server | 4 GB RAM, 2 vCPUs, 60 GB disk | `192.168.50.10` (`corp.meadowridge.test`) |
| `MRHC-CL01` | Windows 11 Pro | Domain-joined workstation | 8 GB RAM, 2 vCPUs, 80 GB disk | `192.168.50.20` (`corp.meadowridge.test`) |
| **Okta Org** | Okta Workforce Identity (Integrator Plan) | Cloud IdP, MFA, RBAC & Lifecycle | Policies `AP-MRHC-01`, Zone `NZ-MRHC-US-Allowed` | Cloud tenant *(custom domain redacted)* |
| **Entra ID Tenant** | Microsoft Entra ID (Trial Tenant) | Cloud IdP, Conditional Access & Access Reviews | Policies `CA-MRHC-01`, `CA-MRHC-02`; Access Review `AR-MRHC-01` | `<tenant>.onmicrosoft.com` *(domain redacted)* |

## Active Directory, Okta & Entra ID RBAC Structure

```text
Meadowridge
├── On-Premises AD & Okta
│   ├── Users
│   │   ├── IT (arivera, pshah)
│   │   ├── HR (dbrooks, ntorres, mwilliams)
│   │   ├── Finance (mlee)
│   │   └── Clinical Support (empty — ntorres transferred, sokafor offboarded)
│   ├── Security Groups (created separately in AD & Okta): GG-IT, GG-HR, GG-Finance, GG-ClinicalSupport
│   ├── Computers: MRHC-CL01
│   └── Disabled Users (sokafor — offboarded)
└── Microsoft Entra ID
    ├── Accounts: bg-admin (Break-Glass), admin-arivera (Scoped IT Admin), arivera (Clinical), mlee (Finance)
    └── Security Groups: SG-MRHC-IT, SG-MRHC-HR, SG-MRHC-Finance, SG-MRHC-ClinicalSupport
```

## What I Did

1. Installed Windows Server 2022 on Hyper-V, assigned a static IP (`192.168.50.10`), installed AD DS and DNS, and promoted `MRHC-DC01` to a domain controller.
2. Built the Organizational Unit (OU) hierarchy, role-based security groups (`GG-*`), and fictional workforce user accounts, and joined `MRHC-CL01` to the domain.
3. Configured baseline Domain GPOs enforcing 14-character passwords, 5-attempt account lockouts, account management auditing, and `196,608` KB (192 MB, a lab-chosen value) Security Event Log size (`GPO-MRHC-EventLog-Retention`).
4. Worked five helpdesk and IAM tickets (`HD-002` was worked under the default password policy, before the 14-character GPO was applied) covering lockouts, password resets, onboarding, transfers, and offboarding, and resolved deliberate break-and-fix scenarios (DNS conflict, Print Spooler, and `\\MRHC-DC01\Finance` NTFS permissions).
5. Created a free Okta Integrator Plan org, set up matching `GG-*` RBAC groups, and enforced MFA (`Okta Verify / Passkey`) and configured U.S.-location sign-in restrictions (`AP-MRHC-01` / `NZ-MRHC-US-Allowed`; tested from a U.S. IP only).
6. Executed a baseline User Access Review remediating privilege creep (`mlee` removed from `GG-IT` in Okta; the AD review found no drift) and verified offboarding steps (`sokafor` disabled in AD, suspended in Okta, and stripped of group access; sessions were not cleared and the run was not timed).
7. Wrote the `POL-MRHC-AC-01` Access Control Policy and `SOP-MRHC-OFF-01` Offboarding Checklist, documenting controls, findings, and open items with redacted screenshot evidence.
8. Configured SAML 2.0 Single Sign-On with Okta as the IdP against IAMShowcase (`https://sptest.iamshowcase.com/acs`), mapping `firstName`, `lastName`, `email`, and filtered `GG-.*` groups under `AP-MRHC-01`.
9. Built a separate Microsoft Entra ID lab environment with role-aligned `SG-MRHC-*` groups, separated administrative and standard accounts (`bg-admin`, `admin-arivera`, `arivera`, `mlee`), configured app-based MFA (`CA-MRHC-01`) and legacy authentication blocking (`CA-MRHC-02`, tested with What-If only), and ran an automated Access Review (`AR-MRHC-01`) revoking unauthorized `mlee` membership from `SG-MRHC-IT`.

### SAML 2.0 Single Sign-On (Okta as IdP)

Okta acts as the identity provider (IdP) for a SAML 2.0 test application, validated against the free IAMShowcase SAML test service provider (SP). The test SP only displays the assertion it receives; it is not a production application.

- **Configuration:** Created a custom SAML 2.0 app integration in Okta using the SP's ACS URL (`https://sptest.iamshowcase.com/acs`) and Entity ID (`IAMShowcase`), with Okta signing the assertion (`RSA-SHA256`), and uploaded Okta's IdP metadata XML to the test SP.
- **Attributes and groups:** Mapped `firstName`, `lastName`, and `email`, plus a group attribute filtered to groups matching `GG-.*`. The parsed assertion shows these values.
- **Access control:** The app is assigned to `GG-<GroupName>` instead of individual users. `arivera` signed in, and `mlee`, who is not in an assigned group, was denied.
- **Sign-in policy:** The app uses `AP-MRHC-01`, so MFA is required to sign in.
- **Flows tested:** IdP-initiated and SP-initiated SSO.
- **Evidence:** Redacted screenshots, the parsed assertion, the negative-access test, and the Okta System Log event `user.authentication.sso` in [`evidence/saml-sso/`](evidence/saml-sso/).

### Microsoft Entra ID Access Control & Governance

Microsoft Entra ID (trial tenant `<tenant>.onmicrosoft.com`, licensed for Entra ID Access Reviews) was configured as a separate cloud identity environment alongside on-premises AD and Okta.

- **Completed tasks:**
  - Created four role-aligned security groups (`SG-MRHC-IT`, `SG-MRHC-HR`, `SG-MRHC-Finance`, `SG-MRHC-ClinicalSupport`) and baseline accounts (`bg-admin`, `admin-arivera`, `arivera`, `mlee`), separating daily clinical access (`arivera`) from scoped IT administration (`admin-arivera`) and a break-glass account (`bg-admin`, protected by a long complex password).
  - Configured `CA-MRHC-01` (`CTL-MRHC-07`; report-only first, then enabled) requiring app-based MFA (`Microsoft Authenticator`) for all cloud apps (excluding `bg-admin`) and verified enforcement in the interactive sign-in log for `arivera`.
  - Configured `CA-MRHC-02` (`CTL-MRHC-08`) blocking `Exchange ActiveSync clients` and `Other clients` (excluding `bg-admin`) and simulated `Block access` evaluation using the Entra ID What-If tool.
  - Executed Access Review `AR-MRHC-01` (`CTL-MRHC-09`) on `SG-MRHC-IT` with auto-apply enabled, approving `admin-arivera`, denying unauthorized Finance user `mlee` with documented justification, and verifying automated removal from `SG-MRHC-IT`.
- **Evidence:** Redacted screenshots (`01`–`10`) in [`evidence/entra-id/`](evidence/entra-id/), cross-environment comparison in [`docs/multi-idp-comparison.md`](docs/multi-idp-comparison.md), and NIST CSF 2.0 `PR.AA` gap assessment in [`docs/compliance-gap-assessment.md`](docs/compliance-gap-assessment.md).

## Screenshots and Evidence

### On-Premises Active Directory & Workstation Setup

#### 1. Server Manager
![Server Manager](evidence/ad-setup/01-server-manager.png)

#### 2. Server Identity
![Server Identity](evidence/ad-setup/02-server-identity.png)

#### 3. Active Directory Domain
![Active Directory Domain](evidence/ad-setup/03-active-directory-domain.png)

#### 4. Active Directory Structure
![Active Directory Structure](evidence/ad-setup/04-active-directory-structure.png)

#### 5. DNS Configuration on the Client
![DNS Configuration](evidence/ad-setup/05-dns-configuration.png)

#### 6. Client Joining the Domain
![Client Joining the Domain](evidence/ad-setup/06-client-domain.png)

#### 7. User Account Login
![User Account Login](evidence/ad-setup/07-user-login.png)

### Cloud IAM (Okta) & GRC Control Verification

#### 8. Super Admin MFA Enrollment (Okta Verify)
![Admin MFA](evidence/grc-controls/01-admin-mfa.png)

#### 9. Sign-In Authentication Policy & U.S. Dynamic Zone
![Auth Policy & Zone](evidence/grc-controls/02-auth-policy.png)

#### 10. Okta RBAC Security Groups (`GG-*`)
![Okta RBAC Groups](evidence/grc-controls/04-rbac-groups.png)

#### 11. User Access Review Remediation (`mlee` Removed from `GG-IT`)
![Okta Remediation](evidence/grc-controls/05-access-review-remediation.png)

#### 12. Offboarding & Denied Login Verification (`sokafor`)
![Okta Offboarding & Denied Login](evidence/grc-controls/06-offboarding-suspension.png)

### Cloud IAM & Identity Governance (Microsoft Entra ID)

#### 13. Entra ID Security Groups (`SG-MRHC-*`)
![Entra ID Security Groups](evidence/entra-id/01-entra-security-groups.png)

#### 14. Entra ID RBAC Baseline Users
![Entra ID Users RBAC](evidence/entra-id/02-entra-users-rbac.png)

#### 15. Administrative Role Separation (`bg-admin` & `admin-arivera`)
![Entra ID Role Separation](evidence/entra-id/03-entra-role-separation.png)

#### 16. Conditional Access Policy `CA-MRHC-01` (MFA Enforcement)
![CA-MRHC-01 Policy Config](evidence/entra-id/04-ca-mrhc-01-policy-config.png)

#### 17. Live MFA Sign-In Verification (`arivera`)
![CA-MRHC-01 Sign-In Log Success](evidence/entra-id/05-ca-mrhc-01-signin-log-success.png)

#### 18. Conditional Access Policy `CA-MRHC-02` (Block Legacy Authentication)
![CA-MRHC-02 Block Legacy Auth](evidence/entra-id/06-ca-mrhc-02-block-legacy-auth.png)

#### 19. What-If Simulation Blocking Legacy Protocols
![CA-MRHC-02 What-If Block](evidence/entra-id/07-ca-mrhc-02-what-if-block.png)

#### 20. Privilege Drift Setup on `SG-MRHC-IT` (`mlee` Added)
![Access Review Drift Setup](evidence/entra-id/08-access-review-drift-setup.png)

#### 21. Access Review Decisions & Denial Justification (`AR-MRHC-01`)
![Access Review Decisions](evidence/entra-id/09-access-review-decisions.png)

#### 22. Automated Privilege Revocation (`mlee` Removed from `SG-MRHC-IT`)
![Access Review Remediated](evidence/entra-id/10-access-review-remediated.png)

## Setup Problems Solved

**VM booted to PXE instead of the installer**
- **Problem:** On first startup, Hyper-V tried to boot from the network (PXE over IPv4) instead of the installation ISO.
- **Checks:** Reviewed the VM boot order and confirmed the ISO was attached and had EFI boot files.
- **Fix:** Restarted the VM, clicked into its console, and pressed a key at the "boot from CD or DVD" prompt.
- **Result:** The installer loaded.

**Time server errors after promotion**
- **Problem:** `dcdiag` could not locate a time server and reported the PDC role holder as down.
- **Fix:** Ran `w32tm /config /reliable:yes /update`, then restarted the `w32time` and `netlogon` services.
- **Result:** The locator and advertising tests passed.

**Domain user sign-in refused**
- **Problem:** A new user's sign-in was refused with a remote sign-in error.
- **Fix:** Turned off Hyper-V Enhanced session. No extra rights were given to the user.

## Limitations and Next Steps

- This is a single-DC home lab alongside a free Okta Integrator Plan org and a Microsoft Entra ID trial tenant rather than a multi-site production deployment.
- Active Directory, Okta, and Entra ID are not synchronized via directory sync; groups and policies are configured independently in each environment, and on-premises AD domain logons remain password-only (`RSK-MRHC-06`).
- **Next technical milestone:** Add Entra ID steps to `SOP-MRHC-OFF-01`, then complete an end-to-end timed test run on a fresh test user across AD, Okta, and Entra ID.
- **Ongoing GRC growth:** Expand the Risk Register and remediate prioritized items in [`docs/compliance-gap-assessment.md`](docs/compliance-gap-assessment.md).
- SAML tested against a test service provider only, not a production application.
- No location restriction was configured in Microsoft Entra ID; the U.S.-only Dynamic Network Zone exists in Okta only. - The Entra ID tenant is a 30-day Microsoft 365 trial (ends [DATE]; recurring billing was turned off), so the Entra evidence is a point-in-time record.

## What I Learned

- Hands-on testing matters whenever settings are changed or applied—assumptions about GPOs, NTFS permissions, Conditional Access exclusions, or sign-in policies fail quickly if unverified.
- Reading Command Prompt, PowerShell, Okta System Log, Entra ID sign-in logs, and What-If output thoroughly makes root-cause troubleshooting straightforward.
- Effective GRC documentation stays grounded in real technical configurations, explicit scope boundaries, and repeatable evidence rather than boilerplate claims.

## Use of AI

I used AI for step-by-step guidance, documentation drafting, and consistency reviews of the finished documents. I built the lab, configured Active Directory, Okta, and Entra ID, ran all tests, and captured and redacted the evidence myself.

*Format note: The risk register's column structure is adapted from the free Risk Register tool by [Cyber Compliance Academy](https://free-tools.cyber-compliance-academy.com/tools/?tool=risk). The scoring scales, risks, controls, and evidence links are my own, drafted with AI assistance and checked against my lab evidence.*
