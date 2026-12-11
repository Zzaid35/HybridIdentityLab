Craeted multiple Conditional Access Policies, These Policies are meant to Grant access to Authorized Users or block access to Un-Authorized Users,

The Policies are 

Block Legacy Authentication

Multifactor Authentication for all users

Multifactor authentication for admins

Block Out-of-Country sign-in


## Block Legacy Authentication

| Policy | Users | Resources | Conditions | Grant | State |
|---|---|---|---|---|---|
| Block Legacy Authentication | All Users | All Resources | Client Apps: Exchange ActiveSync clients, Other Clients | Block Access | ON | 

This Conditional Access policy blocks older devices/legacy clients. For example; an older phone mail app that syncs email, calanderand other contacts using Activesync with basic authentication, Other examples: POP3, IMAP. Older office versions like Office 2010, which predates modern auth.

## Multifactor Authentication for all users

| Policy | Users | Resources | Conditions | Grant | State |
|---|---|---|---|---|---|
| Multifactor Authentication for all users | All Users except for break glass account | All Resources | No conditions | Grant Access (Require multifactor authentication | ON |

Require Multifactor Authentication for all devices. The methods for multifactor authentication are explained [here]. But simply the Microsoft Authentication app is required,

## Multifactor Authentication for all Admins
| Policy | Users | Resources | Conditions | Grant | State |
|---|---|---|---|---|---|
| Multifactor Authentication for all Admins | All Admins (14 selected directory roles) except for break glass account | All Resources | No conditions | Grant Access (Require multifactor authentication | ON |

## Block Out-of-Country sign-in
| Policy | Users | Resources | Conditions | Grant | State |
|---|---|---|---|---|---|
| Block Out-of-Country sign in |All Users & Admins | All Resources | Locations : All Locations excluding United States | Block Access | On |

Blocks access from out of country, reducing space for unauthorized entry. 

## Windows 10/11 devices Conditional access policy.
| Policy | Users | Resources | Conditions | Grant | State |
|---|---|---|---|---|---|
| Windows 10/11 Conditional Access | All Users & Admins | All Resources | Devices : Windows & Windows Phone. | Grant Access: Requires device to be marked as compliant | ON |

Required windows 10 & 11 devices to be marked as compliant using a [Compliant policy](docs/CompliancePolicy.md) set up earlier, , Devices marked as non compliant will be revoked access.












