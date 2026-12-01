# 02 — Networking

## Overview

Networking is the foundation of modern digital communication and cybersecurity. Computers, mobile devices, servers, cloud services, Internet of Things devices, and operational technology systems communicate through interconnected networks.

This section explains how networks function, how data is transmitted, how devices are addressed and routed, and how network information is observed and secured.

Networking knowledge helps cybersecurity learners:

- Understand network traffic
- Identify exposed services
- Analyze security events
- Investigate incidents
- Configure segmentation
- Troubleshoot connectivity
- Perform authorized security assessments
- Protect cloud, enterprise, IoT, wireless, and industrial networks
- Communicate effectively with network and system engineers

## Learning Goals

After completing this section, learners should be able to:

- Explain common network types and architectures
- Describe the OSI and TCP/IP models
- Identify network devices and their responsibilities
- Understand MAC and IP addressing
- Calculate IPv4 subnets
- Explain basic IPv6 concepts
- Distinguish between switching and routing
- Describe DNS, DHCP, TCP, UDP, and ICMP
- Explain VLAN, firewall, and segmentation concepts
- Recognize common network attacks and defensive controls
- Capture and analyze network traffic
- Use basic network troubleshooting methods
- Apply networking concepts to cybersecurity tasks

## Prerequisites

Recommended prior knowledge:

- Basic computer terminology
- Basic cybersecurity concepts
- Understanding of devices, operating systems, and applications
- Familiarity with Markdown
- Basic command-line knowledge
- An introductory understanding of IP addresses and protocols

The section begins with fundamentals and progresses from local network concepts to routing, security, monitoring, and troubleshooting.

## Learning Sequence

### 2.1 — Networking Fundamentals

- What a computer network is
- LAN, WAN, MAN, PAN, and WLAN
- Client-server and peer-to-peer architectures
- Network topologies
- Switches, routers, hubs, bridges, gateways, and access points
- MAC addresses and IP addresses
- Ports and protocols
- Network interfaces and frames
- Basic connectivity

### 2.2 — Network Models and Protocols

- OSI model
- TCP/IP model
- Encapsulation and de-encapsulation
- Protocol data units
- Ethernet
- ARP
- ICMP
- TCP
- UDP
- Protocol comparisons

### 2.3 — IP Addressing and Subnetting

- IPv4 addressing
- IPv4 address classes and modern CIDR usage
- Private and public addresses
- Subnet masks
- Network and broadcast addresses
- Subnetting and supernetting
- Static and dynamic addressing
- IPv6 fundamentals
- NAT and PAT
- Routing and gateway concepts

### 2.4 — Switching and Routing

- Ethernet switching
- MAC address tables
- VLANs
- Trunking
- Inter-VLAN routing
- Spanning Tree Protocol
- Routing tables
- Static routes
- Dynamic routing concepts
- Network segmentation
- Common switching and routing failures

### 2.5 — Network Services

- DNS
- DHCP
- HTTP and HTTPS
- SSH
- FTP and secure alternatives
- Email protocols
- Remote administration
- Service discovery
- Time synchronization
- Common service dependencies

### 2.6 — Network Security

- Firewalls
- Stateful and stateless filtering
- Intrusion detection and prevention
- VPNs
- Network access control
- Zero Trust networking
- Secure network design
- Wireless security
- Segmentation and least privilege
- Secure management and control-plane security

### 2.7 — Network Monitoring and Analysis

- Packet capture
- Wireshark
- tcpdump
- Protocol analysis
- Baseline network behavior
- Traffic-flow analysis
- Log correlation
- Suspicious traffic patterns
- Indicators of compromise
- Secure evidence collection

### 2.8 — Network Troubleshooting

- A structured troubleshooting methodology
- Physical and data-link checks
- IP configuration checks
- Routing checks
- DNS and DHCP troubleshooting
- Port and service checks
- Packet-loss analysis
- Latency and throughput
- Ping, traceroute, and trace route variants
- Logs and monitoring
- Common network-failure scenarios

### 2.9 — Networking for Cybersecurity

- Network attack surfaces
- Reconnaissance
- Password and authentication attacks
- Denial-of-service concepts
- ARP-based attacks
- DNS attacks
- Session and protocol attacks
- Wireless attacks
- Cloud and virtual-network security
- OT and industrial network security
- Defensive monitoring and response

## Topic Structure

Each micro-topic should include:

- A clear title and learning objective
- Overview and definitions
- Technical details
- Examples
- Security implications
- Diagrams or tables where useful
- Common misconceptions
- Troubleshooting or architecture considerations
- Key takeaways
- References and further reading
- Document metadata

