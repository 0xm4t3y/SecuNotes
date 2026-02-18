#enum #web #osint

# Threat Intelligence

The definition behind it is basically the information you gather of the adversary, to generate patterns and take out potential risks. At this process, you should ask yourself a few quest

# Some must-known programs

## Urlscan.io

The domain speaks for itself

## Abuse.ch

This is a research project. Its main goal is to identify track and malware and botnets trough several platforms(kibaszott op cucc), which are: 

- **Malware Bazaar:**  A resource for sharing malware samples.
- **Feodo Tracker:**  A resource used to track botnet command and control (C2) infrastructure linked with Emotet, Dridex and TrickBot.
- **SSL Blacklist:**  A resource for collecting and providing a blocklist for malicious SSL certificates and JA3/JA3s fingerprints.
- **URL Haus:**  A resource for sharing malware distribution sites.
- **Threat Fox:**  A resource for sharing indicators of compromise (IOCs).

### Malware Bazaar

It is a malware collection and analysis database, it supports the 2 following features:

- **Malware Samples Upload:** Security analysts can upload their malware samples for analysis, then it goes to a database. This can be done trough the browser or an API.
- **Malware Hunting:** Hunting for malware samples is possible through setting up alerts to match various elements such as tags, signatures, YARA rules, ClamAV signatures and vendor detection.

### Feodo Tracker

With this project, abuse.ch is looks after botnet command and control servers, associated with a few programs (Dridex, Emotes (aka Heodo), TrickBot, QakBot and BazarLoader/BazarBackdoor). This looks exactly after IP addresses they have come across. They provide various IP and IOC blacklists.

### SSL Blacklist

It identifies and detects malicious SSL connections. It has a denylist that identifies JA3 fingerprints, which detects and blocks malware botnet C2 communications. You can browse trough SSL certs and fingerprints list and download them to add to your deny list (fasza kis cucc)

### URLhaus

This focuses on sharing malicious URLs used for malware. As an analyst, you can search trough domains hashes and filetypes that might be malicious. This also provides feeds with your country, as a number and Top Level Domain that an analyst can generate.

### ThreatFox

You can look after share and exploit indicators associated with malware. IOCs can be exported in various formats such as MISP events, Suricata IDS Ruleset, Domain Host files, DNS Response Policy Zone, JSON files and CSV files.

## PhishTool

### Email Phishing

One of the main precursors of any cyber attack. The basic understand for this is to put a malicious code into the email, and reach the victim to open it. There are four thm rooms for it:

- [Phishing Emails 1](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Emails 2](https://tryhackme.com/room/phishingemails2rytmuv)
- [Phishing Emails 3](https://tryhackme.com/room/phishingemails3tryoe)
- [Phishing Emails 4](https://tryhackme.com/room/phishingemails4gkxh)
- [Phishing Emails 5](https://tryhackme.com/room/phishingemails5fgjlzxc)

### PhishTool Usage

Even for the community edition, you need to sing up to use the tool. 

#### Analysis Tab

- **Headers:** Provides the routing information of the email, such as source and destination email addresses, Originating IP and DNS addresses and Timestamp.
- **Received Lines:** Details on the email traversal process across various SMTP servers for tracing purposes.
- **X-headers:** These are extension headers added by the recipient mailbox to provide additional information about the email.
- **Security:** Details on email security frameworks and policies such as Sender Policy Framework (SPF), DomainKeys Identified Mail (DKIM) and Domain-based Message Authentication, Reporting and Conformance (DMARC).
- **Attachments:** Lists any file attachments found in the email.
- **Message URLs:** Associated external URLs found in the email will be found here.

# Cisco Talos Intelligence

Cisco Talos is a large team of security practitioners, who collect information that can be used by threat intelligence analyst tools. Beyond that, they have six key teams:

- **Threat Intelligence & Interdiction:** Quick correlation and tracking of threats provide a means to turn simple IOCs into context-rich intel.
- **Detection Research:** Vulnerability and malware analysis is performed to create rules and content for threat detection.
- **Engineering & Development:** Provides the maintenance support for the inspection engines and keeps them up-to-date to identify and triage emerging threats.
- **Vulnerability Research & Discovery:** Working with service and software vendors to develop repeatable means of identifying and reporting security vulnerabilities.
- **Communities:** Maintains the image of the team and the open-source solutions.
- **Global Outreach:** Disseminates intelligence to customers and the security community through publications.

## Talos Dashboard

Basically a world map of an overview of email traffic with indicators and their types. This dashboard can be found at the index page, but this provides a lot more feature, which are:

## Vulnerability Information

Under this selection, there can be found disclosed and 0-day vulnerability reports with CVE and CVSS. 

## Reputation Center

This provides to search threat data via IPs and files using their SHA256 hashes. 

