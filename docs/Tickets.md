# INC0010003 – User Blocked from Outlook: Device Noncompliant

| Field | Value |
|---|---|
| **Ticket** | INC0010003 ([full ticket PDF](./INC0010003.pdf)) |
| **Caller** | Dwight Schruit (`dschruit@zaidco.org`) – Sales |
| **Device** | ZAIDCO – Windows 11 VM (Hyper-V), Microsoft Entra joined, Intune managed |
| **Channel** | Self-service |
| **Priority** | 4 – Low |
| **Opened / Resolved** | 2026-12-19 00:32 / 2026-12-19 01:43 |
| **Resolution** | Resolved – Permanent Fix Applied |

## Summary

User was blocked from Outlook by Conditional Access because his device was marked noncompliant in Intune. Two causes: Defender security intelligence was out of date, and the compliance policy required disk encryption while no policy existed to enable it. After a BitLocker policy was deployed, silent encryption still failed: install media was still mounted in the VM's virtual DVD drive (Event 853). Defender was updated remotely, an Intune disk encryption policy was deployed, the media was removed, and the device became compliant.

**Skills shown:** Conditional Access troubleshooting · Intune compliance and configuration policies · BitLocker silent encryption · Windows Event Viewer analysis · ServiceNow incident workflow

---

## 1. Reported Issue

> "Tried signing into Outlook on my new laptop but it says this device cannot access company resources."

The sign-in was blocked by the Conditional Access policy **Windows 10/11 Conditional Access**, which requires a device marked as compliant for all cloud resources.

![User error](./screenshots/INC0010003/01-user-error.png)

## 2. Investigation

**Company Portal (user's view)** listed two problems: *Encrypt your device* and *Update Windows Defender Antimalware signatures*, followed by "Automatic remediation failed."

![Company Portal](./screenshots/INC0010003/02-company-portal.png)

**Intune → Device → Device compliance** showed the per-setting results for the *Windows 10/11 Compliance Policy*:

| Setting | State |
|---|---|
| Microsoft Defender Antimalware security intelligence up-to-date | Not compliant |
| Encryption of data storage on device | Error – `2016281112` (Remediation failed) |
| All other settings | Compliant |

![Compliance before](./screenshots/INC0010003/03-compliance-before.png)

**Key finding:** the device overview showed **"No device configuration policies."** A compliance policy only *checks* whether a device is encrypted; it can't turn encryption on. Nothing in the tenant was enabling BitLocker, so the encryption check could never pass.

## 3. Resolution

### 3a. Defender security intelligence
Ran a Defender security intelligence update on the device through an Intune remote action, then synced. The setting returned to **Compliant**.

### 3b. BitLocker disk encryption policy
Created an Intune **Endpoint security → Disk encryption** policy (*Windows Device Encryption*) to enable BitLocker silently, with no user interaction:

| Setting | Value | Why |
|---|---|---|
| Require Device Encryption | Enabled | Turns on BitLocker |
| Allow Warning For Other Disk Encryption | Disabled | Required for silent encryption |
| Allow Standard User Encryption | Enabled | User is not a local admin |
| Configure Recovery Password Rotation | Refresh on for Entra ID-joined devices | Rotates the key after helpdesk use |
| OS drive recovery: save recovery info | Enabled | Recovery key escrowed to Entra ID |
| Do not enable BitLocker until recovery info is stored | True | Prevents an encrypted drive with no recoverable key |
| Startup PIN / additional authentication | Not configured | TPM-only unlock keeps encryption silent |

### 3c. Silent encryption still failing: root cause
After the policy applied, BitLocker showed **"Waiting for activation"** and compliance still reported an error.

**Event Viewer → Applications and Services Logs → Microsoft → Windows → BitLocker-API → Management** showed repeated **Event 853**:

> Failed to enable Silent Encryption. BitLocker Drive Encryption detected bootable media (CD or DVD) in the computer.

Error code `-2144272336`, converted to hex:

```powershell
'{0:X}' -f -2144272336   # 80310030
```

`0x80310030` means bootable media is present. The Windows install ISO was still mounted in the VM's virtual DVD drive.

![Event 853](./screenshots/INC0010003/04-event-853.png)

**Fix:** ejected the ISO (Hyper-V → Media → DVD Drive → Eject), restarted the VM and synced. BitLocker enabled silently, and the recovery key was backed up to Entra ID.

![BitLocker on](./screenshots/INC0010003/05-bitlocker-on.png)

## 4. Verification

- Intune: *Windows Device Encryption* policy → **Succeeded**
- Intune: all compliance settings → **Compliant**
- User confirmed Outlook access restored

![Compliance after](./screenshots/INC0010003/06-compliance-after.png)

## 5. Lessons Learned

- **Compliance policies check; configuration policies enforce.** Requiring encryption without a policy that enables it guarantees noncompliance.
- **Intune reporting lags.** Policy and compliance pages can show stale results for several minutes after a sync. Check the device's last check-in time before drawing conclusions.
- **Event logs give the real cause.** Intune's `Remediation failed` code was generic; the BitLocker-API log gave the exact cause.
- **Standard users can't run admin tools** like `manage-bde`, as intended. The BitLocker status page in Control Panel and the Intune portal work without elevation.

## 6. Follow-ups

- [ ] Scope the BitLocker policy to a device group instead of *All users* + *All devices*
- [ ] Enable escrow of key packages in addition to recovery passwords
- [ ] Add install-media removal to the VM build checklist
