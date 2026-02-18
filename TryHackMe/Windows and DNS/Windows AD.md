#windows
# Information

stands for active directory, it is the backbone of the corporate world. basically a domain controller, which allows you to manage computers and users (groups, permissions etc.) in case you manages a company, which has many employees. this allow users to log in with their credentials from different computers without having their password set to every machine

- **Centralised identity management:** All users across the network can be configured from Active Directory with minimum effort.

- **Managing security policies:** You can configure security policies directly from Active Directory and apply them to users and computers across the network as needed.

default security groups: https://docs.microsoft.com/en-us/windows/security/identity-protection/access-control/active-directory-security-groups

OUs: **o**rganizational **u**nits are like groups, these separates the privilages from an IT assistant or a sales assistant. like manages permissions and computers so that a sales assistant cannot modify groups and vice-versa, and cannot have access to each others pc. OUs are different from security groups, because OUs can modify policies (manages who can do what, basically a template or a law system), meanwhile the security groups are just for some specified folders. groups are exists in OUs. if we want to delete a OU, we have to select **View -> Advanced Features** and only then will be able to modify them. it is also recommended not-to leave the computer names in their group, and separate them into OUs, so default users also will not be able to see them.

GPO: group policy objects are settings for OU-s. can be opened in the **Group Policy Management**.  

To change the minimum password length, go to `Computer Configurations -> Policies -> Windows Setting -> Security Settings -> Account Policies -> Password Policy` and change the required policy value:
![[Pasted image 20230922032652.png]]

GPOs have network share access called `SYSVOL`. which is stored in the DC. Its file is stored in `C:\Windows\SYSVOL\sysvol\`. 

If you want to force a computer to sync its GPO immediately, run `gpupdate /force` in pws. 

Mainly we do not want to give access for regular users permission to access the Control Panel and PC settings, and we can get from them by enabling the following rule: 
![[Pasted image 20230922050418.png]]

Credentials are stored in the Domain Controllers, and it separates users by 2 ways:
- **Kerberos:** Used by any recent version of Windows. This is the default protocol in any recent domain.
- **NetNTLM:** Legacy authentication protocol kept for compatibility purposes.

# Kerberos Authentication

This is the default auth. protocol for the latest Windows AD-s. Users will use tickets to auth. and it presents them.   

## Authentication Progress

1. Process
The user sends their username and a timestamp, encrypted using a key from their password to the **Key Distribution Center** (KDC). By the password, it generates a key file called **Ticket Granting Ticket** (TGT), which alllows the user to request tickets to access to the servers. You need a ticker to get more tickets, which allows the users to request a ticket without sharing their credentials,. TGT is encrypted using the **krbtg** accounts password hash. The encrypted TGC includes a copy of the seesion key so the KDC does not need to store the session. Here is an easier example below
![[Pasted image 20230924151455.png]]


1. Process

If users want to connect databases for example, use their TGT to ask the TGS if they have permission to it. Just like in the process 1, they send their username and timestamp encrypted using session key with the TGT and a **Service Principal Name (SPN)**, which shows the server and service name we requested. KDC will send us back a **Service Session key**, which the user needs to authenticate. The TGS is encrypted via the key **Service Owner Hash**, which is the hash of the machine account that runs under. The TGS like before, contains a copy of the Service Session Key, so that the Service Owncer can acess it by decrypting the TGS.

2. Process
The TGS can then be sent to the desired service to authenticate and establish a connection. The service will use its configured account's password hash to decrypt the TGS and validate the Service Session Key.
![[Pasted image 20230924231420.png]]

3. Process
The TGS then can be sent and establish a connection. The service hash will be decrypted via the Service Session Key of the TGS
![[Pasted image 20230924232042.png]]


# NetNTLM Authentication

It works using a challange-response mechanism. ![[Pasted image 20230924232211.png]]

1. The client sends auth. request to the server
2. The server gnerates a number nd sends it as a challenge to the client
3. The NTLM hash and the challenge will be combinef, so the server can res.
4. The server forwards the response to the Domain Controller for verification
5. The DC recalculate the response and compares to the original sent by the client. It they match, the client is auth-ed
6. The server shows the auth results


The password or hash of a user is never going trough the network for secu. Also note that the described process applies when using a domain account. If a local account is used, the server can verify the response to the challenge itself without requiring interaction with the domain controller since it has the password hash stored locally on its SAM.

# Trees

A few groups are separated via community groups. If you are ath the `thm.local` and you are hungarian, your group will be `hu.thm.local` and not `uk.thm.local`.

# Forests

If we were talking about regions, they have other 'groups' as well. For example: ![[Pasted image 20230924233329.png]]

# Trust Relationships

If 2 domains from 2 different trees want to connect, the can, but only if they are each others group. For example, uk.thm.local can acess the domain eu.mht.local.

1. One Trust Authentications
If the Domain AAA trusts Domain BBB, they can be connected
![[Pasted image 20230924233849.png]]

This one-way trust relationship of the places are simply  connects to each other. 

2. Two-way Trust Relationships
By default, joining several domains under a tree will form a two-way trust rel. ship. Once a trust relationship is established, you have the chance to authorise users across different domains, but it's up to you what is actually authorised or not.