# Support Tickets

Incidents handled in ServiceNow against the ZaidCo hybrid environment (lab.local AD → Entra ID via Cloud Sync, Intune, Conditional Access). Each ticket includes the investigation, root cause, fix and verification. Full ticket exports are linked in each section.

| Ticket | Issue | Root Cause | Fix |
|---|---|---|---|
| [INC0010003](#inc0010003--user-blocked-from-outlook-device-noncompliant) | User blocked from Outlook by Conditional Access | Device noncompliant: outdated Defender signatures; silent BitLocker blocked by mounted install media (Event 853) | Remote Defender update, Intune disk encryption policy, removed media |
| [INC0010004](#inc0010004--forgotten-password-sspr-not-registered) | User forgot password and couldn't reset it himself | User never registered for self-service password reset (SSPR) | Verified identity, admin password reset with forced change at next sign-in |
| [INC0010005](#inc0010005--new-phone-cant-approve-mfa) | User can't approve MFA prompts after getting a new phone | Microsoft Authenticator was registered to the old, wiped phone | Verified identity, required MFA re-registration, user registered the new phone |
| [INC0010006](#inc0010006--new-user-cant-access-outlook-no-license) | New user can't access Outlook or other M365 services | No Microsoft 365 license assigned during onboarding | Identified the cause from OWA error details, assigned Microsoft 365 Business Premium |

---

## INC0010003 – User Blocked from Outlook: Device Noncompliant

| Field | Value |
|---|---|
| **Caller** | Dwight Schruit (`dschruit@zaidco.org`) – Sales |
| **Device** | ZAIDCO – Windows 11 VM (Hyper-V), Microsoft Entra joined, Intune managed |
| **Channel / Priority** | Self-service / 4 – Low |
| **Opened / Resolved** | 2026-12-19 00:32 / 2026-12-19 01:43 |
| **Resolution** | Resolved – Permanent Fix Applied |
| **Full ticket** | [INC0010003.pdf](ss/Ticket1.pdf) |

**Summary:** User was blocked from Outlook by Conditional Access because his device was marked noncompliant in Intune. Two causes: Defender security intelligence was out of date, and the compliance policy required disk encryption while no policy existed to enable it. After a BitLocker policy was deployed, silent encryption still failed: install media was still mounted in the VM's virtual DVD drive (Event 853). Defender was updated remotely, an Intune disk encryption policy was deployed, the media was removed, and the device became compliant.

### Reported Issue

> "Tried signing into Outlook on my new laptop but it says this device cannot access company resources."

The sign-in was blocked by the Conditional Access policy **Windows 10/11 Conditional Access**, which requires a device marked as compliant for all cloud resources.

![User error](ss/Dwighterror.png)

### Investigation

**Intune → Device → Device compliance** showed:

| Setting | State |
|---|---|
| Microsoft Defender Antimalware security intelligence up-to-date | Not compliant |
| Encryption of data storage on device | Error – `2016281112` (Remediation failed) |
| All other settings | Compliant |

![Compliance before](ss/DwightPreCompliance.png)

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

![Event 853](ss/Dwight853.png)

Ejected the ISO, restarted the VM and synced. BitLocker enabled silently, and the recovery key was backed up to Entra ID.

![BitLocker on](ss/Dwightbitlockeron.png)

### Verification

- *Windows Device Encryption* policy → **Succeeded**
- All compliance settings → **Compliant**
- User confirmed Outlook access restored

![Compliance after](ss/DwightPostCompliance.png)

### Takeaways

- **Compliance policies check; configuration policies enforce.** Requiring encryption without a policy that enables it guarantees noncompliance.
- **Event logs give the real cause.** Intune's `Remediation failed` code was generic; the BitLocker-API log gave the exact cause.

---

## INC0010004 – Forgotten Password: SSPR Not Registered

| Field | Value |
|---|---|
| **Caller** | Liam Nechan (`lnechan@zaidco.org`) |
| **Channel / Priority** | Self-service / 3 – Moderate (raised from 4 – Low) |
| **Opened / Resolved** | 2026-12-19 04:44 / 2026-12-19 04:52 |
| **Resolution** | Resolved – Solution Provided |
| **Full ticket** | [INC0010004.pdf](ss/Ticket2.pdf) |

**Summary:** User forgot his password and couldn't reset it through self-service password reset because he had never registered for it. Verified his identity by phone, reset his password in Entra with a required change at next sign-in, and gave him the temporary password over the phone. He signed in and set a new password.

### Reported Issue

> "I forgot my password and it wont let me reset it."

The user attached a screenshot of the SSPR page: *"You can't reset your own password because you haven't registered for password reset."*

![SSPR error](ss/LiamError.png)

### Investigation

SSPR was enabled in the tenant, but the user had never registered any authentication methods, so self-service reset wasn't available to him. An admin reset was needed. Priority was raised to 3 – Moderate because the user was fully locked out.

### Resolution

1. **Identity verification.** Called the user back at the phone number on file in his HR record and verified his identity with his employee ID and manager's name.
2. **Password reset.** Reset his password in the Entra admin center with "require password change at next sign-in" enabled.
3. **Delivery.** Gave him the temporary password over the phone rather than in writing.

![passwordreset1](ss/LiamPasswordReset.png)
![passwordreset2](ss/LiamPasswordReset2.png)
### Verification

- User signed in and set a new password
- Confirmed sign-in to his device and Outlook

### Takeaways

- **SSPR only works if users register.** Enabling it isn't enough; users need to register their methods before they get locked out.
- **Verify before you reset.** A password reset request is a common social engineering target, so identity is confirmed through a callback to the number on file before any change.

---

## INC0010005 – New Phone: Can't Approve MFA

| Field | Value |
|---|---|
| **Caller** | Alex Banana (`abanana@zaidco.org`) |
| **Channel / Priority** | Self-service / 4 – Low |
| **Opened / Resolved** | 2026-12-19 05:21 / 2026-12-19 05:24 |
| **Resolution** | Resolved – Workaround Applied |
| **Full ticket** | [INC0010005.pdf](ss/Ticket3.pdf) |

**Summary:** User got a new phone and couldn't approve MFA prompts because Microsoft Authenticator was still registered to the old, wiped device. Verified identity by callback, required MFA re-registration in Entra to clear the old registration, and the user registered Authenticator on the new phone.

### Reported Issue

> "I got a new phone and I can't approve sign-ins anymore. My old phone is wiped."

### Investigation

**Entra → Users → Alex Banana → Authentication methods** showed Microsoft Authenticator registered to the old device (iPhone 13 Pro Max), set as the default sign-in method. With that phone wiped, the user had no way to approve MFA prompts.

![Authentication methods before](ss/AlexMobile.png)

### Resolution

1. **Identity verification.** Called the user back at the phone number on file and verified identity with employee ID and manager's name. MFA resets are a common social engineering target, so verification comes before any change.
2. **Required MFA re-registration.** Used **Require re-register multifactor authentication**, which deletes the user's phone numbers, Microsoft Authenticator apps and software OATH tokens, and prompts for registration at the next sign-in.

![Require re-register MFA](ss/RequireReregister.png)

### Verification

- User was prompted to register MFA at sign-in
- User registered Microsoft Authenticator on the new phone
- User confirmed sign-in is working

### Takeaways

- **Re-register clears all phone-based methods at once.** It removes Authenticator apps, phone numbers and software OATH tokens together, so the user starts clean instead of keeping stale methods tied to a lost device.
- **Verify identity before touching MFA.** Resetting MFA for an attacker hands them the account, so callback verification is required before any change.

---

## INC0010006 – New User Can't Access Outlook: No License

| Field | Value |
|---|---|
| **Caller** | Tyler Blake (`tblake@zaidco.org`) |
| **Device** | ZAIDCO – Windows 11 VM (Hyper-V), Microsoft Entra joined, Intune managed |
| **Channel / Priority** | Self-service / 4 – Low |
| **Opened / Resolved** | 2026-12-19 19:57 / 2026-12-19 20:08 |
| **Resolution** | Resolved |
| **Full ticket** | [INC0010006.pdf](ss/Ticket4.pdf) |

**Summary:** New user couldn't access Outlook or other Microsoft 365 services. The user's screenshot only showed a generic "Something went wrong" page, but the error details identified the cause: no mailbox and no license. The user's account had no Microsoft 365 license assigned during onboarding. Assigned Microsoft 365 Business Premium, which provisioned the mailbox and restored access.

### Reported Issue

> "I cant access microsoft outlook or any other service for some reason."

The user attached a screenshot of Outlook on the web showing **"Something went wrong."**

![User error](ss/TylerBlakeError.png)

### Investigation

The user wouldn't know what to make of the error page, but expanding the details showed the actual cause in the `err:` line:

```
err: Microsoft.Exchange.Clients.Owa2.Server.Core.OwaUserHasNoMailboxAndNoLicenseAssignedException
```

The user has no Exchange mailbox because no license is assigned. **Microsoft 365 admin center → Users → Tyler Blake → Licenses and apps** confirmed it: **Licenses (0)**, **Apps (0)**.

![No license assigned](ss/TylerLicense.png)

**Root cause:** the license was never assigned when the account was created during onboarding.

### Resolution

Assigned **Microsoft 365 Business Premium** to the user in the Microsoft 365 admin center. The license applied, enabling 60 apps and services, including Exchange Online, which provisioned the user's mailbox.

![License assigned](ss/TylerLicenseAdded.png)

### Verification

- Licenses and apps → **Licenses (1)**, Microsoft 365 Business Premium assigned
- User signed in to Outlook and confirmed access

### Takeaways

- **Error details give the real cause.** "Something went wrong" says nothing; the `err:` line named the exact problem, the same way the BitLocker event log did in INC0010003.
- **No license means no mailbox.** Exchange only creates a mailbox once a license with Exchange Online is assigned, so an unlicensed user can sign in but has nothing to open.
- **Licensing belongs in onboarding.** The tenant uses group-based licensing. Adding the license group to the onboarding script or checklist means new hires are licensed on day one, and moving this user into the group keeps their licensing consistent with everyone else.

---
