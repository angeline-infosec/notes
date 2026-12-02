# Basics Notes

A running glossary of very basic concepts: a short definition and, where it helps, an example. Added to over time.
Sections run roughly from basics to advanced, so reading top to bottom builds up the picture.

## Contents

1. [Computer Fundamentals](#1-computer-fundamentals)
2. [Operating Systems](#2-operating-systems)
3. [Networking](#3-networking)
4. [Web Basics](#4-web-basics)
5. [Security Concepts](#5-security-concepts)
6. [Threats and SOC Basics](#6-threats-and-soc-basics)

---

## 1. Computer Fundamentals

### Binary
The base-2 number system computers use, with only two digits, `0` and `1`. Each digit is a **bit**, and 8 bits make a **byte**.
Example: decimal 5 is `101` in binary. **Hexadecimal** (base 16) is a shorthand for binary, e.g. `FF` = 255.

### CPU (Central Processing Unit)
The "brain" of the computer. It runs the instructions that programs are made of.
Example: a CPU with more **cores** can work on more tasks at the same time.

### RAM vs Storage
**RAM** is fast, short-term working memory for running programs, and it is cleared when the power goes off. **Storage** (SSD or HDD) keeps files and programs long term.
Example: RAM is your desk, storage is your filing cabinet.

### File System
The method an operating system uses to organise, name, and find files on a storage device.
Example: `NTFS` on Windows, `ext4` on Linux, `APFS` on macOS. A **path** is a file's location, e.g. `C:\Users\me\notes.txt`.

### Process vs Thread
A **process** is a program that is running. A **thread** is a smaller unit of work inside a process, and threads in the same process share its memory.
Example: opening a browser starts a process, and threads inside it let it download and render pages at the same time.

---

## 2. Operating Systems

### Operating System (OS)
The core software that manages a computer's hardware and gives other programs a platform to run on. It handles running programs, memory, files, devices, and user accounts.
Example: Windows, macOS, Linux, Android, iOS.

### Kernel
The central part of the OS. It talks directly to the hardware and controls everything else.

---

## 3. Networking

### Protocol
A set of rules that lets devices communicate and understand each other's data.
Example: HTTP for web pages, DNS for name lookups, SMTP for sending email.

### Packet
A small unit of data sent over a network. Large messages are split into packets and reassembled at the destination. Each has a **header** (addresses, protocol info) and a **payload** (the actual data).

### IP Address
A numerical label that identifies a device on a network so data can reach it.
Example: IPv4 `192.168.1.10`, IPv6 `2001:db8::1`. Addresses like `192.168.x.x` are private and only used inside local networks.

### MAC Address
A hardware identifier built into a device's network card, used to identify it on the **local** network.
Example: `00:1A:2B:3C:4D:5E`. The IP address can change between networks, while the MAC address stays tied to the hardware.

### Port
A number that identifies a specific service on a device. The IP address finds the device, and the port finds the program on it.
Example: `80` HTTP, `443` HTTPS, `22` SSH, `53` DNS.

### Subnet
A smaller network carved out of a larger one, which helps with organisation and security.
Example: `192.168.1.0/24`, where `/24` means the first 24 bits identify the network.

### TCP vs UDP
Two ways of delivering data. **TCP** sets up a connection first and guarantees reliable, in-order delivery. **UDP** just sends, which is faster but gives no guarantee.
Example: web pages use TCP, video calls and streaming often use UDP.

### OSI Model
A 7-layer model that splits network communication into jobs. From top to bottom: Application, Presentation, Session, Transport, Network, Data Link, Physical.
Memory trick: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

---

## 4. Web Basics

### Client vs Server
A **client** asks for something (your browser or phone app). A **server** answers with the data or service.
Example: your browser requests a page and the web server sends it back.

### URL (Uniform Resource Locator)

A URL (Uniform Resource Locator), commonly called a web address, is the specific address used to locate and retrieve a resource such as a web page, image, video, or file on the internet.

Example: http://www.ietf.org/rfc/rfc2396.txt

Related: A URL is a subset of URIs (Uniform Resource Identifiers). It is the kind of URI that also tells you where the resource is and how to reach it.

A URL has several parts:

```
https://www.example.com:443/blog/post?id=7#comments
```

| Part | Value | Meaning |
|---|---|---|
| Scheme | `https` | Protocol to use |
| Host | `www.example.com` | Subdomain plus domain name |
| Port | `443` | Service port (often hidden when default) |
| Path | `/blog/post` | Resource on the server |
| Query string | `?id=7` | Extra parameters (key=value) |
| Fragment | `#comments` | A section within the page |

### Domain Name
A human-readable address for a website, which points to an IP address through DNS.
Example: `example.com`. The last part (`.com`) is the **TLD**, and a prefix like `blog.` makes a **subdomain**.

### DNS (Domain Name System)
The internet's "phone book". It translates domain names into IP addresses.
Example: typing `example.com` makes your device ask a DNS resolver for its IP, then connect to it. Common record types are A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), and TXT (text).

### HTTP vs HTTPS
**HTTP** is the protocol browsers and servers use to exchange web data, and it sends everything in plain text. **HTTPS** is HTTP encrypted with TLS.
Example: HTTP uses port 80, HTTPS uses port 443.

### HTTP Methods
The action a client asks the server to perform: `GET` reads, `POST` creates, `PUT` replaces, `PATCH` updates part of something, `DELETE` removes.

### HTTP Status Codes
Three-digit numbers a server returns to say how a request went. `2xx` success, `3xx` redirect, `4xx` client error, `5xx` server error.
Example: `200 OK`, `404 Not Found`, `500 Internal Server Error`. `401` means you are not logged in, `403` means you are logged in but not allowed.

### TLS and Certificates
**TLS** encrypts data between a client and a server, and it is what makes HTTPS secure. A **certificate** ties a domain name to a public key and is signed by a trusted **Certificate Authority (CA)**.
Example: the padlock in your browser. Browsers warn you if a certificate is expired or untrusted.

### Cookie
A small piece of data a website stores in your browser and gets back on later requests, so it can recognise you.
Example: staying logged in.

### Session
A period of interaction where the server remembers who you are, usually through a **session ID** kept in a cookie. The cookie lives on your side, and the session data lives on the server.

### JSON
A lightweight text format for structured data, written as key-value pairs. It is the usual format for sending data between systems.
Example: `{"name": "Asha", "skills": ["networking", "linux"]}`

### API (Application Programming Interface)
A set of rules that lets one piece of software talk to another without knowing how it works inside.
Example: a weather app asking a weather API for today's forecast.

### REST
A common style for web APIs. Each thing is a **resource** with its own URL, and HTTP methods are the actions.
Example: `GET /users/42` gets user 42, and `DELETE /users/42` removes them.

---

## 5. Security Concepts

### CIA Triad
The three core goals of information security. **Confidentiality** means only authorised people can see the data. **Integrity** means the data is not changed without permission. **Availability** means systems and data are usable when needed.

### Threat vs Vulnerability vs Risk
A **threat** is anything that could harm an asset. A **vulnerability** is a weakness that could be exploited. **Risk** is how threatened you are, based on how bad the impact would be and how likely it is.
Example: an unpatched server is the vulnerability, an attacker is the threat, and a data breach is the risk.

### Authentication vs Authorization
**Authentication** checks who you are. **Authorization** decides what you are allowed to do, and it comes after.
Example: logging in with a password is authentication, and being blocked from the admin page is authorization. **MFA** adds a second proof of identity, such as a code on your phone.

### Encryption and Decryption
**Encryption** turns readable data (plaintext) into unreadable data (ciphertext) using an algorithm and a key. **Decryption** turns it back with the right key.
Example: AES.

### Symmetric vs Asymmetric Encryption
**Symmetric** uses one shared key to encrypt and decrypt, and it is fast (AES). **Asymmetric** uses a key pair, a public key to encrypt and a private key to decrypt, and it is slower (RSA).

### Encryption vs Hashing vs Encoding
**Encryption** hides data and can be reversed with the key. **Hashing** turns data into a fixed fingerprint and cannot be reversed, so it is used to check integrity and store passwords (SHA-256). **Encoding** just changes the format, can be reversed by anyone, and gives no security (Base64).

### Firewall
A security system that allows or blocks network traffic based on rules.
Example: blocking all incoming traffic except on port 443.

### VPN (Virtual Private Network)
Creates an encrypted tunnel between your device and a VPN server, which protects your traffic and hides your IP address from the sites you visit.
Example: using one on public Wi-Fi. It does not make you anonymous.

---

## 6. Threats and SOC Basics

### Malware
Malicious software built to damage systems or gain unauthorised access.
Example: a **virus** attaches to files, a **worm** spreads on its own, a **trojan** pretends to be legitimate software, **ransomware** locks files for payment.

### Phishing
A social engineering attack where the attacker pretends to be a trusted source to trick someone into giving up information or running malware.
Example: a fake bank email with a link to a copycat login page.

### SOC (Security Operations Center)
The team, and the tools they use, that continuously monitors for threats, investigates them, and responds.

### Log
A timestamped record of something that happened on a system or network.
Example: a failed login attempt.

### Event vs Alert vs Incident
An **event** is any observable occurrence in a system. An **alert** is a notification that an event or pattern matched a rule. An **incident** is an occurrence that actually or imminently harms the confidentiality, integrity, or availability of information or a system, or breaks security policy.
Example: a user logs in (event), 50 failed logins in a minute (alert), a confirmed account takeover (incident).

### False Positive vs False Negative
A **false positive** is an alert for something harmless. A **false negative** is a real threat that raised no alert, which is usually the more dangerous one.
Example: antivirus flagging a safe file is a false positive, and missing real malware is a false negative.

### Triage
Quickly reviewing alerts to decide which are real, how serious they are, and what to handle first. Tier 1 SOC analysts usually do this first pass.

### IOC (Indicator of Compromise)
Evidence that a system may have been attacked or breached.
Example: a known malicious IP address, a malware file hash, unusual outbound traffic.

### Threat Intelligence
Information about threats that has been analysed and given context so it can support decisions.
Example: a feed of known malicious domains used to improve detection.

### SIEM (Security Information and Event Management)
A tool that collects logs from many sources, correlates them, and raises alerts, so analysts can monitor in one place.
Example: Splunk, Microsoft Sentinel.

### IDS vs IPS
An **IDS** (Intrusion Detection System) detects suspicious traffic and alerts. An **IPS** (Intrusion Prevention System) also blocks it.
Example: Snort, Suricata.

### EDR (Endpoint Detection and Response)
Software on laptops, desktops, and servers that records activity, detects suspicious behaviour, and lets analysts respond, for instance by isolating a machine.
Example: CrowdStrike Falcon, Microsoft Defender for Endpoint.

### Sandbox
An isolated environment where suspicious files can be run safely so analysts can watch what they do.
Example: opening a suspicious email attachment in ANY.RUN.

### Playbook
A step-by-step procedure for handling a specific type of alert or incident, so the response is consistent.
Example: a phishing playbook listing what to check and when to escalate.

### Cyber Kill Chain
A model from Lockheed Martin that breaks an attack into seven stages: Reconnaissance, Weaponization, Delivery, Exploitation, Installation, Command and Control, Actions on Objectives. Stopping the attacker at any stage breaks the chain.

### MITRE ATT&CK
A public knowledge base of real attacker behaviour. **Tactics** are the attacker's goal and **techniques** are how they reach it. The Enterprise matrix has 14 tactics, from Reconnaissance to Impact.
Example: Initial Access is a tactic, and Phishing is a technique used to achieve it.

### Incident Response Lifecycle
The structured process for handling a security incident. NIST's current guidance (SP 800-61 Rev. 3, 2025) organises incident response around the six CSF 2.0 functions: Govern, Identify, and Protect for preparation, then Detect, Respond, and Recover for handling the incident itself.
Older material uses the previous four-phase model from Rev. 2 (Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity), which NIST has since withdrawn.

---

## Sources

- URL and URI: [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986)
- Risk, threat definitions: [NIST glossary, Risk](https://csrc.nist.gov/glossary/term/risk)
- Event, incident, IOC, incident response lifecycle: [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- ATT&CK tactics: [MITRE ATT&CK Enterprise matrix](https://attack.mitre.org/matrices/enterprise/)
- Cyber Kill Chain: [Lockheed Martin](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
