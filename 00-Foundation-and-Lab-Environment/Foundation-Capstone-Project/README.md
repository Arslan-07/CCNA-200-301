# Foundation Capstone Project — #AYK Technologies

An integrated, real-world networking project designed to apply, implement, verify, analyze, and troubleshoot the six foundational networking topics covered in the **Cisco CCNA 200-301** learning path.

This project transforms theoretical networking knowledge into a practical business network implementation using **Cisco Packet Tracer, draw.io, network device configurations, CLI verification, and technical documentation**.

---

## Project Navigation

1. [CCNA-200-301 Repository](https://github.com/Arslan-07/CCNA-200-301/tree/main)
2. [00-Foundation-and-Lab-Environment](https://github.com/Arslan-07/CCNA-200-301/tree/main/00-Foundation-and-Lab-Environment)

---

## 1. Project Overview

The Foundation Capstone Project simulates the design and implementation of a small business network for a fictional technology company named **#AYK Technologies**.

The company requires a reliable office network that connects its Administration Department, IT Department, local server, and wireless users.

The project brings together the six completed Foundation topics into one integrated network environment.

Rather than studying each networking concept independently, this project demonstrates how these concepts work together in a practical network.

### Business Scenario

#AYK Technologies operates a single-floor office containing four functional areas:

- Administration Department
- IT Department
- Network & Server Room
- Common Office Area

The company needs wired and wireless connectivity, communication between two IP networks, access to an internal company portal, and a structured approach to network verification and troubleshooting.

---

## 2. Project Objectives

The primary objectives are to:

- Design a practical small-business network based on real-world requirements.
- Apply networking fundamentals to a complete office network.
- Understand OSI layers, encapsulation, decapsulation, and data transmission.
- Examine Ethernet frames and MAC address learning and forwarding.
- Analyze ARP request/reply processes and ICMP communication.
- Configure and verify basic router, switch, server, and wireless access point connectivity.
- Implement static IPv4 addressing across two separate LANs.
- Establish communication between the two networks through a router.
- Deploy a wireless laptop through a wireless access point.
- Host an internal HTTP company portal on a local server.
- Measure network response time and packet loss.
- Identify, troubleshoot, and document common network connectivity problems.
- Maintain professional network diagrams, configurations, and verification evidence.

---

## 3. Network Requirements

### 3.1 Business Requirements

The proposed network must provide:

| Requirement | Description |
|---|---|
| Administration Connectivity | Connect three Administration desktop PCs. |
| IT Connectivity | Connect three IT desktop PCs. |
| Inter-Network Communication | Enable communication between Administration and IT LANs. |
| Internal Server | Provide an internal HTTP company portal. |
| Wireless Connectivity | Connect a laptop through a wireless access point. |
| Network Infrastructure | Use a router and two switches to provide connectivity. |
| Network Verification | Verify addressing, connectivity, ARP, MAC learning, and ICMP communication. |
| Troubleshooting | Identify and resolve common network configuration and connectivity issues. |

### 3.2 Technical Requirements

- Two separate IPv4 LANs.
- Static IPv4 addressing.
- A router connecting both LANs.
- Two Ethernet switches.
- One wireless access point.
- One internal server.
- Wired and wireless endpoint connectivity.
- Basic inter-network routing.
- HTTP-based access to the internal company portal.

---

## 4. Network Architecture

The proposed network consists of two separate IP networks connected through a central router.

### LAN 1 — Administration Network

- Network: `192.168.10.0/24`
- Default Gateway: `192.168.10.1`
- Connected Switch: `SW-A`
- Endpoints: Three Administration PCs.

### LAN 2 — IT, Server & Wireless Network

- Network: `192.168.20.0/24`
- Default Gateway: `192.168.20.1`
- Connected Switch: `SW-B`
- Endpoints: Three IT PCs, one server, one wireless access point, and one wireless laptop.

### Network Design Principles

- Administration and IT devices operate in separate IP networks.
- Router `R1` provides communication between both LANs.
- Switch `SW-A` provides wired connectivity for Administration devices.
- Switch `SW-B` provides wired connectivity for IT devices, the server, and the wireless access point.
- `AP-1` provides wireless connectivity to `LAPTOP-W1`.
- The server remains within the IT LAN rather than using a separate subnet.
- Static IPv4 addressing is used throughout the initial implementation.

---

## 5. IP Addressing Plan

All devices use a `/24` subnet mask (`255.255.255.0`).

### 5.1 Administration LAN

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | — |
| PC-ADM-01 | FastEthernet0 | 192.168.10.11 | 192.168.10.1 |
| PC-ADM-02 | FastEthernet0 | 192.168.10.12 | 192.168.10.1 |
| PC-ADM-03 | FastEthernet0 | 192.168.10.13 | 192.168.10.1 |

### 5.2 IT, Server & Wireless LAN

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| R1 | G0/1 | 192.168.20.1 | — |
| AP-1 | Management Interface | 192.168.20.2 | 192.168.20.1 |
| SRV-1 | FastEthernet0 | 192.168.20.10 | 192.168.20.1 |
| PC-IT-01 | FastEthernet0 | 192.168.20.11 | 192.168.20.1 |
| PC-IT-02 | FastEthernet0 | 192.168.20.12 | 192.168.20.1 |
| PC-IT-03 | FastEthernet0 | 192.168.20.13 | 192.168.20.1 |
| LAPTOP-W1 | Wireless0 | 192.168.20.20 | 192.168.20.1 |

**Addressing Note:** The access point's management address is assigned within the IT LAN. Switch management IP addresses are outside the initial implementation scope.

---

## 6. Network Topology

The project includes two complementary network diagrams.

### 6.1 Physical Floor Layout

Shows the office layout, departmental areas, network/server room, common office area, and physical placement of network devices.

File: `AYK-Physical-Floor-Layout.png`

### 6.2 Logical Network Topology

Shows network devices, wired and wireless connections, IP networks, router interfaces, and communication paths.

File: `AYK-Logical-Network-Topology.png`

Editable source file: `AYK-Network-Design.drawio`

The editable draw.io file contains both physical and logical topology pages.

---

## 7. Foundation Topics Integration

This capstone integrates all six completed Foundation topics.

| Foundation Topic | Practical Application |
|---|---|
| 01 — Networking Fundamentals | Business network design, LAN separation, IP addressing, and endpoint communication. |
| 02 — OSI Model & Encapsulation | Analyze packet transmission, OSI layers, encapsulation, decapsulation, and PDUs. |
| 03 — Ethernet & MAC Addressing | Examine Ethernet frames, source/destination MAC addresses, MAC learning, and switch forwarding. |
| 04 — ARP & ICMP | Analyze ARP requests/replies, ARP cache, ICMP Echo Requests, and Echo Replies. |
| 05 — Network Performance | Measure RTT, observe packet loss, compare connectivity results, and understand ping limitations. |
| 06 — Network Devices & Components | Implement and examine router, switches, wireless access point, server, PCs, and laptop. |

Each topic will be applied practically through implementation, verification, analysis, and troubleshooting.

---

## 8. Implementation Scope

The project will be implemented in Cisco Packet Tracer.

### 8.1 Network Device Implementation

- Configure router hostname and basic operational settings.
- Configure router interfaces and IPv4 addresses.
- Configure interface descriptions where appropriate.
- Verify interface status and IP configuration.
- Establish connectivity through both switches.
- Configure static IPv4 addresses on all endpoints.
- Verify default gateway settings.
- Configure the wireless access point and wireless client.

### 8.2 Internal Server Implementation

- Configure the server's static IPv4 address.
- Enable the HTTP service.
- Create a basic internal company portal.
- Access the portal from authorized network endpoints through the simulated network.

### 8.3 Wireless Implementation

- Configure the wireless network SSID.
- Configure WPA2-PSK authentication.
- Connect the wireless laptop to the access point.
- Assign its static IPv4 configuration.
- Verify wireless connectivity and communication with the IT LAN.

---

## 9. Protocol Analysis

This section examines how data moves through the implemented network.

The analysis will include:

- OSI model operation during endpoint communication.
- Encapsulation and decapsulation.
- Ethernet frame structure and MAC addressing.
- Switch MAC address learning and forwarding decisions.
- ARP request and reply processes.
- ARP cache inspection.
- ICMP Echo Request and Echo Reply communication.
- Same-LAN and inter-LAN communication.
- Packet Tracer Simulation Mode and PDU inspection.

The purpose is to understand not only whether communication succeeds, but also how and why it succeeds.

---

## 10. Testing & Troubleshooting

The network will undergo systematic connectivity and fault-isolation testing.

### 10.1 Planned Verification

| Test | Purpose |
|---|---|
| IP Configuration | Verify IPv4 addresses, subnet masks, and gateways. |
| Interface Status | Verify router interface operational status. |
| Same-LAN Ping | Test communication between devices in the same LAN. |
| Inter-LAN Ping | Verify routing between Administration and IT networks. |
| ARP Inspection | Verify IP-to-MAC address resolution. |
| MAC Table Inspection | Verify switch MAC learning and forwarding. |
| Wireless Connectivity | Verify laptop association and network communication. |
| HTTP Access | Verify access to the internal company portal. |
| Performance Testing | Observe RTT and packet loss during connectivity tests. |

### 10.2 Troubleshooting Scenarios

The following faults will be introduced individually and investigated:

- Incorrect IPv4 address.
- Incorrect subnet mask.
- Incorrect default gateway.
- Disconnected Ethernet cable.
- Router interface shutdown.
- Wireless authentication failure.
- Incorrect wireless network configuration.

Each troubleshooting exercise will document:

1. Fault introduced.
2. Observable symptoms.
3. Diagnostic commands or tests.
4. Root cause.
5. Corrective action.
6. Verification after the fix.

---

## 11. Verification Evidence

The project will maintain technical evidence to support implementation and testing results.

Expected evidence includes:

- Physical and logical network diagrams.
- Packet Tracer network topology.
- Device configuration outputs.
- IPv4 configuration verification.
- Router interface status.
- Connectivity test results.
- ARP table outputs.
- Switch MAC address table outputs.
- ICMP and PDU analysis.
- Wireless connectivity evidence.
- Internal HTTP portal access.
- Troubleshooting before-and-after results.
- Network performance observations.

All evidence will be organized into the relevant project directories.

---

## 12. Project Directory Structure

```text
Foundation-Capstone-Project/
│
├── README.md
│
├── 01-Business-Requirements/
│
├── 02-Network-Design/
│   ├── Physical-Topology/
│   └── Logical-Topology/
│
├── 03-IP-Addressing-Plan/
│
├── 04-Network-Implementation/
│
├── 05-Protocol-Analysis/
│
├── 06-Wireless-Implementation/
│
├── 07-Testing-and-Troubleshooting/
│
├── 08-Verification-Evidence/
│
├── 09-Device-Configurations/
│
└── 10-Packet-Tracer/
```

---

## 13. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network implementation, simulation, and testing. |
| draw.io | Physical and logical network diagrams. |
| Cisco IOS CLI | Router configuration and verification. |
| Packet Tracer PC CLI | Endpoint IP configuration and connectivity testing. |
| Git & GitHub | Version control, project organization, and documentation. |
| HTTP | Internal company portal access. |
| Ethernet | Wired network connectivity. |
| Wi-Fi | Wireless client connectivity. |
| IPv4 | Network addressing and communication. |

---

## 14. Expected Project Outcomes

Upon completion, this project will demonstrate the ability to:

- Translate business requirements into a practical network design.
- Build a small-business network using Cisco Packet Tracer.
- Apply foundational networking concepts in an integrated environment.
- Understand communication across OSI layers.
- Analyze Ethernet, MAC addressing, ARP, and ICMP behavior.
- Configure basic network devices and endpoint addressing.
- Establish wired, wireless, and inter-network connectivity.
- Verify network operation using appropriate CLI commands and tests.
- Identify network faults and apply systematic troubleshooting.
- Produce professional network diagrams and technical documentation.
- Explain network behavior using actual implementation and verification evidence.

---

## 15. Project Scope & Limitations

This capstone focuses specifically on the six completed Foundation topics.

The initial implementation does not include:

- VLAN configuration.
- Dynamic routing protocols.
- DHCP services.
- DNS services.
- Advanced enterprise network security.
- Multi-site WAN connectivity.
- Advanced network automation.

These subjects can be incorporated into future projects after their respective CCNA topics have been studied.

---

## 16. Project Status

<em>Work in progress — implementation and documentation will be updated as each project phase is completed.</em>

| Phase | Description | Status |
|---|---|---|
| 01 | Business Requirements | Planned |
| 02 | Network Design & Topology | Diagrams Prepared |
| 03 | IP Addressing Plan | Defined |
| 04 | Network Implementation | Pending |
| 05 | Protocol Analysis | Pending |
| 06 | Wireless Implementation | Pending |
| 07 | Testing & Troubleshooting | Pending |
| 08 | Verification Evidence | Pending |
| 09 | Device Configurations | Pending |
| 10 | Packet Tracer Project | Pending |

---

## 17. Final Note

This Foundation Capstone Project represents the transition from studying individual networking concepts to applying them together in a practical business network.

The objective is not simply to build a working network, but to understand its architecture, explain its behavior, verify its operation, identify faults, and troubleshoot problems using a structured technical approach.

**Designed and documented as part of the CCNA 200-301 learning journey.**
