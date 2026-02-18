#dns 

# Information

DNS (Domain Name System) provides a way to communicate with websites without ip addresses. For example, for tryhackme, we will not have to remember 104.26.10.229, only type tryhackme.com. This makes the ip addresses readable and easier to remember to the websites.
# Domain Hierarchy 

There are 3 types of domains:

1. TLD (Top-Level Domain)

This is the part after the ".". For example, for tryhackme, it is **.com**. It also has 2 types in it:

- gTLD (Generic Top Level Domain)
		Historically, it was meant to tell the purpose of the domain name. For example **.org** for an organisation, **.edu** for education, etc.

- ccTLD (Country Code Top Level Domain)
		As the name hints it, it was used for geographical purposes, For example **.ca** based in Canada and so on.

2. Second-Level Domain

In case of tryhackme, the .com is the TLD, and **tryhackme** is the second-level domain. These are limited up to 63 characters for it and for the tld, and it can also only use a-z, 0-9 and hypheans.

3. Subdomain

It is the part behind the .com and **/** symbol. It can have special characters, but the character length must be 253 or less. 


Here is an example, about how it looks like:
![[Pasted image 20230921021011.png]]


# DNS Record Types

DNS is not just for websides, there are multiple types of DNS record exists. Some of the most commons are

- A record
	These records resolve to IPv4 addresses, for example 104.26.10.229

- AAAA record
	These records resolve to IPv6 addresses, for example 2606:4700:20::681a:be5

- CNAME record
	A record resolves to another domain name, for example shop.tryhackme.com

- MX record
	It resolves to the addresses of the servers that handles the email for the domain. For example, tryhackme would look like alt1.aspmx.l.google.com.
 
 - TXT record
	 These are free text fields where any text-based data can be stored.


# DNS Request

First, it will check if you have already visited the site, and try to find it in cache. If it does not find it, a request to your **Recursive DNS Server** will be made. It is provided by your ISP, but you can also chose your own. It first will look after the internet's root DNS server, which acts like the backbone of the internet. They redirect you to the correct TOP Level Domain Servers.![[f93ecbb21877cd18fda5b54070087c2b.svg]]

The **TLD Server** hold records for where to find authoritative server to answer the DNS request. For example, the name server for tryhackme.com is kip.ns.cloudflare.com. ***Authoritative DNS server*** is the one that is responsible for storing the DNS records for a domain name, and for its updates.  All of these DNS records comes with a TLL (Time To Live) value. the value is a number represented in secounds that the response should be saved for locally, basically stores the data.

# Practical

We can use a program called `nslookup` to scan a website, the usage to it is to write the dns name after the program, for example `nslookup shop.website.thm`
We can also set parameters by the flag --type= and the type. For example, if we want to check the cname, run `nslookup --type=CNAME shop.website.thm`
But we can check the TXT,  A and MX as well. If we want to check the IP for example, we use the --type=A flag

