
,,If you know the enemy and know yourself, your victory wll not stand in doubt."
- Sun Tzu - Art of War

You must know how to defend against different attacks, if you want to avoid firewalls e.g. And you must know how to avoid firewalls, if you try to set one.

# Reconnaissance

Or simply recon, is the definition of information gathering about the target. This should be the first step, when you try to hack something.

## Passive Reconnaissance

In passive recon, you rely on publicly available knowledge, so you don't need to directly engage with the target. 

This includes the following activities, for example:
- Looking up DNS records of a domain from a **Public DNS server**.
- Checking job ads related to the target website
- Reading news about the company
 ![[Pasted image 20241121225501.png]]
 ## Active Reconnaissance

It requires direct engagement with the target, like you check if the locks on the doors and windows, and searching for any entry points.

These includes the following for instance:
- Connecting to the company's server (HTTP, FTP, SMTP or basically anything)
- Calling the company to attempt to gather information (social engineering)
- Entering a company pretending to be a repairman![](https://tryhackme-images.s3.amazonaws.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/cddef8bc0ee2d177a96ea62f680ad28f.png)

# Whois

Whois is a request and response protocol. It listens on **TCP port 43** for requests. 

Some info that it gives are:
- Registrar: which registrar was it registered
- Contact info: name, organization, address, phone etc.
- About when will the site was created, update and will expire 
- Name server: which server to ask for it's domain name

## Breaking Down

- By searching for that, we were redirected to the whois server to get or information. E.g if it redirects us to `whois.namecheap.com`, means that the `namecheap` domain is maintaining the WHOIS records for this domain.
- The registrar is the `namecheap.com` in this case, who handles the information. 
- The registrant is the company or person, who registered the domain
- Domain name servers, that we should query for DNS records

These information can be used for social engineering for instance, or for an attack against the email server of the admin or the DNS servers. 

# Nslookup and Dig

"NameServerLookup" or nslookup can help you to find IP addresses of a specific domain name. There are 3 mainparameters for it: `nslookup **OPTIONS DOMAIN_NAME SERVER**`

- OPTIONS contains the query type. E.g `A` for IPv4 and `AAAA` for IPv6 addresses.
- SERVER is the DNS server you want to query. E.g cloudflare's addresses are `1.1.1.1` and `1.0.0.1` (whois can help you get the name, and you can search for the address). 


Here is a table for the OPTIONS:

| Query type | Result             |
| ---------- | ------------------ |
| A          | IPv4 Addresses     |
| AAAA       | IPv6 Addresses     |
| CNAME      | Canonical Name     |
| MX         | Mail Servers       |
| SOA        | Start of Authority |
| TXT        | TXT Records        |

An example query to get the IPv4 would be(server is optional): 


`nslookup -type=A website.com 1.1.1.1`


By searching for a mail server, this can be an attack layer as well, depending on the version number, and the host.


For more **advanced** DNS query results, you can also use `dig`, the "Domain Information Groper".  It's syntax is a bit different: `dig **@SERVER DOMAIN_NAME TYPE**`


An example query for IPv4 would be(server is optional): 


`dig @1.1.1.1 website.com A`



Here is an example, of why should you try both:
![[Pasted image 20241122000442.png]]
Here I just screwed up the nslookup command, and dig was more simple, lol

# DNSDumpster

Tools like nslookup and dig cannot find subdomains on their own. You would have to specify it manually. 
E.g if you **dig website.com**, it won't give back the records of `wiki.website.com`. 
But how can you get subdomains? Simply brute-force them? 
Here comes DNSDumpster to the place! It will gather all of the subdomains that has DNS records! (Sounds crazy, right?)

The URL would be: https://dnsdumpster.com/

It's a lot more simpler, so I won't provide much details: just go and check it!
![[Pasted image 20241122122936.png]]

The only problem is, the results are **limited** for free users to 50 results :c
May not the best idea to rely on for an attack


# Shodan.io

Shodan can help you gather information about the victim's network, **without actively connecting to it** (passive recon bitch). 
It tries to connect to every device it can reach, to build a search engine for the information connected to each other. You can then search after them directly in the Shodan's database.
Basically puts every information to one place. Shodan is amazing for real!

It can gather for instance: 
- IP addresses
- hosting company's name
- geographic location
- server type and version
- common ports we can try to find on our attack

You can also look up for IP addresses (which you have obtained from DNS lookups)