Quizzes and practical labs should be added after the concept articles are complete.

## Practical Learning Approach

Networking should be learned through observation and controlled experimentation.

Recommended practice environments include:

- Virtual machines
- Network simulators
- Packet-analysis exercises
- Small isolated virtual networks
- Container-based laboratories
- Personal lab switches or routers
- Packet-capture files
- Authorized training platforms

Example beginner activities include:

- Identifying network interfaces
- Viewing IP configuration
- Testing local connectivity
- Tracing network paths
- Capturing DNS traffic
- Viewing HTTP and HTTPS behavior
- Building a small VLAN exercise
- Configuring a virtual router
- Analyzing TCP handshakes
- Identifying normal and abnormal traffic

## Lab Safety and Authorization

Only perform network scanning, monitoring, exploitation, or testing in environments that you are authorized to use.

Follow these rules:

- Use isolated virtual or dedicated lab networks.
- Obtain written or explicit permission before testing another system.
- Do not scan public addresses or production systems without authorization.
- Use approved tools and legal practice platforms.
- Avoid disrupting operational, cloud, industrial, or critical systems.
- Protect captured traffic because packet captures may contain credentials or personal data.
- Follow organizational handling, retention, and deletion requirements.
- Stop testing if a system shows unexpected instability or unsafe behavior.

## Core Tools

This section may introduce the following tools:

- `ping`
- `traceroute`
- `tracert`
- `ip`
- `ipconfig`
- `ifconfig`
- `nslookup`
- `dig`
- `tcpdump`
- Wireshark
- Nmap
- SSH
- Netcat
- Route and network diagnostic utilities
- A virtualized network or network simulator

Tool usage should be paired with concepts and authorization requirements. A tool does not establish whether traffic or activity is legitimate or malicious.

## Cybersecurity Applications

Networking knowledge supports:

- Security architecture
- Threat modelling
- Intrusion detection
- Incident response
- Digital forensics
- Penetration testing
- Cloud security
- Wireless security
- IoT security
- OT and industrial security
- Mobile and telecom security
- Zero Trust implementation
- Network operations
- Security monitoring
- Security assurance

## Suggested Completion Standards

Before a micro-topic is published:

- Verify technical accuracy
- Confirm that examples match standard networking behavior
- Separate educational assumptions from platform-specific behavior
- Include IPv4 and, where relevant, IPv6
- Distinguish routing, switching, and address-resolution concepts
- Explain both normal operation and security implications
- Use diagrams or tables only when they improve clarity
- Provide references to current authoritative sources
- Review commands and commands’ operating-system assumptions
- Check all links and filenames
- Ensure the README accurately represents the current progress

## Key Takeaways

1. Computer networking provides the communication foundation for cybersecurity.
2. Networks consist of devices, links, protocols, addresses, services, and configuration.
3. The OSI and TCP/IP models help explain networking concepts and troubleshooting.
4. IP addressing, switching, and routing determine how traffic moves.
5. DNS, DHCP, and supporting protocols enable normal network operation.
6. Segmentation, firewalling, authentication, and monitoring reduce network risk.
7. Packet analysis and structured troubleshooting help identify faults and attacks.
8. Networking labs must be performed only in authorized and controlled environments.

## References and Further Reading

1. NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29  
   https://doi.org/10.6028/NIST.CSWP.29

2. RFC 1122 — Requirements for Internet Hosts — Communication Layers  
   https://www.rfc-editor.org/rfc/rfc1122

3. RFC 791 — Internet Protocol  
   https://www.rfc-editor.org/rfc/rfc791

4. RFC 8200 — Internet Protocol, Version 6 (IPv6) Specification  
   https://www.rfc-editor.org/rfc/rfc8200

5. IEEE 802.3 — Ethernet  
   https://standards.ieee.org/ieee/802.3/2022/

### Reference-Use Note

Networking terminology, protocol behavior, platform capabilities, and vendor implementations vary. Examples in this section provide foundational education and should be tested against the relevant standards and the system under study.

---

## Document Metadata

- **Domain:** 02 — Networking
- **Section level:** Domain overview
- **Primary learning model:** Concepts, protocols, architecture, analysis, and troubleshooting
- **Intended audience:** Learners, network engineers, security practitioners, and architects
- **Completion status:** Initial draft — review and expansion
- **Cyber Security Spectrum by Nityashree**
- **From networking fundamentals to advanced cybersecurity engineering**
```