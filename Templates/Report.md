---
cssclasses:
  - dashboard
---
_For information I've found during WEB reconnaissance_





# ==Penetration Testing findings on `target`==










`2025.04.20`

By `M4t3y`















# Table Of Contents

- [[#Pre-Engagement]]
	- [[#Engagement Contacts]]
	- [[#Scope]]
- [[#Executive Summary|Summary]]
	- [[#Approach]]
	- [[#Assessment Overview]]
	- [[#Summary of Findings]]
- [[#Detailed Walktrough]]
- [[#Recommendations]]
	- [[#Short Term Remediation]]
	- [[#Medium Term Remediation]]
	- [[#Long Term Remediation]]
- [[#Technical Finding Details]]
- [[#Appendices]]
	- [[#Appendix A - Finding Severities]]
	- [[#Appendix B – Exploited Hosts]]
	- [[#Appendix C - Compromised Users]]



# Pre-Engagement
## Engagement Contacts


| Assessor Contact    |           |                           |
| ------------------- | --------- | ------------------------- |
| **Primary Contact** | **Title** | **Primary Contact Email** |
| `M4t3y`             | `H4x0r`   | 0xm4t3y.proton.me         |





## Scope

| Asset Details         | Scope Details | Description         |
| --------------------- | ------------- | ------------------- |
| Internal IP Addresses | `10.x.x.x/x`  | `Ceg neve/CTF neve` |
# Executive Summary

`Inlanefreight Ltd. (“Inlanefreight” herein) contracted <me/my copmany> to perform a Network Penetration Test of Inlanefreight’s internally facing network to identify security weaknesses, determine the impact to Inlanefreight, document all findings in a clear and repeatable manner, and provide remediation recommendations.`

## Approach

```TemplaText 
I performed testing under a “black box” approach May 12, 2022, to May 31, 2022 without credentials or any advance knowledge of Inlanefreight’s internally facing environment with the goal of identifying unknown weaknesses. 

Testing was performed from a non-evasive standpoint with the goal of uncovering as many misconfigurations and vulnerabilities as possible. 
Testing was performed remotely via a host that was provisioned specifically for this assessment. Each weakness identified was documented and manually investigated to determine exploitation possibilities and escalation potential. 
I sought to demonstrate the full impact of every vulnerability, up to and including internal domain compromise. 
If I were able to gain a foothold in the internal network, Inlanefreight allowed for further testing including lateral movement and horizontal/vertical privilege escalation to demonstrate the impact of an internal network compromise.
```


## Assessment Overview 

`During the internal penetration test against Inlanefreight, Hack The Box Academy identified seven (7) findings that threaten the confidentiality, integrity, and availability of Inlanefreight’s information systems. The findings were categorized by severity level, with five (5) of the findings being assigned a high-risk rating, one (1) medium-risk, and one (1) low risk. There was also one (1) informational finding related to enhancing security monitoring capabilities within the internal network. The tester found Inlanefreight’s patch and vulnerability management to be well-maintained. None of the findings in this report were related to missing operating system or third-party patches of known vulnerabilities in services and applications that could result in unauthorized access and system compromise. Each flaw discovered during testing was related to a misconfiguration or lack of hardening, with most falling under the categories of weak authentication and weak authorization. One finding involved a network communication protocol that can be “spoofed” to retrieve passwords for internal users that can be used to gain unauthorized access if an attacker can gain unauthorized access to the network without credentials. In most corporate environments, this protocol is unnecessary and can be disabled. It is enabled by default primarily for small and medium sized businesses that do not have the resources for a dedicated hostname resolution (the “phonebook” of your network) server. During the assessment, the presence of these resources was observed on the network, so Inlanefreight should begin formulating a test plan to disable the dangerous service. The next issue was a weak configuration involving service accounts that allows any authenticated user to steal a component of the authentication process that can often be guessed offline (via password “cracking”) to reveal the human-readable form of the account’s password. These types of service accounts typically have more privileges than a standard user, so obtaining one of their passwords in clear text could result in lateral movement or privilege escalation and eventually in complete internal network compromise. The tester also noticed that the same password was used for administrator access to all servers within the internal network. This means that if one server is compromised, an attacker can re-use this password to access any server that shares it for administrative access. Fortunately, both issues can be corrected without the need for third-party tools. Microsoft’s Active Directory contains settings that can be used to minimize the risk of these resources being abused for the benefit of malicious users. A webserver was also found to be running a web application that used weak and easily guessable credentials to access an administrative console that can be leveraged to gain unauthorized access to the underlying server. This could be exploited by an attacker on the internal network without needing a valid user account. This attack is very welldocumented, so it is an exceedingly likely target can be particularly damaging, even in the hands of an unskilled attacker. Ideally, direct external access to this service would be disabled, but if it cannot be, it should be reconfigured with exceptionally strong credentials that are rotated frequently. Inlanefreight may also want to consider maximizing the log data collected from this device to ensure that attacks against it can be detected and triaged quickly. 7 The tester also found shared folders with excessive permissions, meaning that all users in the internal network can access a considerable amount of data. While sharing files internally between departments and users is important to day-to-day business operations, wide open permissions on file shares may result in unintentional disclosure of confidential information. Even if a file share does not contain any sensitive information today, someone may unwittingly put such data there thinking it is protected when it isn’t. This configuration should be changed to ensure that users can access only what is necessary to perform their day-to-day duties. Finally, the tester noticed that testing activities seemed to go mostly unnoticed, which may represent an opportunity to improve visibility into the internal network and indicates that a real-world attacker might remain undetected if internal access is achieved. Inlanefreight should create a remediation plan based on the Remediation Summary section of this report, addressing all high findings as soon as possible according to the needs of the business. Inlanefreight should also consider performing periodic vulnerability assessments if they are not already being performed. Once the issues identified in this report have been addressed, a more collaborative, in-depth Active Directory security assessment may help identify additional opportunities to harden the Active Directory environment, making it more difficult for attackers to move around the network and increasing the likelihood that Inlanefreight will be able to detect and respond to suspicious activity.`




## Summary of Findings


During the course of testing, I uncovered a total of `3` findings, that pose a material risk to `Inlanefreight’s` information systems. 
I also identified one informational finding that, if addressed, could further strengthen `Inlanefreight’s` overall security posture. 

Informational findings are observations for areas of improvement by the organization and do not represent security vulnerabilities on their own.

The below table provides a summary of the findings by severity level.

| Finding Severity |            |         |           |
| ---------------- | ---------- | ------- | --------- |
| **High**         | **Medium** | **Low** | **Total** |
| `2`              | `1`        | `0`     | `3`       |

Below is a high-level overview of each finding identified during testing. These findings are covered in depth in the [[#Technical Finding Details]] section of this report.

| Finding | Severity Level | Finding Name     |
| ------- | -------------- | ---------------- |
| `1.`    | `High`         | `Weak Passwords` |
| `2.`    | `High`         | `SQLi`           |
| `3.`    | `Medium`       | `XSS`            |

# Detailed Walktrough

## SQLi

Valami leiras, mi tortent

![[Pasted image 20250429215421.png]]
_Figure 1: Proving the Vulnerability_


Valami leiras, mi tortent

![[Pasted image 20250429215430.png]]
_Figure 2: Confirming Rights_

# Recommendations

As a result of this assessment there are several opportunities for `Inlanefreight` to strengthen its internal network security. Remediation efforts are prioritized below starting with those that will likely take the least amount of time and effort to complete. `Inlanefreight` should ensure that all remediation steps and mitigating controls are carefully planned and tested to prevent any service disruptions or loss of data.

## Short Term Remediation

- `[[#Detailed Walktrough#SQLi|Finding 1.]] - Sanitize the output `

## Medium Term Remediation

- `[[#Detailed Walktrough#SQLi| Finding 1.]] - Do something`

## Long Term Remediation

- `Perform ongoing internal network vulnerability assessments and domain password audits `

- `Perform periodic Active Directory security assessments`

- `Educate systems and network administrators and developers on security hardening best practices compromise`

- `Enhance network segmentation to isolate critical hosts and limit the effects of an internal compromise`

# Technical Finding Details


## 1. SQLi


| SQL Injection       | High                                    |
| ------------------- | --------------------------------------- |
| **CWE**                 | CWE-522                                 |
| **CVSS 3.1 Score**      | 9.5                                     |
| **Description**         | Write what you've found, and root cause |
| **Security Impact**     | What effect can it have on their system |
| **Affected Parameter**  | /doc?search                             |
| **Remediation**         | Sanitize your input                     |
| **External References** | mitre/owasp reference link              |

### Finding Evidence

`Tell what happens`
![[Pasted image 20250429215421.png]]
_Figure 3: Running Burp Suite_


# Appendices 
## Appendix A - Finding Severities 

Each finding has been assigned a severity rating of high, medium, or low. The rating is based off of an assessment of the priority with which each finding should be viewed and the potential impact each has on the confidentiality, integrity, and availability of I`nlanefreight’s` data. 



| Rating | Severity Rating Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| High   | Exploitation of the technical or procedural vulnerability will cause substantial harm. Significant political, financial, and/or legal damage is likely to result. The threat exposure is high, thereby increasing the likelihood of occurrence. Security controls are not effectively implemented to reduce the severity of impact if the vulnerability were exploited.                                                                                                                                                                                                                                                                                                                                                        |
| Medium | Exploitation of the technical or procedural vulnerability will significantly impact the confidentiality, integrity, and/or availability of the system, application, or data. Exploitation of the vulnerability may cause moderate financial loss or public embarrassment. The threat exposure is moderate-to-high, thereby increasing the likelihood of occurrence. Security controls are in place to contain the severity of impact if the vulnerability were exploited, such that further political, financial, or legal damage will not occur.<br>- OR -<br> The vulnerability is such that it would otherwise be considered High Risk, but the threat exposure is so limited that the likelihood of occurrence is minimal. |
| Low    | Exploitation of the technical or procedural vulnerability will cause minimal impact to operations. The Confidentiality, Integrity and Availability (CIA) of sensitive information are not at risk of compromise. Exploitation of the vulnerability may cause slight financial loss or public embarrassment. The threat exposure is moderate-to-low. Security controls are in place to contain the severity of impact if the vulnerability were exploited, such that further political, financial, or legal damage will not occur.<br>- OR -<br>   The vulnerability is such that it would otherwise be considered Medium Risk, but the threat exposure is so limited that the likelihood of occurrence is minimal.             |


##    Appendix B – Exploited Hosts

| Host       | Scope    | Method        | Notes               |
| ---------- | -------- | ------------- | ------------------- |
| 10.10.10.5 | Internal | SQL Injection | Database Compromise |


## Appendix C - Compromised Users


| Username      | Type | Method        | Notes                        |
| ------------- | ---- | ------------- | ---------------------------- |
| administrator | Web  | SQL Injection | Admin of the Web Application |
