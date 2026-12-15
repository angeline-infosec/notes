# Network Traffic & Packet Analysis

### 1. Network Traffic
   
**Network traffic** is the data that computers and other devices send to and receive from one another over a network.

When one device sends data to another, it divides the data into smaller units called packets. A packet is similar to an envelope: it contains addressing information (such as source and destination IP addresses) along with a portion of the data being transmitted.

A large item, such as a web page, is typically transferred using multiple packets. These packets travel across the network and are reassembled by the receiving device.

### 2. IP Addresses and MAC Addresses

An IP address (Internet Protocol address) is a 32/128 bit unique identifier used to identify a device on the internet. Every device has an IP address (Logical and dynamic, can change) and MAC address (physical, doesn't always change).
   
- IPv4 addresses are 32 bits long.
- IPv6 addresses are 128 bits long.
- IP addresses may be assigned dynamically or configured statically. Private IP addresses can be reused on different networks; public IP addresses are used for communication across the public internet.
- A MAC address (Media Access Control address) is a link-layer address used for communication on a local network. It is commonly associated with a network interface. Although MAC addresses are often assigned by the manufacturer, they can sometimes be changed or randomized by software.

Packets commonly include source and destination IP addresses in their IP headers. At the local network layer, frames also contain source and destination MAC addresses.

### 3. Network Protocols and Security Protocols

A **network protocol** is a set of rules that defines how devices communicate and transimit data over a network.

A **security protocol** are specialized set of rules built into network protocols to protect data while it travels, such as encryption, authentication, and integrity checks.

| Category | Examples | Purpose |
|---|---|---|
| Network and application protocols | HTTP, TCP, DNS, SMTP, FTP | Support communication and services across networks. |
| Security protocols and secure alternatives | TLS (used by HTTPS), SSH, IPsec, SFTP, WPA3, DNSSEC | Help protect communications, access, or data integrity. |

Note: These examples operate at different layers and serve different purposes. For example, TCP provides reliable transport, while TLS can secure application data carried over a transport
connection.

### 4. Packet Capture (PCAP)

A packet capture, often called a PCAP, is a file containing packets recorded from network traffic during a particular capture session.

A PCAP is similar to CCTV footage for network activity: it lets an analyst review recorded traffic after it has occurred, including details such as communicating hosts, protocols, ports, and packet contents when those contents are available.

Packet captures are useful for troubleshooting network problems, investigating suspicious activity, and understanding how devices communicate.

### 5. Wireshark

Wireshark is a network traffic analyzer that captures and analyzes data packets moving across a network in real time (where the system and network interface permit it) and analyze previously saved capture files such as PCAPs.

SOC analysts can use Wireshark to investigate suspicious connections, inspect DNS queries, review HTTP traffic, identify unusual communication patterns, and examine network-related indicators of compromise.

### 6. Useful Wireshark Display Filters

The following are examples of display filters. They control which packets are shown in Wireshark; they do not delete other packets from the capture.


| What I am looking for | Filter |
|---|---|
| Name lookups, for example to see what a machine was trying to resolve | `dns` |
| Everything to or from one machine | `ip.addr == 10.10.10.5` |
| Traffic on one port, for example SSH | `tcp.port == 22` |
| Data being sent to a server, such as form submissions | `http.request.method == "POST"` |
| One odd-looking client | `http.user_agent contains "curl"` |
| A word hiding anywhere in the packets | `frame contains "password"` |

Filters can also be combined with `&&` (and) and `||` (or), for example `ip.addr == 10.10.10.5 && http`.


Another example:

``` dns || tcp.port == 22 ```

This displays DNS packets or TCP packets using port 22. 

Investigation tip: A filter helps narrow down the traffic you inspect, but a match is not automatically evidence of malicious activity. Consider the surrounding packets, endpoint context, timestamps, and expected network behavior before drawing a conclusion.

### Quick Revision

- Network traffic: Data sent and received across a network.
- Packet: A unit of data transmitted across a network.
- IP address: A logical address used to identify an interface and
  route IP traffic.
- MAC address: A link-layer address used for communication on a
  local network.
- Protocol: Rules that govern communication between devices.
- PCAP: A file containing captured network packets.
- Wireshark: A tool for capturing and analyzing network packets.
- Display filter: A Wireshark expression used to show packets
  matching specified conditions.
