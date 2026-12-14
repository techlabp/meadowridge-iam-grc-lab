# Break and Fix Log

Deliberate fault injection and root-cause troubleshooting records worked in a Windows Server 2022 Active Directory home lab (`corp.meadowridge.test`). All systems and users are fictional.

## Incident Summary

| Incident | System Affected | Root Cause | Resolution | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. DNS & Duplicate IP Conflict** | `MRHC-CL01` (`192.168.50.20`) | Accidental static IP collision (`192.168.50.10`) with `MRHC-DC01` | Restored static IP `192.168.50.20` and DNS `192.168.50.10` | Resolved |
| **2. Print Spooler Service Disabled** | `MRHC-CL01` | `Spooler` service stopped and set to `Disabled` | Re-enabled service to `Automatic` and started via `services.msc` | Resolved |
| **3. Finance Share Misconfiguration** | `\\MRHC-DC01\Finance` | NTFS Modify permissions assigned to `GG-HR` instead of `GG-Finance` | Restored least-privilege NTFS permissions (`GG-Finance` only) and logged `FND-MRHC-02` | Resolved |

---

## 1. DNS Break and Accidental IP Conflict

- **Planned Test:** Changed the client's (`MRHC-CL01`) DNS server to an invalid address (`192.168.50.99`) to simulate a name-resolution outage.
- **What Went Wrong:** During interface configuration, the client's IPv4 address was accidentally set to `192.168.50.10`—matching `MRHC-DC01`.
- **Symptom:** Even after correcting the DNS server setting, `MRHC-CL01` could not open `\\corp.meadowridge.test`, and `nslookup` timed out with no response.
- **What I Checked:**
  1. **DNS on `MRHC-DC01`:** `nslookup` timed out initially, then resolved `corp.meadowridge.test`.
  2. **DC Network Profile:** Showed `Public`; restarted the network adapter so it returned to `DomainAuthenticated`, yet the client still failed.
  3. **Client-to-DC Connectivity:** Ping and TCP port `53` tests from `MRHC-CL01` to `192.168.50.10` failed.
  4. **Client Interface (`ipconfig /all`):** Revealed `192.168.50.10 (Duplicate)` alongside an automatic `169.254.x.x` APIPA fallback address.
- **Cause:** Duplicate IPv4 address (`192.168.50.10`) between `MRHC-CL01` and `MRHC-DC01`.
- **Fix:** Reconfigured `MRHC-CL01` to its assigned static IP `192.168.50.20` with preferred DNS `192.168.50.10`.
- **Retest:** Verified `192.168.50.20` in `ipconfig /all`, confirmed `nslookup` resolved `corp.meadowridge.test`, and opened `\\corp.meadowridge.test` cleanly.
- **Evidence:** [Symptom](../evidence/break-and-fix/07-dns-symptom.png) | [Duplicate IP](../evidence/break-and-fix/07-duplicate-ip.png) | [IP fixed](../evidence/break-and-fix/07-ip-fixed.png) | [Retest](../evidence/break-and-fix/07-dns-retest.png)
- **Reference:** [SANS Internet Storm Center, "Windows, Fixed IPv4 Addresses and APIPA"](https://isc.sans.edu/diary/28380) (a conflicting static address can make Windows fall back to a 169.254.x.x address). - **What I Learned:** When name resolution fails after a network change, check Layer 3 IP addressing (`ipconfig /all`) before assuming DNS service failure—a `(Duplicate)` IPv4 flag immediately points to an address collision.

---

## 2. Print Spooler Service Disabled

- **Planned Test:** Stopped the Print Spooler (`Spooler`) service on `MRHC-CL01` and changed its startup type to `Disabled`.
- **Symptom:** Attempting to print a document hung on loading, and all local/virtual printers—including **Microsoft Print to PDF**—disappeared.
- **What I Checked:** Opened `services.msc` on `MRHC-CL01` and confirmed the **Print Spooler** service status was stopped and set to `Disabled`.
- **Cause:** Print Spooler service stopped and disabled.
- **Fix:** Opened `services.msc` with administrative privileges, set **Print Spooler** startup type to `Automatic`, and started the service.
- **Retest:** Confirmed **Microsoft Print to PDF** reappeared and successfully printed a test document to PDF.
- **Evidence:** [Symptom](../evidence/break-and-fix/07-spooler-symptom.png) | [Disabled](../evidence/break-and-fix/07-spooler-disabled.png) | [Running](../evidence/break-and-fix/07-spooler-running.png) | [Print test](../evidence/break-and-fix/07-spooler-print-test.png)
- **Note:** The disabled state was briefly recreated afterward to capture the configuration screenshot before restoring the service.
- **Reference:** [Microsoft Learn: Print Spooler service not running](https://learn.microsoft.com/en-us/troubleshoot/windows-server/printing/print-spooler-service-not-running). - **What I Learned:** Missing printers across all applications usually point to the local `Spooler` service rather than a single driver, and modifying service startup states requires elevated administrator rights.

---

## 3. Finance Share Permissions Misconfiguration (`FND-MRHC-02`)

- **Planned Test:** Deliberately misconfigured NTFS permissions on `\\MRHC-DC01\Finance` to test least-privilege RBAC enforcement ([Access Control Policy `POL-MRHC-AC-01`](../policies/pol-mrhc-ac-01.md) Section 4.3).
- **Symptom:** Members of `GG-HR` (`dbrooks`) could open and modify files inside `\\MRHC-DC01\Finance`, while authorized Finance user Marcus Lee (`mlee`, `GG-Finance`) received **Access Denied**.
- **What I Checked:** Signed in as `dbrooks` (`GG-HR`) and confirmed unauthorized folder access, then signed in as `mlee` (`GG-Finance`) and confirmed access denial. Inspected the folder's **Security** tab on `MRHC-DC01` and found `GG-HR` granted **Modify** access instead of `GG-Finance`.
- **Cause:** NTFS folder permissions on `\\MRHC-DC01\Finance` were assigned to `GG-HR` rather than `GG-Finance`.
- **Fix:** Updated NTFS permissions in **Advanced Security Settings** on `MRHC-DC01` to remove `GG-HR` and grant **Modify** access to `GG-Finance` only.
- **Retest:** Signed back in as `dbrooks` (`GG-HR`) and confirmed **Access Denied**, then signed in as `mlee` (`GG-Finance`) and verified full folder access was restored.
- **Evidence:** [Finance denied](../evidence/break-and-fix/07-perm-finance-denied.png) | [HR access](../evidence/break-and-fix/07-perm-hr-access.png) | [Cause](../evidence/break-and-fix/07-perm-cause.png) | [Fixed](../evidence/break-and-fix/07-perm-fixed.png) | [Finance retest](../evidence/break-and-fix/07-perm-retest-finance.png) | [HR retest](../evidence/break-and-fix/07-perm-retest-hr.png)
- **Suggested Prevention (not a current policy requirement):** Require documented Finance data owner approval in a change/helpdesk ticket before modifying share ACLs, and validate negative access testing (`GG-HR` denied) during quarterly reviews.
- **Related GRC Artifacts:** Tracked and remediated under `FND-MRHC-02` in [GRC Findings & Remediation Log](grc-findings.md) and verified under `CTL-MRHC-02` in [Control Assessment Matrix](grc-controls.md).
- **What I Learned:** Validating file share permissions requires both positive testing (confirming the authorized group has access) and negative testing (logging into an unauthorized department account to prove access is blocked).
