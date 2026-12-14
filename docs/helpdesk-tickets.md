# Helpdesk and IAM Tickets

Simulated Tier 1/2 helpdesk and identity lifecycle tickets worked across Windows Server 2022 Active Directory (`corp.meadowridge.test`) and Okta Workforce Identity and later mapped to the [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md). All users and records are fictional.

## Ticket Summary

| Ticket ID | Category | User (`Handle`) | Department | Status |
| :--- | :--- | :--- | :--- | :--- |
| **HD-001** | Account Lockout | Marcus Lee (`mlee`) | Finance | Closed |
| **HD-002** | Forgotten Password | Priya Shah (`pshah`) | IT | Closed |
| **HD-003** | New Hire Onboarding | Michael Williams (`mwilliams`) | HR | Closed |
| **HD-004** | Department Transfer | Nina Torres (`ntorres`) | Clinical Support → HR | Closed |
| **HD-005** | Employee Offboarding | Sam Okafor (`sokafor`) | Clinical Support | Closed |

---

## HD-001: Account Lockout

- **User:** Marcus Lee (`mlee`), Finance
- **Request:** Cannot sign in; account is locked out after multiple failed attempts.
- **Actions:** Confirmed the lockout status in Active Directory Users and Computers (ADUC), verified no anomalous activity, and unlocked the account (**Properties > Account**).
- **Verification:** Confirmed the lockout event in PowerShell (`Event ID 4740`). After unlocking, Marcus signed in successfully on `MRHC-CL01`.
- **Evidence:** [Locked out](../evidence/helpdesk/05-hd001-locked.png) | [Event 4740](../evidence/helpdesk/05-hd001-event-4740.png) | [Sign-in](../evidence/helpdesk/05-hd001-signin.png)
- **Status:** Closed

## HD-002: Forgotten Password

- **User:** Priya Shah (`pshah`), IT
- **Request:** Forgot domain password and cannot sign in.
- **Actions:** Reset password to a temporary password in ADUC that met the default domain password policy in effect at the time and checked **User must change password at next logon**. *(Operational note: In a production environment, caller identity is verified via out-of-band HR/manager confirmation before issuing a reset.)*
- **Verification:** Priya signed in with the temporary password, was prompted to update it, and set a new password. This ticket was worked under the default domain password policy, before the 14-character policy (`POL-MRHC-AC-01` Section 4.1) was applied, so the new password was not 14 characters.
- **Evidence:** [Password reset](../evidence/helpdesk/05-hd002-reset.png) | [Sign-in](../evidence/helpdesk/05-hd002-signin.png)
- **Status:** Closed

## HD-003: New Hire Onboarding

- **User:** Michael Williams (`mwilliams`), HR
- **Request:** Provision domain and RBAC access for a new HR hire.
- **Actions:** Created the user account in the `HR` Organizational Unit (OU), set a temporary password requiring change at first logon, and assigned the `GG-HR` security group (`POL-MRHC-AC-01` Section 4.3). In Okta, `mwilliams` was also added to `GG-HR` (see [Okta RBAC Groups](../evidence/grc-controls/04-rbac-groups.png)).
- **Issue Encountered:** Initial workstation sign-in was refused with a remote sign-in error; resolved by disabling Hyper-V Enhanced Session mode without granting elevated rights.
- **Verification:** Confirmed `GG-HR` group membership in ADUC. Michael completed his first sign-in on `MRHC-CL01` and changed his temporary password.
- **Evidence:** [Group membership](../evidence/helpdesk/05-hd003-member-of.png) | [Sign-in](../evidence/helpdesk/05-hd003-signin.png)
- **Status:** Closed

## HD-004: Department Transfer

- **User:** Nina Torres (`ntorres`), Clinical Support → HR
- **Request:** Update access following internal transfer from Clinical Support to HR.
- **Actions:** Removed `GG-ClinicalSupport` group membership, added `GG-HR`, and moved the user object from the `Clinical Support` OU to the `HR` OU to enforce least-privilege RBAC. These steps were performed in Active Directory; the Okta group change was not recorded for this ticket.
- **Verification:** Confirmed prior state (`Clinical Support` OU + `GG-ClinicalSupport`) and post-change state (`HR` OU + `GG-HR` only, with `GG-ClinicalSupport` removed).
- **Evidence:** [Before](../evidence/helpdesk/05-hd004-before.png) | [After](../evidence/helpdesk/05-hd004-after.png)
- **Status:** Closed

## HD-005: Employee Offboarding

- **User:** Sam Okafor (`sokafor`), Clinical Support
- **Request:** Employee departure; revoke Active Directory and Okta access promptly upon HR separation notice (`POL-MRHC-AC-01` Section 4.4).
- **Actions:** Disabled the Active Directory account, reset the password to a random value, stripped security group memberships (leaving default `Domain Users`), moved the object to the `Disabled Users` OU, and suspended the corresponding Okta Workforce Identity account (`CTL-MRHC-03`).
- **Groups Removed:** `GG-ClinicalSupport`
- **Limitations:** Explicit session clearing was not performed and timing was not measured; a timed retest is planned (`CTL-MRHC-03`, `FND-MRHC-03`).
- **Verification:** Confirmed Sam's AD account is disabled inside the `Disabled Users` OU, `GG-ClinicalSupport` is removed, workstation logon on `MRHC-CL01` is refused, and Okta sign-in is blocked (recorded in [Control Assessment Matrix](grc-controls.md)).
- **Evidence:** [Before](../evidence/helpdesk/05-hd005-before.png) | [After](../evidence/helpdesk/05-hd005-after.png) | [Sign-in refused](../evidence/helpdesk/05-hd005-refused.png)
- **Status:** Closed
