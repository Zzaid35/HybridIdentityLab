Created a virtual machine

Creted a 365 for my company zaidco, using businuss acount, created an extra admin incase i lose access on my primary account for whatever reason, Created test users, James soul & Mark Brenton, Created security group LIC-M365-BusinessPremium, Assigned the liscence to this, added My self as the administrator, added the test users as members. 

Gave test user (james soul) Help Desk ADministrator, Logged in on a new browser, Attempted to change password for the other test user (Mark Brenton) aswell as change my admin password, I was able to reset Mark Brenton's password but not my administrator password.

11/25
created a virtual machine for Cloud Sync Agent; used recommended specs, 8gb ram, 64gb storage, Used Windows Server 2022 as operating system, Changed the DNS to point towards the Domain Controller, Signed in with Lab\Administrator. Installed Cloud Sync Agent Wizard, Connected the two, but ran into an error at the end when attempting to confirm the Entra Proviioning agent configuration. "Error Message: Connector registration failed: Make sure your computer is able to connect to the Azure Active Directory Application Proxy Service." I followed a troubleshooting guide, Checked if my network was able to reach the proper services, Updated my system window version. Checked if my Dns was corrupted. I eventually stumbled upon the Private network connectors page in Entra, Where i was given the message that "private network is corruntly disabled for your tenant". I downloaded the connector service and configured it, Which in turn fixed my initial problem and allowed me to do a proper sync

11/27
I was going to sync my active directory from my company "Zaidco" to Entra. I decided first to create a new domain address for my company.I purchased zaidco.org from cloudflare. Added the DNS records given by microsoft, and added it as an alternative domain. Next I needed to update the employees I currently had in the system.I accessed Active directory trust and domain and added the domain as an acceptable domain to use by the domain controller. I created a script that would take all actively employeed users. Take their username/the prefix, and add a new suffix being @zaidco.org. I also updated my onboarding script so instead of the default domain given by the domain controller it would give them the new domain instead. I was able to verify that all employees had their domain changed. 

In entra, I configured the security group used for handing out liscences to users, "LIC-M365BusinessPremium" I changed it from assigned to dynamic allowing me to submit a rule that would automatically add users to the group when the rule was true. The rule in this instance being any user that ends with @zaidco.org to be added | I created the new configuratin from AD to Entra, Added my agent on the Virtual machine, I then set up the scope so it would only grab actively employed users. I used the DN "OU=users,OU=Zaidco,DC=lab,DC=local". Once I confirmed it all the users from that DN, Were succesfully synced over and the security group was added automatically.

11/28
Enabled password hash sync, allowing the domain controller and microsoft to sync password changes on either side, Enabled password writeback to allow password resets from microsofts side that will sync using hash sync back to the domain controller. tested it with user "Alex Banana". In this instance the user doesnt know his password, does a password reset, It asks him to authenticate his account using two of various options, User selected App Authentictar code & Personal Email verification code. After that it allowed the userback in, Right after I tested to see if the new password would work when signing into a computer, the test was successful.

Enabled Conditional Access Policies, Specifically require multifactor authentication for select admins & all users. 



