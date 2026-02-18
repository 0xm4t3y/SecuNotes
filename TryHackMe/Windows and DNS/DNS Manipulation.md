#web 

In my imagination, it looks like you make your own sniffing DNS server, and this server will communicate via the regular one, and with that you can get details of the victim or the attacker (in case of working to a company). 

![[Pasted image 20231114105238.png]]

- **DNS Tunneling** is a tunnel, basically it is a protocol similar to HTTPS trough DNS. 

# Installation

DNS exfiltration and Infiltration with python: `git clone https://github.com/kleosdc/dns-exfil-infil`[](https://github.com/TryCatchHCF/PacketWhisper.git). For tunneling, you can install `iodine` and for packet-capturing, you can download `wireshark`, or `thsark`. If you want to create your custom public DNS server, here is a tutorial for it: [STOK's video](https://www.youtube.com/watch?v=p8wbebEgtDk)

# What is DNS?

At a high level, DNS (Domain Name System) refers to a naming system (which is basically IP addresses and domain names). It is important to know, when a user sends a request, the DNS converts it to an IP address. Then, supplies the requester with the correct IP. It is also notable that the DNS might have been proxied, and it does not converts it instantly to the IP of the original DNS server, so it can possibly block DDos for example. While IP addresses are used to identify the devices, it is essential to understand that the primary function of the DNS and the hierarchy the (translation) traverses. Here is a picture of the hierarchy:

![[Pasted image 20231114111930.png]]

Here are some sources for an easier capability to understand:  
- https://www.cloudflare.com/learning/dns/glossary/dns-root-server/

- https://www.cloudflare.com/learning/dns/glossary/dns-root-server/

- https://www.cloudflare.com/learning/dns/glossary/dns-zone/

- https://www.iana.org/domains/root/servers

- https://www.cloudflare.com/learning/dns/dns-records/

- https://www.cloudflare.com/learning/dns/dns-records/dns-ptr-record/

### Some helpful-to-know facts

- To query a file, we use `nslookup`, and set the parameter via `-q=<file tpye>`, then the name of the server (on windows). E.g `nslookup -type=TXT example.com`. On linux, you can do it via `dig`. This looks after a query for default, so you do not have to give a flag, simply run `dig <domain.example> <record>`. 
- The maximum characters for a DNS text record is 255.
- Address Mapping record (**A record**) is also known as a DNS host recordl this stores a hostanem and its corresponding IPv4. In case of an IPv6 Address recording (**AAAA record**), it stores the hostname and its corresponding IPv6 address.
- **PTR** is the reversed version of the DNS records, and it looks like 192.0.2.255 would be stored under "255.2.0.192.in-addr.arpa". ezt igy most sem ertem kurvara, so if you more interested, here is a kinda good-explaining site: https://www.cloudflare.com/learning/dns/dns-records/dns-ptr-record/. Oh, imma put it to the ones above. To check PTR records on linux, just use the flag `-x` and then the IP. This would look like `dig -x <IP>`

# DNS Exfiltration

DNS exfiltration is a cyber-attack on servers via the DNS, which can be performed even automatically, depending on the proximity to the target devices. If the attacker has physical access to the targeted device, they can do it manually, this called **manualized DNS exfiltration**. Meanwhile in case of an **automated DNS exfiltration**, the attacker would use a malware to conduct the data exfiltration while they are inside the network. 

- It is usually on the **TCP/UDP port 53**.

Data exfiltration trough DNS allows you to transfer a large volume of data from the target. Moreover, it is mostly used as a pathway to gather personal information, such as security numbers, intellectual property and other ID information. It is mostly used by adding strings containing the desired 'loot' to DNS UPD requests, such as in case of an Evil Twin attack. This would then be sent to a rouge DNS server that is logging the requests. In case of a normal DNS traffic, these requests could be lost in the shuffle of many legit ones.  

- Max length of a DNS name is 253.

## Demo

Rn: exfilitrate data to our system to use DNS queries. and ef sensitive information on SecureCorp's network. 

![[Pasted image 20231115091848.png]]

Cap files usually decoded to base64 and to base58. If you decode the packages from both, you should get the plaintext in case your packages are encrypted in this way. 

# DNS Infiltration

This is another method to attack vulnerabilities within a DNS of an organization. The difference between ex- and infiltration is that infiltration defines the process where malicious code is ran to manipulate the DNS server, weather it is manual or automatized. But in case of an automated attack, the attackers connect remotely to the network infrastructure, or manually.  