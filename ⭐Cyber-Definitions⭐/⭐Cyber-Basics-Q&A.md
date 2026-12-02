
# Basics Notes

A running glossary of very basic concepts, with plain-language definitions. Added to over time.
Sections are ordered roughly from basics to advanced, so reading top to bottom builds up the picture.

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
Computers store and process everything as **binary**: a base-2 number system that uses only two digits, `0` and `1`. Each digit is a **bit**; 8 bits make 1 **byte**.

| Decimal | Binary |
|---|---|
| 1 | `1` |
| 2 | `10` |
| 5 | `101` |
| 10 | `1010` |

- Text is stored as numbers using an encoding such as ASCII or Unicode, e.g. `A` = 65 = `01000001`
- **Hexadecimal (base 16)** is a compact shorthand for binary, e.g. `FF` = 255 = `11111111`. You see it in MAC addresses, colour codes, and hashes
- Size units: byte, KB, MB, GB, TB (each step is roughly 1,000x, or 1,024x in binary units)

### CPU (Central Processing Unit)
The "brain" of the computer. It executes the instructions that programs are made of.
- Works in a repeating **fetch, decode, execute** cycle
- **Cores:** independent processing units inside the CPU; more cores allow more tasks at once
- **Clock speed:** how many cycles per second, measured in GHz
- **Cache:** very small, very fast memory built into the CPU for frequently used data
- A **GPU** is a separate processor specialised for graphics and highly parallel work

### RAM vs Storage
| | RAM (Memory) | Storage (SSD / HDD) |
|---|---|---|
| Purpose | Short-term working space for running programs | Long-term place to keep files and programs |
| Speed | Very fast | Slower |
| Volatile? | Yes, contents are lost when power is off | No, data stays when power is off |
| Typical size | GBs (e.g. 8 to 32 GB) | Hundreds of GB to TBs |
| Analogy | Your desk | Your filing cabinet |

- **SSD:** no moving parts, faster. **HDD:** spinning disk, cheaper per GB, slower

### File System
The method an operating system uses to organise, name, store, and retrieve files on a storage device.
- Organises data into **files** and **directories (folders)**, and tracks **metadata** (size, timestamps, permissions)
- A **path** is the location of a file, e.g. `C:\Users\me\notes.txt` (Windows) or `/home/me/notes.txt` (Linux/macOS)
- **Absolute path:** full path from the root. **Relative path:** path from the current location

| File system | Commonly used on |
|---|---|
| NTFS | Windows |
| APFS | macOS, iOS |
| ext4 | Linux |
| FAT32 / exFAT | USB drives, SD cards |

### Process vs Thread
A **program** is a file sitting on disk. A **process** is that program running.

| | Process | Thread |
|---|---|---|
| Meaning | A running instance of a program | The smallest unit of execution inside a process |
| Memory | Has its own separate memory space | Shares memory with other threads in the same process |
| Isolation | Isolated from other processes | Not isolated within its process |
| Weight | Heavier to create | Lighter to create |
| Example | Each browser or app window | Threads inside one app handling UI, downloads, and rendering at the same time |

- Every process has at least one thread
- **Multitasking** is the OS switching between processes; **multithreading** is one process running several threads

---

## 2. Operating Systems

### Operating System (OS)
The core software that manages a computer's hardware and resources and provides a platform for other programs to run. It sits between the user/applications and the hardware.

Main jobs:
- **Process management:** decides which programs run and when, sharing CPU time between them
- **Memory management:** allocates and frees RAM for programs
- **File system management:** organises how data is stored and retrieved on disk
- **Device management:** controls hardware (keyboard, display, printer, network card) through drivers
- **Security and user management:** handles accounts, permissions, and access control
- **User interface:** provides a way to interact, either a GUI (graphical) or a CLI (command line)

### Kernel
The central part of the OS that talks directly to the hardware and controls everything else. Other parts of the OS and all applications rely on it.

