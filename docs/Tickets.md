# Support Tickets

Incidents handled in ServiceNow against the ZaidCo hybrid environment (lab.local AD → Entra ID via Cloud Sync, Intune, Conditional Access). Each ticket includes the investigation, root cause, fix and verification. Full ticket exports are linked in each section.

| Ticket | Issue | Root Cause | Fix |
|---|---|---|---|
| [INC0010003](#inc0010003--user-blocked-from-outlook-device-noncompliant) | User blocked from Outlook by Conditional Access | Device noncompliant: outdated Defender signatures; silent BitLocker blocked by mounted install media (Event 853) | Remote Defender update, Intune disk encryption policy, removed media |

---

## INC0010003 – User Blocked from Outlook: Device Noncompliant

| Field | Value |
|---|---|
| **Caller** | Dwight Schruit (`dschruit@zaidco.org`) – Sales |
| **Device** | ZAIDCO – Windows 11 VM (Hyper-V), Microsoft Entra joined, Intune managed |
| **Channel / Priority** | Self-service / 4 – Low |
| **Opened / Resolved** | 2026-12-19 00:32 / 2026-12-19 01:43 |
| **Resolution** | Resolved – Permanent Fix Applied |
| **Full ticket** | [INC0010003.pdf](./pdfs/INC0010003.pdf) |

**Summary:** User was blocked from Outlook by Conditional Access because his device was marked noncompliant in Intune. Two causes: Defender security intelligence was out of date, and the compliance policy required disk encryption while no policy existed to enable it. After a BitLocker policy was deployed, silent encryption still failed: install media was still mounted in the VM's virtual DVD drive (Event 853). Defender was updated remotely, an Intune disk encryption policy was deployed, the media was removed, and the device became compliant.

### Reported Issue

> "Tried signing into Outlook on my new laptop but it says this device cannot access company resources."

The sign-in was blocked by the Conditional Access policy **Windows 10/11 Conditional Access**, which requires a device marked as compliant for all cloud resources.

![User error](./screenshots/INC0010003/01-user-error.png)

### Investigation

**Company Portal (user's view)** listed two problems: *Encrypt your device* and *Update Windows Defender Antimalware signatures*, followed by "Automatic remediation failed."

![Company Portal](./screenshots/INC0010003/02-company-portal.png)

**Intune → Device → Device compliance** showed:

| Setting | State |
|---|---|
| Microsoft Defender Antimalware security intelligence up-to-date | Not compliant |
| Encryption of data storage on device | Error – `2016281112` (Remediation failed) |
| All other settings | Compliant |

![Compliance before](./screenshots/INC0010003/03-compliance-before.png)

**Key finding:** the device overview showed **"No device configuration policies."** A compliance policy only *checks* whether a device is encrypted; it can't turn encryption on. Nothing in the tenant was enabling BitLocker, so the encryption check could never pass.

### Resolution

**1. Defender security intelligence.** Ran a Defender security intelligence update on the device through an Intune remote action, then synced. The setting returned to Compliant.

**2. BitLocker disk encryption policy.** Created an Intune **Endpoint security → Disk encryption** policy (*Windows Device Encryption*) to enable BitLocker silently, with no user interaction:

| Setting | Value | Why |
|---|---|---|
| Require Device Encryption | Enabled | Turns on BitLocker |
| Allow Warning For Other Disk Encryption | Disabled | Required for silent encryption |
| Allow Standard User Encryption | Enabled | User is not a local admin |
| Configure Recovery Password Rotation | Refresh on for Entra ID-joined devices | Rotates the key after helpdesk use |
| OS drive recovery: save recovery info | Enabled | Recovery key escrowed to Entra ID |
| Do not enable BitLocker until recovery info is stored | True | Prevents an encrypted drive with no recoverable key |
| Startup PIN / additional authentication | Not configured | TPM-only unlock keeps encryption silent |

**3. Root cause of the failed silent encryption.** After the policy applied, BitLocker showed *"Waiting for activation"* and compliance still reported an error. The **BitLocker-API → Management** event log showed repeated **Event 853**:

> Failed to enable Silent Encryption. BitLocker Drive Encryption detected bootable media (CD or DVD) in the computer.

Error code `-2144272336`, converted to hex:

```powershell
'{0:X}' -f -2144272336   # 80310030
```

`0x80310030` means bootable media is present. The Windows install ISO was still mounted in the VM's virtual DVD drive.

![Event 853](./screenshots/INC0010003/04-event-853.png)

Ejected the ISO, restarted the VM and synced. BitLocker enabled silently, and the recovery key was backed up to Entra ID.

![BitLocker on](./screenshots/INC0010003/05-bitlocker-on.png)

### Verification

- *Windows Device Encryption* policy → **Succeeded**
- All compliance settings → **Compliant**
- User confirmed Outlook access restored

![Compliance after](./screenshots/INC0010003/06-compliance-after.png)

### Takeaways

- **Compliance policies check; configuration policies enforce.** Requiring encryption without a policy that enables it guarantees noncompliance.
- **Event logs give the real cause.** Intune's `Remediation failed` code was generic; the BitLocker-API log gave the exact cause.

---
