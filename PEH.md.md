# Practical Ethical Hacking - The Complete Course
## Before We Begin
### Special Thanks & Credits
Before we begin the course, we would like to give a shout out to all those involved with helping out on this course. Those individuals include:Alek- Creating "Academy", "Dev", and "Black Pearl" Capstone machines and a Discord Admin.Dean- Former support staff now crushing it in the big leagues.Dewalt- The one man Army of a five star support team.Dwight- Discord Admin and awesome hacker.Grimmie- Creation of SumRecon, lover of cookies, and a Discord Admin.Joe Helle- Creating the "Blue" Capstone machine and the PNPT foothold. The OG support staff and a Discord Admin.Lian- The OG Discord Admin with French Bulldogs I'd like to steal.Rumham- Discord Admin, lover of rum and hams, and overall great guy.
### PNPT Certification Path Progression
Many students take this course to obtain thePractical Network Penetration Tester (PNPT)certification. If you are one of those students, please read on. If not, you can safely move on to the course introduction!The PNPT certification exam is a one-of-a-kind ethical hacking certification exam that assesses a student’s ability to perform an external and internal network penetration test at a professional level. Students will havefive (5) full daysto complete the assessment and an additionaltwo (2) daysto write a professional report.In order to receive the certification, a student must:Perform Open-Source Intelligence (OSINT) to gather intel on how to properly attack the networkLeverage their Active Directory exploitation skillsets to perform A/V and egress bypassing, lateral and vertical network movements, and ultimately compromise the exam Domain ControllerProvide a detailed, professionally written reportPerform a live 15-minute report debrief in front of our assessors, comprised of all senior penetration testersIt is highly recommended that you complete the following courses in order before attempting the exam:Practical Ethical Hacking (this course)Open Source Intelligence (OSINT) FundamentalsExternal Pentest PlaybookOptional courses, which may add value, include:Linux Privilege Escalation for BeginnersWindows Privilege Escalation for BeginnersBest of luck on your exam journey. We hope to see you certified soon!
## Introduction
### Course Introduction
Resources for this video:TCM Security Website -https://tcm-sec.com/The Cyber Mentor Website -https://www.thecybermentor.com/The Cyber Mentor Twitter -https://twitter.com/thecybermentorThe Cyber Mentor Twitch -https://twitch.tv/thecybermentorMy LinkedIn: -https://linkedin.com/in/heathadams
### Course Discord (Important)
Resources for this video:Course Discord -https://discord.gg/tcm
### A Day in the Life of an Ethical Hacker
There isn't a description
## Notekeeping
### Effective Notekeeping
Resources for this video:Notetaking Apps Ranked (per Alex Olsen):https://www.youtube.com/watch?v=KpX7v5Ym3wgNotion:https://www.notion.so/productJoplin:https://joplinapp.org/GitBook:https://www.gitbook.com/Obsidian:https://obsidian.md/CheryTree:https://www.giuspen.com/cherrytree/OneNote:https://products.office.com/en-us/onenote/digital-note-taking-app?rtc=1
### Screenshots for the Win
Resources for this video:GreenShot:https://getgreenshot.org/downloads/FlameShot:https://github.com/lupoDharkael/flameshot
## Networking Refresher
### Introduction
There isn't a description
### IP Addresses
IPv4 (Internet Protocol version 4) and IPv6 (Internet Protocol version 6) are two versions of the Internet Protocol, which is the underlying protocol that enables communication on the internet. They are used to identify and locate devices on a network.IPv4 addresses are 32-bit numerical addresses represented in a dotted-decimal format, such as "192.168.0.1". Each section, or octet, of the address consists of 8 bits and can range from 0 to 255. This allows for a total of approximately 4.3 billion unique addresses. However, due to the rapid growth of the internet, the number of available IPv4 addresses has become limited, leading to the development of IPv6.IPv6 addresses are 128-bit addresses represented in a hexadecimal format, such as "2001:0db8:85a3:0000:0000:8a2e:0370:7334". The longer address length of IPv6 allows for a significantly larger number of unique addresses, approximately 3.4×10^38. IPv6 addresses are divided into eight groups of four hexadecimal digits, separated by colons. Leading zeros within a group can be omitted, and consecutive groups of zeros can be represented by a double colon (::) to simplify the address.The transition from IPv4 to IPv6 is necessary due to the depletion of available IPv4 addresses. IPv6 provides a solution to the address shortage while also introducing improvements in security, auto-configuration, and other features. However, IPv4 and IPv6 are not directly compatible, so various mechanisms and transition technologies exist to enable communication between the two protocols.In summary, IPv4 and IPv6 are versions of the Internet Protocol that provide unique addresses to devices on a network. IPv4 addresses are 32-bit, while IPv6 addresses are 128-bit. IPv6 offers a larger address space and additional features compared to IPv4.
### MAC Addresses
A MAC (Media Access Control) address is a unique identifier assigned to network interface controllers (NICs) of network devices. It is a hardware address that is permanently assigned by the manufacturer and is stored in the device's firmware or read-only memory (ROM). MAC addresses are used at the data link layer of the OSI model to ensure that data is delivered to the correct device within a local network.MAC addresses are typically 48 bits in length and are expressed as a sequence of six pairs of hexadecimal digits separated by colons or hyphens. For example, a MAC address may look like "00:1A:2B:3C:4D:5E". The first three pairs of digits identify the manufacturer of the network interface card, while the last three pairs provide a unique identifier for the specific device.MAC addresses play a crucial role in Ethernet networks, as they allow devices to communicate with each other within a local area network (LAN). When data is sent from one device to another on the same network, it is encapsulated within Ethernet frames that contain the source and destination MAC addresses. Routers and switches use these MAC addresses to forward the data to the appropriate destination.It's important to note that MAC addresses are specific to the local network and do not have global uniqueness like IP addresses. They are only relevant within the scope of the local network segment. When data needs to be transmitted beyond the local network, it is encapsulated in network packets that contain source and destination IP addresses.In summary, a MAC address is a unique identifier assigned to the network interface controller of a device. It is used at the data link layer to facilitate communication within a local network. MAC addresses are hardware-based, manufacturer-specific, and differ from IP addresses, which are used for network communication on a larger scale.
### TCP, UDP, and the Three-Way Handshake
TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two commonly used transport layer protocols in computer networks.TCP is a connection-oriented protocol that provides reliable, ordered, and error-checked delivery of data packets over an IP network. It guarantees that data sent from one device is received correctly by the destination device. TCP achieves this reliability through mechanisms like acknowledgement, retransmission, and flow control. It breaks data into smaller packets, assigns sequence numbers to them, and ensures they are reassembled correctly at the receiving end. TCP is widely used for applications that require guaranteed delivery, such as web browsing, email, file transfer, and remote login.UDP, on the other hand, is a connectionless protocol that does not provide the same level of reliability as TCP. It is simpler and more lightweight, making it suitable for applications that can tolerate some data loss or delay. UDP does not establish a connection or guarantee delivery of packets. It simply sends data packets from one device to another without waiting for acknowledgements or retransmissions. UDP is commonly used for real-time applications like streaming media, online gaming, DNS (Domain Name System), and VoIP (Voice over IP).The three-way handshake is a process used by TCP to establish a connection between two devices. It is a sequence of three steps that takes place before data transmission can begin. Here's how the three-way handshake works:SYN (Synchronize): The initiating device (often referred to as the client) sends a TCP packet with the SYN flag set to the destination device (often referred to as the server). This packet indicates the desire to establish a connection and includes an initial sequence number.SYN-ACK (Synchronize-Acknowledge): Upon receiving the SYN packet, the destination device responds with a TCP packet that has both the SYN and ACK (acknowledge) flags set. This packet acknowledges the receipt of the initial SYN packet and also includes its own initial sequence number.ACK (Acknowledge): Finally, the initiating device acknowledges the SYN-ACK packet by sending an ACK packet back to the destination. This packet confirms the establishment of the connection and typically contains an incremented sequence number.Once the three-way handshake is complete, the connection is established, and both devices are ready to exchange data. The sequence numbers exchanged during the handshake are used to ensure that data is transmitted and received in the correct order.In summary, TCP is a reliable, connection-oriented protocol that guarantees delivery of data, while UDP is a simpler, connectionless protocol that does not provide the same level of reliability. The three-way handshake is a process used by TCP to establish a connection between devices, involving the exchange of SYN, SYN-ACK, and ACK packets.
### Common Ports and Protocols
Here are some commonly used ports and the protocols associated with them in computer networking:FTP (File Transfer Protocol): Port 21 (TCP)SSH (Secure Shell): Port 22 (TCP)Telnet: Port 23 (TCP)SMTP (Simple Mail Transfer Protocol): Port 25 (TCP)DNS (Domain Name System): Port 53 (TCP and UDP)HTTP (Hypertext Transfer Protocol): Port 80 (TCP)HTTPS (Hypertext Transfer Protocol Secure): Port 443 (TCP)DHCP (Dynamic Host Configuration Protocol): Port 67 (UDP) and Port 68 (UDP)POP3 (Post Office Protocol version 3): Port 110 (TCP)IMAP (Internet Message Access Protocol): Port 143 (TCP)SNMP (Simple Network Management Protocol): Port 161 (UDP)RDP (Remote Desktop Protocol): Port 3389 (TCP)NTP (Network Time Protocol): Port 123 (UDP)SMB (Server Message Block): Port 445 (TCP)FTPS (FTP over SSL/TLS): Port 990 (TCP)TFTP (Trivial File Transfer Protocol): Port 69 (UDP)LDAP (Lightweight Directory Access Protocol): Port 389 (TCP and UDP)MySQL: Port 3306 (TCP)RDP (Remote Desktop Protocol): Port 3389 (TCP)Please note that some protocols use both TCP and UDP, depending on the specific functionality and requirements. Additionally, these port assignments are not exhaustive, and other applications and services may use different ports as well.
### The OSI Model
The OSI (Open Systems Interconnection) model is a conceptual framework that standardizes the functions of a communication system into seven distinct layers. Each layer has specific responsibilities and interacts with the layers above and below it. The OSI model provides a structured approach to understanding and designing network protocols and communication systems. Here's a brief overview of each layer:Physical Layer: The physical layer is responsible for the transmission and reception of raw unstructured data bits over a physical medium. It defines the electrical, mechanical, and functional characteristics of the physical interface between devices.Data Link Layer: The data link layer handles the reliable transmission of data frames between directly connected nodes over a physical link. It provides error detection and correction, flow control, and handles access to the physical medium. Ethernet, Wi-Fi, and PPP (Point-to-Point Protocol) are examples of data link layer protocols.Network Layer: The network layer enables the routing of data packets across different networks. It deals with logical addressing and determines the best path for data delivery based on network conditions and routing protocols. The IP (Internet Protocol) is a key network layer protocol.Transport Layer: The transport layer ensures the reliable and orderly delivery of data between end systems. It breaks data into smaller segments, manages end-to-end communication, and provides error recovery, flow control, and congestion control. TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) operate at this layer.Session Layer: The session layer establishes, manages, and terminates communication sessions between applications. It provides synchronization and dialog control mechanisms to enable seamless communication between devices. This layer also handles session checkpointing and recovery.Presentation Layer: The presentation layer is responsible for data representation, encryption, compression, and formatting. It ensures that data sent by the application layer of one system is understandable by the application layer of another system. This layer deals with data syntax and semantics.Application Layer: The application layer is the closest layer to the end-user and provides services directly to user applications. It includes protocols for various application-level services such as file transfer, email, web browsing, and remote access. Examples of protocols at this layer include HTTP, SMTP, FTP, and DNS.The key idea behind the OSI model is to separate the complex task of network communication into manageable layers, with each layer focused on specific functions. This modular approach facilitates interoperability, ease of implementation, and troubleshooting in network systems.It's important to note that the OSI model is a conceptual model and does not necessarily reflect the exact implementation of all networking systems, which often use a hybrid of various layers and protocols. However, the OSI model remains a useful reference for understanding network communication and protocols.
### Subnetting Part 1
Resources for this video:Seven Second Subnetting:https://www.youtube.com/watch?v=ZxAwQB8TZsMSubnet Guide:https://drive.google.com/file/d/1ETKH31-E7G-7ntEOlWGZcDZWuukmeHFe/view
### Subnetting Part 2
There isn't a description
## Setting Up Our Lab
### Installing VMWare / VirtualBox
Resources for this video:VMware:https://www.vmware.com/products/workstation-player/workstation-player-evaluation.htmlVirtualBox:https://www.virtualbox.org/wiki/Downloads
### Configuring VirtualBox
There isn't a description
### Installing Kali Linux
Resources for this video:Download Kali -https://www.kali.org/get-kali/#kali-virtual-machinesDownload 7zip -https://www.7-zip.org/download.html
## Help! Linux and Python Are Missing!
### Read Me
Hello future hackers! If you were on the Linux or Python sections of the course and have noticed they have disappeared, do not fret.As part of our free tier launch, we have removed these sections due to redundancy. Should you wish to go over Linux, you can find that coursehere. You can find the Python coursehere.Happy hacking!
## The Ethical Hacker Methodology
### The Five Stages of Ethical Hacking
Ethical hacking, also known as penetration testing or white-hat hacking, follows a structured approach to identify and address vulnerabilities in computer systems and networks. The ethical hacking process typically involves the following five stages:Reconnaissance:The reconnaissance stage involves gathering information about the target system or network. It includes passive information gathering techniques such as searching publicly available information, browsing websites, and examining DNS records. The goal is to collect as much information as possible to understand the target and identify potential entry points.Scanning:In the scanning stage, the ethical hacker actively probes the target system or network to discover open ports, services, and vulnerabilities. Various tools and techniques are employed, such as port scanning, network mapping, and vulnerability scanning. This stage helps identify potential weaknesses that can be exploited.Gaining Access:In this stage, the ethical hacker attempts to gain unauthorized access to the target system or network. The focus is on exploiting vulnerabilities discovered during the scanning stage. Techniques such as password cracking, social engineering, and exploiting software vulnerabilities may be employed to gain access to the target system.Maintaining Access:Once access is gained, the ethical hacker aims to maintain access to the compromised system or network. This stage involves bypassing security mechanisms, setting up backdoors or remote access tools, and establishing persistent access. The objective is to mimic the actions of a real attacker and assess the potential impact of a successful compromise.Covering Tracks:In the final stage, the ethical hacker removes any traces of their activities from the target system or network. This includes deleting logs, modifying or removing files, and restoring the system to its original state. The goal is to ensure that the ethical hacking activity remains undetected, leaving no evidence of the penetration testing activity behind.It's important to note that ethical hacking should always be performed with proper authorization and within the bounds of the law. Ethical hackers are responsible for following strict ethical guidelines, maintaining confidentiality, and obtaining necessary permissions from the system or network owners before conducting any penetration testing activities.
## Information Gathering (Reconnaissance)
### Passive Reconnaissance Overview
There isn't a description
### Identifying Our Target
There isn't a description
### Discovering Email Addresses
There isn't a description
### Gathering Breached Credentials with Breach-Parse
There isn't a description
### Hunting Breached Credentials with DeHashed
There isn't a description
### Hunting Subdomains Part 1
There isn't a description
### Hunting Subdomains Part 2
There isn't a description
### Identifying Website Technologies
There isn't a description
### Information Gathering with Burp Suite
There isn't a description
### Google Fu
There isn't a description
### Utilizing Social Media
There isn't a description
### Additional Learning (OSINT Fundamentals)
There isn't a description
## Scanning & Enumeration
### Installing Kioptrix
Kioptrix Download -https://tcm-sec.com/kioptrix
### Scanning with Nmap
Frequently Asked Questions:Question: I cannot discover the Kioptrix machine with netdiscover on VirtualBox/Mac. How do I resolve?Resolution:1. Set the network settings to "NatNetworking" for both Kali and Kioptrix VMs2. Enable promiscuous mode for both VMs in the Network Settings in VirtualBox3. Reboot both machines4. Additionally, let netdiscover run for a few minutes after it says finished. It will continue to passively scan for hosts and may take a minute or two to find the host5. If the above did not work, please join our course Discord at https://discord.gg/tcm and ask for assistance in the #course-chat-peh channel
### Enumerating HTTP and HTTPS Part 1
There isn't a description
### Enumerating HTTP and HTTPS Part 2
There isn't a description
### Enumerating SMB
Question: My enum4linux and/or smbclient are not working. I am receiving "Protocol negotiation failed: NT\_STATUS\_IO\_TIMEOUT". How do I resolve?Resolution:On Kali, edit /etc/samba/smb.confAdd the following under global:client min protocol = COREclient max protocol = SMB3
### Enumerating SSH
There isn't a description
### Researching Potential Vulnerabilities
There isn't a description
### Our Notes So Far
There isn't a description
## Vulnerability Scanning with Nessus
### Scanning with Nessus Part 1
There isn't a description
### Scanning with Nessus Part 2
There isn't a description
## Exploitation Basics
### Reverse Shells vs Bind Shells
There isn't a description
### Staged vs Non-Staged Payloads
There isn't a description
### Gaining Root with Metasploit
There isn't a description
### Manual Exploitation
There isn't a description
### Brute Force Attacks
There isn't a description
### Credential Stuffing and Password Spraying
There isn't a description
### Our Notes, Revisited
There isn't a description
## New Capstone
### Introduction
Resources:Capstone VMsOld Capstone VideosWindows Privilege Escalation for BeginnersLinux Privilege Escalation for Beginners
### Set Up - Blue
There isn't a description
### Walkthrough - Blue
There isn't a description
### Set Up - Academy
There isn't a description
### Walkthrough - Academy
There isn't a description
### Walkthrough - Dev
There isn't a description
### Walkthrough - Butler
There isn't a description
### Walkthrough - Blackpearl
There isn't a description
## Active Directory Overview
### Active Directory Overview
There isn't a description
### Physical Active Directory Components
There isn't a description
### Logical Active Directory Components
There isn't a description
## Active Directory Lab Build
### Lab Overview and Requirements
There isn't a description
### Lab Build - (Cloud Alternative)
Ethical Hacking Lessons — Building Free Active Directory Lab in Azure -https://kamran-bilgrami.medium.com/ethical-hacking-lessons-building-free-active-directory-lab-in-azure-6c67a7eddd7f
### Downloading Necessary ISOs
Resources:https://www.microsoft.com/en-us/evalcenter
### Setting Up the Domain Controller
There isn't a description
### Setting Up the User Machines
There isn't a description
### Setting Up Users, Groups, and Policies
There isn't a description
### Joining Our Machines to the Domain
There isn't a description
## Attacking Active Directory: Initial Attack Vectors
### Introduction
There isn't a description
### LLMNR Poisoning Overview
There isn't a description
### Capturing Hashes with Responder
There isn't a description
### Cracking Our Captured Hashes
There isn't a description
### LLMNR Poisoning Mitigation
There isn't a description
### SMB Relay Attacks Overview
There isn't a description
### SMB Relay Attacks Lab
There isn't a description
### SMB Relay Attack Defenses
There isn't a description
### Gaining Shell Access
There isn't a description
### IPv6 Attacks Overview
There isn't a description
### IPv6 DNS Takeover via mitm6
There isn't a description
### IPv6 Attack Defenses
There isn't a description
### Passback Attacks
A Pen Tester’s Guide to Printer Hacking -https://www.mindpointgroup.com/blog/how-to-hack-through-a-pass-back-attack/
### Initial Internal Attack Strategy
There isn't a description
## Attacking Active Directory: Post-Compromise Enumeration
### Introduction
There isn't a description
### Domain Enumeration with ldapdomaindump
There isn't a description
### Domain Enumeration with Bloodhound
There isn't a description
### Domain Enumeration with Plumhound
There isn't a description
### Domain Enumeration with PingCastle
There isn't a description
## Attacking Active Directory: Post-Compromise Attacks
### Introduction
There isn't a description
### Pass Attacks Overview
There isn't a description
### Pass Attacks
There isn't a description
### Dumping and Cracking Hashes
There isn't a description
### Pass Attack Mitigations
There isn't a description
### Kerberoasting Overview
There isn't a description
### Kerberoasting Walkthrough
There isn't a description
### Kerberoasting Mitigation
There isn't a description
### Token Impersonation Overview
There isn't a description
### Token Impersonation Walkthrough
There isn't a description
### Token Impersonation Mitigation
There isn't a description
### LNK File Attacks
Additional resources for forced authentication:https://www.ired.team/offensive-security/initial-access/t1187-forced-authentication#execution-via-.rtf
### GPP / cPassword Attacks and Mitigations
There isn't a description
### Mimikatz Overview
There isn't a description
### Credential Dumping with Mimikatz
There isn't a description
### Post-Compromise Attack Strategy
There isn't a description
## We've Compromised the Domain - Now What?
### Post-Domain Compromise Attack Strategy
There isn't a description
### Dumping the NTDS.dit
There isn't a description
### Golden Ticket Attacks Overview
There isn't a description
### Golden Ticket Attacks
There isn't a description
## Additional Active Directory Attacks
### Section Overview
There isn't a description
### Abusing ZeroLogon
What is ZeroLogon? -https://www.trendmicro.com/en\_us/what-is/zerologon.htmldirkjanm CVE-2020-1472 -https://github.com/dirkjanm/CVE-2020-1472SecuraBV ZeroLogon Checker -https://github.com/SecuraBV/CVE-2020-1472
### PrintNightmare (CVE-2021-1675) Walkthrough
cube0x0 RCE -https://github.com/cube0x0/CVE-2021-1675calebstewart LPE -https://github.com/calebstewart/CVE-2021-1675
## Active Directory Case Studies
### AD Case Study #1
Resources:https://tcm-sec.com/pentest-tales-001-you-spent-how-much-on-security/
### AD Case Study #2
Resources:https://tcm-sec.com/pentest-tales-002-digging-deep
### AD Case Study #3
There isn't a description
## Post Exploitation
### Introduction
There isn't a description
### File Transfers Review
There isn't a description
### Maintaining Access Overview
There isn't a description
### Pivoting Overview
There isn't a description
### Pivoting Walkthrough
There isn't a description
### Cleaning Up
There isn't a description
## Web Application Enumeration, Revisited
### Introduction
There isn't a description
### Installing Go
There isn't a description
### Finding Subdomains with Assetfinder
There isn't a description
### Finding Subdomains with Amass
There isn't a description
### Finding Alive Domains with Httprobe
There isn't a description
### Screenshotting Websites with GoWitness
GoWitness -https://github.com/sensepost/gowitness
### Automating the Enumeration Process
Resources for this video:sumrecon:https://github.com/thatonetester/sumreconTCM's modified script -https://pastebin.com/MhE6zXVt
### Additional Resources
The Bug Hunter's Methodology -https://www.youtube.com/watch?v=uKWu6yhnhbQNahamsec Recon Playlist -https://www.youtube.com/watch?v=MIujSpuDtFY&list=PLKAaMVNxvLmAkqBkzFaOxqs3L66z2n8LA
## Find & Exploit Common Web Vulnerabilities
### Introduction
There isn't a description
### Lab Setup (full text instructions included in course notes)
Lab setup:sudo apt updatesudo apt upgradesudo apt install docker.iosudo apt install docker-composeRESTART YOUR VMCopy the labs to a directory in your system, then open a terminal to that directorytar -xf peh-web-labs.tar.gzcd labssudo docker-compose up(Keep reading! There is one more thing to do after the lab is built!)The first time it runs, it will need to download some things, it may take a while depending on your connection. Next time you run it though, it will be much faster.Once you see the databses are 'ready for connections' the containers should be ready to go.The final step is to set some permissions for the webserver, this is needed for the file upload labs and the capstone challenge../set-permissions.shBrowse tohttp://localhostThe first time you load the lab the database will need to be initialized, just follow the instructions in the red box by clicking the link, then coming back to the homepage.Enjoy your labs!
### SQL Injection - Introduction
There isn't a description
### SQL Injection - UNION
There isn't a description
### SQL Injection - Blind Part 1
There isn't a description
### SQL Injection - Blind Part 2
There isn't a description
### SQL Injection - Challenge Waklthrough
There isn't a description
### XSS - Introduction
There isn't a description
### XSS - DOM Lab
There isn't a description
### XSS - Stored Lab
There isn't a description
### XSS - Challenge Walkthrough
There isn't a description
### Command Injection - Introduction
There isn't a description
### Command Injection - Basics
There isn't a description
### Command Injection - Blind / Out-of-Band
There isn't a description
### Command Injection - Challenge Walkthrough
There isn't a description
### Insecure File Upload - Introduction
There isn't a description
### Insecure File Upload - Basic Bypass
There isn't a description
### Insecure File Upload - Magic Bytes
There isn't a description
### Insecure File Upload - Challenge Walkthrough
There isn't a description
### Attacking Authentication - Intro
There isn't a description
### Attacking Authentication - Brute Force
There isn't a description
### Attacking Authentication - MFA
There isn't a description
### Attacking Authentication - Challenge Walkthrough
There isn't a description
### XXE - External Entities Injection
There isn't a description
### IDOR - Insecure Direct Object Reference
There isn't a description
### Capstone - Introduction
There isn't a description
### Capstone - Solution
There isn't a description
## Wireless Penetration Testing
### 001_Wireless_Penetration_Testing_Overview
There isn't a description
### 002_WPA_PS2_Exploit_Walkthrough
There isn't a description
## Legal Documents and Report Writing
### 001_Common_Legal_Documents
There isn't a description
### 002_Pentest_Report_Writing
Resources for this video:Sample Pentest Report:https://github.com/hmaverickadams/TCM-Security-Sample-Pentest-Report
### 003_Reviewing_a_Real_Pentest_Report
There isn't a description
## Career Advice
### 001_Career_Advice
There isn't a description