### Examples of Operating Systems
| Type | Examples |
|---|---|
| Desktop / laptop | Windows, macOS, Linux (Ubuntu, Fedora, Debian) |
| Mobile | Android, iOS |
| Server | Linux distributions (e.g. Ubuntu Server, Red Hat), Windows Server |
| Embedded / real-time | FreeRTOS, VxWorks (used in cars, routers, medical devices) |

---

## 3. Networking

### Protocol
A set of rules that defines how devices communicate and format data so both sides understand each other.
- Examples: HTTP/HTTPS (web), FTP (file transfer), SMTP (sending email), DNS (name lookup), TCP/IP (core internet communication)

### Packet
A small unit of data sent across a network. Large messages are broken into packets, sent separately, and reassembled at the destination.
- Contains a **header** (source/destination address, protocol info, sequence number) and a **payload** (the actual data)

### IP Address
A unique numerical label assigned to a device on a network, used to identify it and locate it so data can be sent to the right place.
- **IPv4:** four numbers from 0–255 separated by dots, e.g. `192.168.1.10` (32 bits)
- **IPv6:** longer hexadecimal format, e.g. `2001:db8::1` (128 bits), created because IPv4 addresses are running out
- **Public vs private:** public IPs are reachable on the internet; private IPs (like `192.168.x.x`) are used inside local networks

### MAC Address
A hardware identifier (Media Access Control address) burned into a device's network interface card (NIC). It identifies the device on the **local** network.
- Format: six pairs of hex digits, e.g. `00:1A:2B:3C:4D:5E`
- IP address can change depending on the network; MAC address is meant to stay fixed to the hardware
- Works at the Data Link layer (Layer 2) of the OSI model

### Port
A number that identifies a specific service or application on a device. The IP address finds the device; the port finds the program on it.
- Range: 0–65535
- Common ports: `80` (HTTP), `443` (HTTPS), `22` (SSH), `53` (DNS), `25` (SMTP)
- Example: `192.168.1.10:443` means the HTTPS service on that device

### Subnet
A smaller segment of a larger network, created by dividing an IP range. Subnetting improves organisation, performance, and security.
- Defined by a **subnet mask** (e.g. `255.255.255.0`) or **CIDR notation** (e.g. `192.168.1.0/24`)
- `/24` means the first 24 bits identify the network, leaving 8 bits for hosts (254 usable addresses)

### TCP vs UDP
Two main transport protocols that decide how data is delivered between devices.

| | TCP | UDP |
|---|---|---|
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented (handshake first) | Connectionless |
| Reliability | Guaranteed delivery, retransmits lost data | No guarantee, lost data is not resent |
| Ordering | Data arrives in order | Order not guaranteed |
| Speed | Slower (more overhead) | Faster (less overhead) |
| Used for | Web pages, email, file transfer | Video calls, streaming, gaming, DNS |

### OSI Model
The Open Systems Interconnection model: a conceptual framework that splits network communication into **7 layers**, each with a specific job. Data moves down the layers when sending and up when receiving.

| Layer | Name | Role | Example |
|---|---|---|---|
| 7 | Application | Interface for user-facing apps | HTTP, DNS, SMTP |
| 6 | Presentation | Data formatting, encryption, compression | TLS/SSL, JPEG |
| 5 | Session | Opens, manages, and closes sessions | Sessions, APIs |
| 4 | Transport | End-to-end delivery, ports | TCP, UDP |
| 3 | Network | Addressing and routing | IP, routers |
| 2 | Data Link | Node-to-node delivery on local network | MAC, switches |
| 1 | Physical | Raw bits over a physical medium | Cables, Wi-Fi, hubs |

