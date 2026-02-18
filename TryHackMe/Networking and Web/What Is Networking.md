
Networking can be basically every connection. Between two people, a connection is a network. 
But in **computing**, networking is the connection between **2 or more technological devices**. 


![[Pasted image 20241106040426.png]]
These are private networks, and these connections were made possible by the internet. 


# Identifying Devices on Network

As you need separate names and appearances for people to make a difference, it is also the same in case of digital devices. These are the **IP** addresses (_IPv4_) and **MAC** addresses (_IPv6_).

## IPv4

IP addresses was given by a technique called **subnetting**, (The public IP is given by your **ISP**, and private is by the **DHCP server**) and they have both a private and public addresses (in case you're communicating world-wide). These are 2-3 digit numbers separated by a `.` and these parts are called **octets**! They look like the following: 
  
|                 |                |                     |
| --------------- | -------------- | ------------------- |
| **Device Name** | **IP Address** | **IP Address Type** |
| DESKTOP-KJE57FD | 192.168.1.77   | Private             |
| DESKTOP-KJE57FD | 86.157.52.21   | Public              |
| CMNatic-PC      | 192.168.1.74   | Private             |
| CMNatic-PC      | 86.157.52.21   | Public              |

## IPv6

A physical identifier for devices on a network is the **MAC** (Media Access Control) address.
![[Pasted image 20241106042610.png]]


However, MAC addresses can be **spoofed**, which is basically the process of a stolen MAC given to our machine, pretending we are the one with a different MAC. It can be helpful if the firewall sets a rule e.g where only the admin can reach the infra, or when this rule blocks our access by our MAC.

A powerful tool for that on linux is called **macchanger**. 

# Ping

Ping is a **tool**, which sends packets using **ICMP** (Internet Control Message Protocol), to determine the connection between devices. It can be used both for public and private IP addresses. 