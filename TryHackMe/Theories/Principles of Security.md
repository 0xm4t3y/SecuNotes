#theory 

# The CIA Triad

It is a security model, that is the root of the security policies. IT security is not just about cybersecurity, but scenarios like filing, record storage etc.

The 3 sections are: **C**onfidentality, **I**ntegrity and **A**vailability (CIA). 

![[Pasted image 20240316121932.png]]

If one element is not met, the other two are considered useless.

1. Confidentiality
This is the data protection from unauthorized access. e.g. if you're an employee, and you singed up to a work which is sensitive, HR's will acces employee records. Or, goverments using a sensitivity classification rating system

2. Integrity
This is where the information is kept accurate and the same, unless unauthorized changes made. Steps must be taken to ensure data cannot be altered by unathorized access (breach of confidentality)

3. Availabilty
This allows to a user, that when information should be avalible for a person, it allows that to the user. (a hr agent requires documents, so they get)

# Principles of Security

This covers the levels of access to an IT system, for individual people. It has 2 primary factors:

- The individual's role/function within the organization. 
- the sensitivity of the information being stored on a system

Two concepts manages the rights: **Privileged Identity Management** (PIM), and **Privileged Access Management** (PAM)

*PIM* is used to translate a user's role into an access role on a system. 
Wheres *PAM* is the management of the privileges on a system's access role has. Basically, PAM manages privileges a system access role had, and PIM creates a system role, based on a user's role (e.g.) 

It is necessary to rather give more permissions, so everyone does only have the minimal permission he needs. 



# Security Models Continued

According to a security model, any system storing information is called **information system**. There are two models inside them, that allows you to achieve the CIA triad. which are:

- **The Bell-La Padula Model**
It is used to achieve **C**onfidentiality. This is model requires a few assumptions, e.g. to have a good structure of hierarchy, where everyone's roles are well-defined

| **Advantages**                                                                                   | **Disadvantages**                                                                                                                   |
| ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Policies in this model can be replicated to real-life organisations hierarchies (and vice versa) | Even though a user may not have access to an object, they will know about its existence -- so it's not confidential in that aspect. |
| Simple to implement and understand, and has been proven to be successful.                        | The model relies on a large amount of trust within the organisation.                                                                |

![[Pasted image 20240325092824.png]]

- **The Biba Model**

It focuses rather for the **I**ntegrity of the **CIA** triad. That can be summarised, as  "no write up, no read down". This means subjects **can** create or write content at or below their level, but can **only read**. 

| **Advantages**                                                                                              | **Disadvantages**                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| This model is simple to implement.                                                                          | There will be many levels of access and objects. Things can be easily overlooked when applying security controls.                                   |
| Resolves the limitations of the Bell-La Padula model by addressing both confidentiality and data integrity. | Often results in delays within a business. For example, a doctor would not be able to read the notes made by a nurse in a hospital with this model. |

![[Pasted image 20240325093540.png]]

### Summary:

There is no thing as "which one is better", both of them has it's advantages and disadvantages, but we would use different models for different roles and companies. For example, we would use The bell-la padula model as a military, and we would use the Biba model if I was, maybe a software develpoer. 

# The Modelling & Incident Response 

Threat modelling is the process of reviewing, improving and testing the security protocols in place of any systems. A critical stage of it, is identifying threats that the system may face, the vulnerabilities might they have. This process is very similar to risk assessment, the principles all return to: 
- Preparation
- Identification
- Mitigations
- Review

![[Pasted image 20240325101125.png]]

It is, however, a complex process to an effective threat model includes: 
- threat inteligence
- Asset identification
- Mitigation capabilities
- Risk assessment

To hepl with this, there are frameworks, like **STRIDE** (**S**poofing identity, **T**ampering with data, **R**epuditation threats, **D**enial of Service and **E**levation of privileges), and **PASTA** (**P**rocess for **A**ttack **S**imulation and **T**hreat **A**nalysis)
Here is what they mean:

| **Principle**          | **Description**                                                                                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Spoofing               | This principle requires you to authenticate requests and users accessing a system. Spoofing involves a malicious party falsely identifying itself as another.<br><br>Access keys (such as API keys) or signatures via encryption helps remediate this threat. |
| Tampering              | By providing anti-tampering measures to a system or application, you help provide integrity to the data. Data that is accessed must be kept integral and accurate.<br><br>For example, shops use seals on food products.                                      |
| Repudiation            | This principle dictates the use of services such as logging of activity for a system or application to track.                                                                                                                                                 |
| Information Disclosure | Applications or services that handle information of multiple users need to be appropriately configured to only show information relevant to the owner.                                                                                                        |
| Denial of Service      | Applications and services use up system resources, these two things should have measures in place so that abuse of the application/service won't result in bringing the whole system down.                                                                    |
| Elevation of Privilege | This is the worst-case scenario for an application or service. It means that a user was able to escalate their authorization to that of a higher level i.e. an administrator. This scenario often leads to further exploitation or information disclosure.    |

A breach of security is known as an **incident**. These can happen every time, that's why we need Incident Responde. These are classified using a ratig urgency of attack feed:

![[Pasted image 20240325112302.png]]

An incident is responded by a **S**ecurity **I**ncident **R**esponse **T**eam (**CSIRT**), which is a group of epmplolees with the technical knowledge about the systems and/or the cirrent incident. Tho solve an incident, here are the six phases of incident response:

| **Action**      | **Description**                                                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Preparation     | Do we have the resources and plans in place to deal with the security incident?                                                             |
| Identification  | Has the threat and the threat actor been correctly identified in order for us to respond to?                                                |
| Containment     | Can the threat/security incident be contained to prevent other systems or users from being impacted?                                        |
| Eradication     | Remove the active threat.                                                                                                                   |
| Recovery        | Perform a full review of the impacted systems to return to business as usual operations.                                                    |
| Lessons Learned | What can be learnt from the incident? I.e. if it was due to a phishing email, employees should be trained better to detect phishing emails. |

