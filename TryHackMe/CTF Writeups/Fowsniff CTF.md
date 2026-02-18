# Enumeration

On http 80's server:

========================================================

`/.htpasswd            (Status: 403) [Size: 296]`
`/.htaccess            (Status: 403) [Size: 296]
`/assets               (Status: 301) [Size: 
`313] [--> http://10.10.134.95/assets/]
`/images               (Status: 301)[Size: 313][--> http://10.10.134.95/images/]
`/robots.txt           (Status: 200) [Size: 26]`

========================================================

And nmap results:

========================================================


```22/tcp  open  ssh     syn-ack OpenSSH 7.2p2 Ubuntu 4ubuntu2.4 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   2048 90:35:66:f4:c6:d2:95:12:1b:e8:cd:de:aa:4e:03:23 (RSA)
| ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCsEu5DAulaUX38ePQyI/MzevdyvWR3AXyrddVqbu9exD/jVVKZopquTfkbNwS5ZkADUvgg>
|   256 53:9d:23:67:34:cf:0a:d5:5a:9a:11:74:bd:fd:de:71 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBPowlRdlwndVdJLnQjxm5YLEUTZZfjfZO7TC>
|   256 a2:8f:db:ae:9e:3d:c9:e6:a9:ca:03:b1:d7:1b:66:83 (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHU5PslBhG8yY6H4dpum8qgwUn6wE3Yrojnu4I5q0eTd
80/tcp  open  http    syn-ack Apache httpd 2.4.18 ((Ubuntu))
|_http-title: Fowsniff Corp - Delivering Solutions
| http-methods:
|_  Supported Methods: GET HEAD POST OPTIONS
| http-robots.txt: 1 disallowed entry
|_/
|_http-server-header: Apache/2.4.18 (Ubuntu)
110/tcp open  pop3    syn-ack Dovecot pop3d
|_pop3-capabilities: SASL(PLAIN) USER AUTH-RESP-CODE RESP-CODES TOP UIDL CAPA PIPELINING
143/tcp open  imap    syn-ack Dovecot imapd
|_imap-capabilities: SASL-IR more AUTH=PLAINA0001 ENABLE post-login Pre-login capabilities listed OK LOGIN-REFERRALS LITERAL+ have IDLE ID IMAP4rev1
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

`#Seems like there is an rce vulnerability for this version of apache.`

![[Pasted image 20240224230345.png]]

