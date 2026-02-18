
# Networking

## Common Ports and Protocols

**TCP:**
- FTP (21)
- SSH (22)
- Telnet (23)
- SMTP (25)
- DNS (53)
- HTTP (80) / HTTPS (443)
- POP3 (110)
- SMB (139 + 445)
- IMAP (143)

**UDP:**
- DNS (53)
- DHCP (67, 68)
- TFTP (69)
- SNMP (161)


## IP Adresses
### IPv4
When it's converted to binary, it looks like the following

``` IP
128 64 32 16 8 4 2 1
  0  0  0  0 0 1 1 1 == 7 (4+2+1)
  1  1  1  1 1 1 1 1 == 255 
```


_Private_ IP addresses: 

starts with `192` or `10`, that can only be used locally.  
They have have **NAT**-ted to have a public IP address    

### IPv6

Anything that uses a network interface, will have a MAC address. 
By the first 3 pairs can be used to identify what's using that IP address.

**Layer 2**, related to switching 

## Subnetting

 ![[Pasted image 20250403201352.png]]
This is a SUB-NET address, and it builds in the same logic as the IPv4. ones and zeros. 

Basically a SUB-NET determines how many devices can connect to a network. The higher the SUB-NET mask's value, the less it can handle
![[Pasted image 20250403202147.png]]
Based on this logic, this SUB-NET can manage 256 hosts, because of the 0-s at the end. 


If the **Z** value would also be a **0**, then the value would rise up, and instead of _/24_, it would be _/23_!
![[Pasted image 20250403202333.png]]
