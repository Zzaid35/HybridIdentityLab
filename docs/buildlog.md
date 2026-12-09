Created a virtual machine

Created a 365 for my company, Zaidco, using a business account; created an extra admin in case I lose access to my primary account for whatever reason; created test users, James Soul & Mark Brenton; created security group LIC-M365-BusinessPremium; assigned the license to this; added myself as the administrator, added the test users as members. 

11/25
Created a virtual machine for Cloud Sync Agent; used recommended specs, 8 GB RAM, 64 GB storage; used Windows Server 2022 as the operating system; changed the DNS to point towards the Domain Controller; signed in with Lab\Administrator. Installed Cloud Sync Agent Wizard, connected the two, but ran into an error at the end when attempting to confirm the Entra Provisioning agent configuration. "Error Message: Connector registration failed: Make sure your computer can connect to the Azure Active Directory Application Proxy Service." I followed a troubleshooting guide, checked if my network was able to reach the proper services, and updated my Windows system version. Checked if my DNS was corrupted. I stumbled upon the Private network connectors page in Entra, where I was given the message that "private network is currently disabled for your tenant". I downloaded the connector service and configured it, which in turn fixed my initial problem and allowed me to do a proper sync

11/27
I was going to sync my Active Directory from my company "Zaidco" to Entra. I decided first to create a new domain address for my company. I purchased zaidco.org from Cloudflare. Added the DNS records given by Microsoft and added it as an alternative domain. Next, I needed to update the employees I currently had in the system. I accessed Active Directory Trust and Domain and added the domain as an acceptable domain to use by the domain controller. I created a script that would take all actively employed users. Take their username/the prefix, and add a new suffix, @zaidco.org. I also updated my onboarding script so that, instead of the default domain given by the domain controller, it would give them the new domain instead. I was able to verify that all employees had their domain changed. 

In Entra, I configured the security group used for handing out licenses to users, "LIC-M365BusinessPremium." I changed it from assigned to dynamic, allowing me to submit a rule that would automatically add users to the group when the rule was true. The rule in this instance is that any user that ends with @zaidco.org is to be added | I created the new configuration from AD to Entra, added my agent on the Virtual machine, and then set up the scope so it would only grab actively employed users. I used the DN "OU=users,OU=Zaidco,DC=lab,DC=local". I confirmed that all the users from that DN were successfully synced over and the security group was added automatically.

11/28
Enabled password hash sync so users' on-prem AD passwords sync up to Entra ID, letting them use the same password for Microsoft 365. Enabled password writeback so password resets done in the cloud (SSPR or an admin reset) are written back to on-prem AD. Tested it with user "Alex Banana". In this instance, the user doesn't know his password and does a password reset. It asks him to authenticate his account using two of various options. The user selected App Authenticator code & Personal Email verification code. After that, it allowed the user back in. Right after, I tested to see if the new password would work when signing into a computer; the test was successful.

Enabled Conditional Access Policies, specifically requiring multifactor authentication for select admins & all users. 

12/03
Created a new Administrator; called it HelpDeskAdministrator. For roles, I gave him only Helpdesk Admin. Signed in with this test user to verify his permissions. I started by resetting a regular user; I was able to successfully change his password. Then I tried it on my main Administrator account. The password reset attempt failed. I went to Entra's Admin Center, where I wasn't able to inspect the properties of Entra, and when attempting to enter Conditional Access, I wasn't allowed in. 

12/05
Created a new virtual machine with specs matching the first one, 8 GB Ram, 64gb Storage, But the operating system is the latest Windows 11 Pro version. In Intune, I configured Automatic Enrollment for users that sign in to new devices, but my device still wouldn't connect to Intune; I verified that it was connected to Entra's Devices and that the status showed that "AzureAdJoined" was set to yes. For this device, I manually configured enrollment in the device settings and will figure out why it wouldn't automatically enroll. 

12/06 - (keep in buildlog or create a new document for compliance policy?)
Created a new compliance policy. This will let me know if a device isnt following the compliance requirements. The first one I created was specifically for Windows 10+ Devices. The compliance policy itself will just let the Administrator know of noncompliance but wont actually disable anything on its own, For automatic disabling of devices you need to pair this with a Conditional Access Policy. Specifications:

## Device Health

| Settings | Values | Why |
|---|---|---|
| BitLocker | required | BitLocker is a way to encrypt the device, protecting the data inside to keep it safe in case it's lost or stolen |
| Secure Boot | Required | Only lets trusted, signed boot software (the bootloader and early startup files) load before Windows starts. Blocks bootkits/rootkits that try to load before the OS and its security tools. |
| Code Integrity | Required | Checks that drivers and system files Windows loads are signed and haven't been tampered with. Blocks malicious or modified drivers. |


## System Security

| Settings | Values | Why |
|---|---|---|
|Require encryption of data storage on device | Required | Keeps the information safe and encrypted, Better protection against data leaks and stolen data |
| Firewall | Required | Controls how traffic interacts with specific ports, Disabling contact with certain ports or only allowing contact with certain ports, Outgoing and incoming|
| TPM | Required | Checks the device has a Trusted Platform Module, a security chip (virtual, on a VM) that stores encryption keys and verifies the boot process. BitLocker uses it to hold its keys. |
| AntiVirus | Required | Keeps the device more secure against threats like viruses & types of malware. |
| Antispyware | Required | Checks an antispyware product is installed and running and reported to Windows Security. Spyware is malware that secretly collects data like keystrokes, passwords, or browsing. Defender covers this. |
| Microsoft Defender Antimalware | Required | Best Antivirus/Malware protection you can get. |
| Microsoft Defender Antimalware security intelligence-up-to-date | Required | Checks Defender's virus definitions are current. Defender is only as good as its latest definitions, and outdated ones miss new threats. |
| Real-Time Protection | Required | Checks Defender is actively scanning files and processes as they open and run, instead of only during scheduled scans. |

Includes all users and marks device noncompliance immediately 





