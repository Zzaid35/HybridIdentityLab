# ZaidCo Hybrid Identity Lab

A home lab build that connects a small company's on-premises Active Directory to Microsoft Entra ID and Microsoft 365. It picks up where [DomainControllerLab](https://github.com/Zzaid35/DomainControllerLab) left off: the same users sync to the cloud, sign in to Microsoft 365 with the password they already have, and are protected by MFA, Conditional Access and Intune device compliance.

**Skills:** Microsoft Entra ID · Entra Cloud Sync · Password hash sync · SSPR & password writeback · MFA · Conditional Access · Intune · Compliance policies · Dynamic groups · Group-based licensing · Entra RBAC · PowerShell · Active Directory · Hyper-V

```mermaid
flowchart LR
    subgraph KVM["Ubuntu KVM Host"]
        DC01["DC01<br/>Server 2025 Core<br/>AD DS + DNS<br/>lab.local"]
    end

    subgraph HV["Hyper-V Host"]
        SYNC["Sync01<br/>Server 2022<br/>Cloud Sync agent (gMSA)"]
        W11["Windows 11 Pro VM<br/>Entra joined<br/>Intune managed"]
    end

    subgraph CLOUD["Microsoft Cloud · zaidco.org"]
        ENTRA["Entra ID<br/>Users · Groups<br/>MFA · SSPR · Conditional Access"]
        INTUNE["Intune<br/>Compliance policy"]
        M365["Microsoft 365<br/>Exchange Online · Office apps"]
    end

    DC01 -- "LDAP" --> SYNC
    SYNC -- "Users, groups, password hashes" --> ENTRA
    ENTRA -. "Password writeback" .-> SYNC
    W11 -- "Sign-in + MFA" --> ENTRA
    W11 -- "Compliance status" --> INTUNE
    INTUNE --> ENTRA
    ENTRA --> M365
```

---

## Highlights

- **Hybrid identity with Entra Cloud Sync.** On-prem AD syncs to Entra ID through a lightweight provisioning agent running as a gMSA. Password hash sync means users keep one password for both. Sync is scoped to the employee OU, not the whole domain.
- **Fixed the UPN before syncing.** `lab.local` can't be verified in Entra, so I registered `zaidco.org`, added it as a UPN suffix in AD, and moved every active employee to it with a PowerShell script. The onboarding script now gives new hires the new suffix by default.
- **Licensing by rule, not by hand.** A dynamic security group picks up every `@zaidco.org` user and assigns Microsoft 365 Business Premium, so a new hire is licensed as soon as they sync.
- **Self-service password reset that writes back to AD.** A user who forgets their password verifies with two methods, resets it in the cloud, and the new password works at an on-prem domain sign-in. Tested end to end.
- **Conditional Access rolled out in report-only first.** Five policies: MFA for all users, MFA for admins, block legacy authentication, block sign-ins from outside the US, and require a compliant device on Windows. Each was checked with What If and the sign-in logs before being turned on. The Intune compliance policy only flags a device; the Conditional Access policy is what blocks it.
- **Least privilege, tested.** The help desk account holds only the Helpdesk Administrator role. It can reset a standard user's password but not an admin's, and it can't open Conditional Access.
- **A sync agent that wouldn't register.** Agent setup failed with *"Connector registration failed."* After ruling out network reachability, DNS and OS updates, I found Private Network was disabled for the tenant. Installing and configuring the connector service fixed registration. [Details](docs/troubleshooting.md)

---

## Contents

| Document | What's in it |
|---|---|
| [Environment](docs/01-environment.md) | VMs, domains, network, and the OU structure that syncs to the cloud |
| [Cloud Sync](docs/02-cloud-sync.md) | Custom domain, UPN migration, agent install, sync scope, password hash sync |
| [Group-based licensing](docs/03-group-licensing.md) | Dynamic group rule and license assignment |
| [MFA & SSPR](docs/04-mfa-sspr-writeback.md) | Authentication methods, self-service password reset, writeback test |
| [Conditional Access](docs/05-conditional-access.md) | All five policies, report-only rollout, What If testing |
| [Least privilege](docs/06-least-privilege-rbac.md) | Helpdesk Administrator role and what it can and can't do |
| [Intune & compliance](docs/07-intune-compliance.md) | Device enrollment, compliance settings, and the reasoning behind each |
| [Troubleshooting](docs/troubleshooting.md) | Problems hit during the build and how they were fixed |
| [Scripts](scripts) | UPN suffix migration and the updated onboarding script |
| Policy exports | *Coming soon:* Conditional Access policies exported as JSON with Microsoft Graph PowerShell |
| Tickets | *Coming soon:* common Microsoft 365 admin tickets (shared mailbox, distribution list, MFA reset, missing license) |

---

## Environment

| Component | Details |
|---|---|
| Domain controller | `DC01`, Windows Server 2025 Core on the Ubuntu KVM host (from [DomainControllerLab](https://github.com/Zzaid35/DomainControllerLab)) |
| On-prem domain | `lab.local` |
| Sync server | `Sync01`, Windows Server 2022 (Desktop Experience) in Hyper-V, domain-joined, running the Entra Cloud Sync provisioning agent |
| Test device | Windows 11 Pro VM in Hyper-V, Entra joined, Intune enrolled |
| Cloud tenant | Microsoft 365 Business Premium (trial): Entra ID P1, Intune, Exchange Online |
| Public domain | `zaidco.org`, verified in Entra and used as the UPN suffix |
| Sync scope | `OU=Users,OU=ZaidCo,DC=lab,DC=local` (active employees only) |

---

## Lab vs. Production

Some choices were made for a home lab and would be done differently in a real environment:

- **One sync agent.** Production runs at least two Cloud Sync agents, so sync and password writeback keep working if one server goes down.
- **The break-glass account is excluded only from the MFA policies.** Production excludes emergency access accounts from every Conditional Access policy, so a location or device rule can't lock out the last way in.
- **Admins need the same MFA as everyone else.** Production would require a phishing-resistant authentication strength, such as FIDO2 keys or Windows Hello for Business, for admin roles.
- **Noncompliant devices are blocked immediately.** Production usually allows a grace period so one out-of-date setting doesn't lock someone out in the middle of a workday.
- **The sync server and test device run in Hyper-V on a desktop PC.** In production, sync servers run on dedicated, monitored server infrastructure.
