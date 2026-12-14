# Employee Offboarding Checklist

**Document ID:** `SOP-MRHC-OFF-01`
**Owner:** Security & Compliance Lead (fictional role), IT & Security Operations
**Scope:** Windows Server 2022 Active Directory (`MRHC-DC01`, `MRHC-CL01`) and Okta Workforce Identity (Microsoft Entra ID steps are not yet included; planned under `FND-MRHC-03`)
**Out of Scope:** Email mailboxes, third-party/downstream applications, physical devices/laptops, and facility badges
**Policy Reference:** [Access Control Policy (`POL-MRHC-AC-01`)](../policies/pol-mrhc-ac-01.md) §4.4
**Related Artifacts:** [HD-005 Offboarding Ticket](helpdesk-tickets.md#hd-005-employee-offboarding) | [CTL-MRHC-03](grc-controls.md) | [FND-MRHC-03](grc-findings.md#fnd-mrhc-03-unstandardized-offboarding-workflow-sokafor) | [RSK-MRHC-03](risk-register.md)
**Status:** Checklist created. The HD-005 baseline run is recorded below. A full end-to-end test run is pending.

Operational checklist for deprovisioning a departing user across Active Directory and Okta Workforce Identity promptly after an HR separation notice. All users and systems are fictional.

---

## Phase 1: Request & Pre-Check
- [ ] **HR Coordinator:** Confirm the written separation notice and record the associated ticket ID (for example, `HD-005`).
- [ ] **IT Admin:** Identify the departing user's Active Directory account, department OU, and role-based security group memberships (`GG-IT`, `GG-HR`, `GG-Finance`, `GG-ClinicalSupport`).
- [ ] **IT Admin:** Locate the matching user profile in Okta Universal Directory.

## Phase 2: Active Directory Deprovisioning (Performed by IT Admin)
- [ ] **Disable Account:** In Active Directory Users and Computers (ADUC), disable the user account.
- [ ] **Reset Password:** Set a new random password so the old password cannot be used.
- [ ] **Remove Role Groups:** Remove departmental and role security groups (`GG-*`), leaving the default `Domain Users` membership.
- [ ] **Move to Disabled OU:** Move the user account into the `Disabled Users` OU.
- [ ] **Verify Sign-In Block:** Attempt a sign-in on `MRHC-CL01` and confirm access is refused.

## Phase 3: Okta Workforce Identity Deprovisioning (Performed by IT Admin)
- [ ] **Remove Role Groups:** In the Okta Admin Console, remove the user from assigned `GG-*` groups.
- [ ] **Clear Active Sessions:** Use the Okta action that clears the user's sessions (for example, **More Actions > Clear User Sessions**; menu labels may vary).
- [ ] **Suspend Account:** Use **More Actions > Suspend** to block Okta sign-ins and stop active Okta sessions (per [Okta documentation](https://help.okta.com/oie/en-us/content/topics/users-groups-profiles/usgp-deactivate-user-account.htm)) while keeping the account and profile available for review and reactivation, similar to disabling (not deleting) the account in AD. **Deactivate** was not used because it also removes app assignments and admin roles, and restoring the account may require reassigning apps. **Delete** cannot be undone. Okta notes that a suspended user can still reach downstream apps that allow direct sign-in ([Okta Support](https://support.okta.com/help/s/article/differences-between-deactivated-and-suspended-user-states-in-okta)); those apps are out of scope for this lab.
- [ ] **Verify Sign-In Block:** Test authentication at the Okta sign-in page and confirm sign-in is denied.

## Phase 4: Evidence & Closure (Performed by IT Admin and Security / Compliance)
- [ ] Save redacted screenshots of the disabled AD account in the `Disabled Users` OU, Okta group removal, Okta suspension, and the sign-in denial or System Log entry under `evidence/`.
- [ ] Record completion details in the Execution Record below and close the Help Desk ticket.

---

## Checklist Execution Record

| Ticket ID | User (`Handle`) | Start Time | End Time | Performed By | Verified By | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `HD-005` *(baseline lab run)* | Sam Okafor (`sokafor`) | Not recorded | Not recorded | Lab operator | Self-check (no independent verifier in this lab) | AD account disabled, password reset (per `HD-005`), and moved to `Disabled Users` OU; `GG-ClinicalSupport` removed; Okta account suspended and sign-in denial verified. The explicit Clear User Sessions step was not performed in this run, and session termination was not separately verified (Suspend also stops Okta sessions per Okta documentation). Related: `FND-MRHC-03`. |
| *Next run* | *TBD* | *Not yet performed* | *Not yet performed* | *Lab operator* | *In an organization, a second person would verify* | *Planned: run on a fresh test user and record the start and end times.* |