Memory trick (top to bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

---

## 4. Web Basics

### Client vs Server
- **Client:** a device or program that **requests** a service or data (e.g. your browser, phone app)
- **Server:** a computer or program that **provides** the service or data in response (e.g. a web server)

This is the **client-server model**: the client sends a request, the server sends back a response. One machine can act as both at different times.

### URL (Uniform Resource Locator)

A URL (Uniform Resource Locator), commonly called a web address, is the specific address used to locate and retrieve a resource such as a web page, image, video, or file on the internet

Example: http://www.ietf.org/rfc/rfc2396.txt

Related: A URL is a subset of URIs (Uniform Resource Identifiers). It is the kind of URI that also tells you where the resource is and how to reach it.

The full address of a resource on the web. 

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
A human-readable address for a website or service on the internet, e.g. `example.com`. It is easier to remember than an IP address and points to one through DNS.
- **TLD (top-level domain):** the last part, e.g. `.com`, `.org`, `.in`
- **Subdomain:** a prefix that creates a section of a site, e.g. `blog.example.com`

### DNS (Domain Name System)
The internet's "phone book". It translates domain names into IP addresses so browsers can find the right server.

Simplified flow:
1. You type `example.com` into the browser
2. The device asks a DNS resolver for the IP address
3. The resolver looks it up (or uses a cached answer) and returns the IP
4. The browser connects to that IP

Common record types:
- **A:** domain to IPv4 address
- **AAAA:** domain to IPv6 address
- **CNAME:** alias pointing one domain to another
- **MX:** mail server for the domain
- **TXT:** free-form text, often used for verification and email security

### HTTP vs HTTPS
| | HTTP | HTTPS |
|---|---|---|
| Full name | HyperText Transfer Protocol | HTTP Secure |
| Encryption | None (data sent in plain text) | Encrypted using TLS/SSL |
| Default port | 80 | 443 |
| Identity check | None | Server proves its identity with a certificate |
| Safety | Data can be read or altered in transit | Protects confidentiality and integrity |

### HTTP Methods
The "verbs" of HTTP: they tell the server what action the client wants to perform.

| Method | Purpose | Example |
|---|---|---|
| `GET` | Retrieve data | Load a web page |
| `POST` | Send data to create something | Submit a signup form |
| `PUT` | Replace an existing resource | Update a full profile |
| `PATCH` | Partially update a resource | Change only the email |
| `DELETE` | Remove a resource | Delete a post |

- `GET` should only read data, never change it

### HTTP Status Codes
Three-digit numbers a server returns to say how a request went. The first digit gives the category.

| Range | Category | Common examples |
|---|---|---|
| 1xx | Informational | `100 Continue` |
| 2xx | Success | `200 OK`, `201 Created` |
| 3xx | Redirection | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| 4xx | Client error | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| 5xx | Server error | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

- `401` means not authenticated (who are you?); `403` means authenticated but not allowed (you can't do that)

### TLS and Certificates
**TLS (Transport Layer Security)** is the protocol that encrypts data between a client and a server. It is the successor to SSL and is what makes HTTPS secure. It provides confidentiality, integrity, and authentication of the server.

Simplified TLS handshake:
1. Client says hello and lists the encryption methods it supports
2. Server replies and sends its **certificate**
3. Client checks the certificate is valid and trusted
4. Both sides agree on a shared **session key** (asymmetric encryption is used to exchange it)
5. The rest of the traffic is encrypted with that key (symmetric encryption, which is faster)

**Digital certificate:** a file that ties a domain name to a public key, signed by a trusted **Certificate Authority (CA)** such as Let's Encrypt or DigiCert.
- Contains: domain name, public key, issuer (CA), validity dates, and the CA's signature
- Browsers show a warning if a certificate is expired, mismatched, or not from a trusted CA
- Encryption types are explained in the Security Concepts section

### Cookie
A small piece of data a website stores in your browser. It is sent back to the site on later requests so the site can recognise you.
- Uses: staying logged in, remembering preferences, tracking and analytics
- Useful flags: `Secure` (HTTPS only), `HttpOnly` (not readable by JavaScript), `SameSite` (limits cross-site sending)

### Session
A period of interaction between a user and a server, during which the server remembers who the user is.
- The server stores the session data and gives the browser a **session ID** (usually inside a cookie)
- **Cookie vs session:** a cookie is stored on the **client** side; session data is stored on the **server** side and identified by the ID in the cookie
- Ends on logout or after a timeout

### JSON (JavaScript Object Notation)
A lightweight, human-readable text format for structured data. It is the most common format for sending data between systems and through APIs.

```json
{
  "name": "Asha",
  "age": 25,
  "student": true,
  "skills": ["networking", "linux"],
  "address": { "city": "Kochi" }
}
```

- Data is stored as **key-value pairs**; keys are always in double quotes
- Value types: string, number, boolean, `null`, array `[ ]`, and object `{ }`

### API (Application Programming Interface)
A set of rules that lets one piece of software talk to another without needing to know how the other works inside. Like a waiter: you place an order, the kitchen does the work, and you get the result.
- **Web API:** accessed over HTTP, usually returning JSON
- Examples: a weather API giving forecasts, a payment API processing transactions
- Often secured with an **API key** or token that identifies the caller
- Made up of **endpoints**, each a URL that does a specific thing, e.g. `/users/42`

### REST (Representational State Transfer)
A popular style for designing web APIs using standard HTTP. A REST API treats everything as a **resource** with its own URL and uses HTTP methods as the actions.

| Request | Meaning |
|---|---|
| `GET /users/42` | Get user 42 |
| `POST /users` | Create a new user |
| `PUT /users/42` | Replace user 42 |
| `DELETE /users/42` | Delete user 42 |

- **Stateless:** each request carries everything the server needs; the server does not remember earlier requests
- Typically exchanges data as JSON
- An API that follows these rules is called **RESTful**

---

## 5. Security Concepts

### CIA Triad
The three core goals of information security.
- **Confidentiality:** only authorised people can access the data (e.g. encryption, access controls)
- **Integrity:** data is accurate and has not been altered without permission (e.g. hashing, checksums)
- **Availability:** systems and data are accessible when needed (e.g. backups, redundancy, DDoS protection)

### Threat vs Vulnerability vs Risk
| Term | Meaning | Example |
|---|---|---|
| **Threat** | Anything that could cause harm to an asset | A hacker, malware, a natural disaster |
| **Vulnerability** | A weakness that a threat can exploit | Unpatched software, weak password |
| **Risk** | The potential for loss when a threat exploits a vulnerability | Data breach from an unpatched server |

Rough idea: **Risk = Threat x Vulnerability x Impact**

### Authentication vs Authorization
| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | "Who are you?" | "What are you allowed to do?" |
| Purpose | Verifies identity | Grants or denies access to resources |
| Examples | Password, OTP, fingerprint | Admin vs regular user permissions |
| Order | Happens first | Happens after authentication |

**MFA (multi-factor authentication)** strengthens authentication by combining something you **know** (password), **have** (phone/token), and **are** (biometric).

### Encryption
The process of converting readable data (**plaintext**) into an unreadable, scrambled form (**ciphertext**) using an algorithm and a key, so only authorised parties can read it.

### Decryption
The reverse of encryption: converting ciphertext back into readable plaintext using the correct key.

```
Plaintext --(encrypt + key)--> Ciphertext --(decrypt + key)--> Plaintext
```

### Key terms
- **Plaintext:** the original, readable data
- **Ciphertext:** the scrambled, unreadable output of encryption
- **Key:** a secret value used by the algorithm to encrypt or decrypt
- **Algorithm (cipher):** the mathematical method used to scramble and unscramble data (e.g. AES, RSA)

### Symmetric vs Asymmetric Encryption
| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key for both encrypting and decrypting | A pair: public key encrypts, private key decrypts |
| Speed | Fast | Slower |
| Challenge | Sharing the key safely | Managing and trusting public keys |
| Examples | AES, ChaCha20 | RSA, ECC |
| Common use | Encrypting large amounts of data (files, disks) | Key exchange, digital signatures, HTTPS handshakes |

### Encryption vs Hashing vs Encoding
| | Encryption | Hashing | Encoding |
|---|---|---|---|
| Purpose | Keep data secret | Verify integrity / store passwords | Convert data to a usable format |
| Reversible? | Yes, with the key | No (one-way) | Yes, by anyone |
| Uses a key? | Yes | No (salt is optional extra) | No |
| Security? | Provides confidentiality | Provides integrity | **None** |
| Examples | AES, RSA | SHA-256, bcrypt | Base64, URL encoding, ASCII |

Key point: encoding is **not** security. Base64 is trivially reversible by anyone.

### Firewall
A security system that monitors and filters network traffic based on rules, allowing or blocking connections between trusted and untrusted networks.
- **Network firewall:** protects a whole network (hardware or software)
- **Host-based firewall:** runs on a single device
- Filters by IP address, port, and protocol; newer ones (next-gen firewalls) also inspect applications and content

### VPN (Virtual Private Network)
Creates an encrypted tunnel between your device and a VPN server, so your traffic is protected and your IP address is masked.
- Protects data on untrusted networks (e.g. public Wi-Fi)
- Hides your real IP from the sites you visit
- Used by organisations to give staff secure remote access to internal networks
- Does not make you anonymous or protect you from malware by itself

---

## 6. Threats and SOC Basics

### Malware
Malicious software designed to damage, disrupt, or gain unauthorised access to systems.
- **Virus:** attaches to files and spreads when they are run
- **Worm:** spreads by itself across networks
- **Trojan:** disguised as legitimate software
- **Ransomware:** encrypts files and demands payment
- **Spyware:** secretly gathers information
- **Keylogger:** records keystrokes
- **Botnet:** network of infected devices controlled remotely

### Phishing
A social engineering attack where the attacker pretends to be a trusted source (email, SMS, call, fake website) to trick someone into giving up credentials, money, or running malware.
- **Spear phishing:** targeted at a specific person or group
- **Whaling:** targeted at senior executives
- **Smishing / Vishing:** phishing via SMS / voice calls
- Warning signs: urgency, mismatched sender or link, unexpected attachments, requests for credentials

### SOC (Security Operations Center)
A team (and the facility/tools they use) responsible for continuously monitoring, detecting, investigating, and responding to security threats in an organisation.

### Log
A recorded entry of something that happened on a system, application, or network, usually with a timestamp.
- Examples: login attempts, file access, firewall allow/deny, web server requests
- Logs are the raw material for investigations

### Event vs Alert vs Incident
| Term | Meaning | Example |
|---|---|---|
| **Event** | Any observable occurrence in a system | A user logs in |
| **Alert** | A notification that an event (or pattern) matches a rule and may need attention | 50 failed logins in 1 minute |
| **Incident** | A confirmed event that actually harms or threatens security | Confirmed account compromise |

Flow: many events produce some alerts, and a few alerts become incidents.

### False Positive vs False Negative
| | False Positive | False Negative |
|---|---|---|
| Meaning | An alert fires but there is **no** real threat | A real threat occurs but **no** alert fires |
| Example | Antivirus flags a safe file as malware | Antivirus misses actual malware |
| Cost | Wasted analyst time, alert fatigue | Undetected breach (usually more dangerous) |

Also: **True Positive** (real threat, alert fires) and **True Negative** (no threat, no alert).

### Triage
The process of quickly reviewing alerts to decide which are real, how serious they are, and what to handle first. Borrowed from emergency medicine.
1. **Validate:** is it a true positive or a false positive?
2. **Assess:** how severe is it, and what could be affected?
3. **Prioritise:** handle the most critical first
4. **Act:** escalate to a senior analyst, respond, or close the alert

- SOCs are often tiered: **Tier 1** does triage, **Tier 2** investigates deeper, **Tier 3** handles advanced threats and hunting

### IOC (Indicator of Compromise)
A piece of evidence that suggests a system may have been breached or attacked.
- Examples: a known malicious IP or domain, a file hash of malware, unusual outbound traffic, a suspicious registry change

### Threat Intelligence
Evidence-based information about current and emerging threats (who the attackers are, what tools and techniques they use, and what to look for), used to detect and prevent attacks.
- **Strategic:** high-level trends for decision makers
- **Tactical:** attacker techniques and behaviours
- **Operational:** details of specific campaigns
- **Technical:** concrete indicators such as IOCs (IPs, domains, hashes)
- Sources: threat feeds, open-source intelligence (OSINT), vendor reports, information-sharing groups

### SIEM (Security Information and Event Management)
A tool that collects logs from many sources, correlates them, and raises alerts about suspicious activity, giving analysts one place to monitor and investigate.
- Core functions: log collection, normalisation, correlation, alerting, dashboards, reporting
- Examples: Splunk, Microsoft Sentinel, IBM QRadar, Elastic Security

### IDS vs IPS
| | IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|---|
| Action | Detects and alerts | Detects and blocks |
| Placement | Watches a copy of traffic (passive) | Sits in the path of traffic (inline) |
| Risk | Attack may succeed before someone responds | A false positive can block legitimate traffic |

- **Detection methods:** signature-based (matches known attack patterns) and anomaly-based (flags unusual behaviour)
- **Types:** network-based (NIDS/NIPS) and host-based (HIDS/HIPS)
- Examples: Snort, Suricata

### EDR (Endpoint Detection and Response)
Security software on endpoints (laptops, desktops, servers) that continuously records activity, detects suspicious behaviour, and lets analysts investigate and respond, e.g. by isolating a machine or killing a process.
- Traditional **antivirus** mainly matches known signatures; **EDR** focuses on behaviour and gives visibility plus response tools
- Examples: CrowdStrike Falcon, Microsoft Defender for Endpoint, SentinelOne

### Sandbox
An isolated, controlled environment where suspicious files or code can be run safely, so analysts can watch what they do without risking real systems.
- Used for malware analysis and for opening ("detonating") suspicious email attachments and links
- Examples: Cuckoo Sandbox, ANY.RUN
- Some malware detects sandboxes and stays inactive to avoid being analysed

### Playbook
A documented, step-by-step procedure for handling a specific type of alert or incident (e.g. phishing, ransomware, compromised account), so the response is fast and consistent.
- Typically includes: trigger, investigation steps, containment actions, who to escalate to, and tools to use
- Can be automated using a **SOAR** (Security Orchestration, Automation and Response) platform

### Cyber Kill Chain
A model (from Lockheed Martin) that breaks an attack into seven stages. The idea is that stopping the attacker at any one stage breaks the chain.

| # | Stage | Meaning | Phishing example |
|---|---|---|---|
| 1 | Reconnaissance | Gather information on the target | Finds staff emails |
| 2 | Weaponization | Build the malicious payload | Creates an infected document |
| 3 | Delivery | Send it to the target | Emails the document |
| 4 | Exploitation | Trigger the weakness | Victim opens it, code runs |
| 5 | Installation | Establish a foothold | Malware installs itself |
| 6 | Command and Control (C2) | Remote control channel | Malware contacts attacker's server |
| 7 | Actions on Objectives | Achieve the goal | Steals data or encrypts files |

### MITRE ATT&CK
A public knowledge base of real-world attacker behaviour, organised as a matrix of **tactics** (the attacker's goal, the "why") and **techniques** (how they achieve it). Techniques have IDs, e.g. `T1566` is Phishing.

Enterprise tactics, roughly in attack order:
Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact

- Used by SOCs to map detections, find gaps in coverage, hunt for threats, and describe attacks in a shared language
- **Kill chain vs ATT&CK:** the kill chain is a high-level, linear view; ATT&CK is a much more detailed catalogue of specific behaviours

### Incident Response Lifecycle
The structured process for handling a security incident from start to finish. The widely used NIST model has four phases:
1. **Preparation:** tools, playbooks, training, and contacts ready before anything happens
2. **Detection and Analysis:** spot the incident, confirm it, and work out its scope and impact
3. **Containment, Eradication, and Recovery:** stop it spreading, remove the cause, and restore systems to normal
4. **Post-Incident Activity:** review what happened and record lessons learned to improve

- The SANS version splits this into six steps: Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned
