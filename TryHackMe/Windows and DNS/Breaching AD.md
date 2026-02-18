#windows 

# Introduction

I would recommend to check the notes about the Windows AD, and check out what is NTLM. Also here is an image: ![[Pasted image 20231015224946.png]]

## Brute Force Attacks

Instead of passwords which attack can be detected, we would use a few passwords to the valid users. This attack is called **password spraying attack**

``` text
valid credentials found via:
hollie.powell:Changeme123
heather.smith
gordon.stevens
georgia.edwards
```

# LDAP

Authentication protocol, stands for Lightweight Directory Access Protocol. It directly verifies the users credentials. The process looks like 

![[Pasted image 20231016001011.png]]

These credentials are often stored in plain text in the configuration files. 

## LDAP Pass-Back Attack

The idea behind its hacking looks like we want to catch the connection which was sent by the user to the Printer (In our case), and manipulate it to connect to our server's domain controller, so we can get the decoded version of the credentials as well. The method when we catch the connection and gather it called **Man in The Middle Attack** (MiTM). First, we catch the connection via netcat, and try to send it to our DC. 

### Hosting a rouge LDAP Server

We have to install the packages `slapd` and `slapd-utils`, then we enable the slapd service. On debian-based machines, we would reconfigure it via the the command `sudo dpkg-reconfigure -p low slapd`, and press no, so it will not use the default configuration. Then, you can set the DNS domain name, which would be the domain of our target (za.tryhackme.com in our case). Set a random password for it, then refuse when it asks to the database be removed when slapd is purged, and allow to move the old database. If we want to make the server vulnerable, we should set a specific file called `olcSaslSecProps.ldif`, and we should write the following for it: ```
``` text
shell-session
#olcSaslSecProps.ldif
dn: cn=config
replace: olcSaslSecProps
olcSaslSecProps: noanonymous,minssf=0,passcred
```
Then, we want to use ldif file to patch the server via `sudo ldapmodify -Y EXTERNAL -H ldapi:// -f ./olcSaslSecProps.ldif && sudo service slapd restart`. After that, we can log with 