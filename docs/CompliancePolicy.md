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
