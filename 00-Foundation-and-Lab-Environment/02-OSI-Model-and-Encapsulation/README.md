# CCNA 200-301 — OSI Model and Encapsulation

**Understanding Network Communication Through the OSI Reference Model**

---

## 1. Overview

The **OSI (Open Systems Interconnection) Model** is a seven-layer conceptual framework used to understand how data is communicated between network devices.

It divides network communication into individual layers, with each layer performing specific responsibilities and interacting with the layers above and below it.

Understanding the OSI model is essential for learning network protocols, Ethernet communication, IP addressing, data transmission, and network troubleshooting.

This topic explores the seven OSI layers, their responsibilities, protocol operations, data encapsulation, decapsulation, and the relationship between different networking technologies.

The theoretical concepts are supported by a practical Cisco Packet Tracer lab that demonstrates communication between two end devices through a Layer 2 switch.

## 2. Learning Objectives

After completing this topic, you should be able to:

- Understand the purpose and structure of the OSI reference model.
- Identify and explain all seven OSI layers.
- Understand the responsibilities of each layer.
- Identify common protocols and technologies associated with different layers.
- Understand how data moves through the networking layers.
- Explain data encapsulation and decapsulation.
- Identify Protocol Data Units (PDUs) at different layers.
- Understand the relationship between Ethernet frames and IP packets.
- Explain the role of ARP in IPv4-to-MAC address resolution.
- Understand how ICMP messages are carried inside IP packets.
- Explain how Layer 2 switches forward Ethernet frames.
- Analyze network communication using Cisco Packet Tracer Simulation Mode.

## 3. The Seven Layers of the OSI Model

The OSI reference model consists of seven layers.

| Layer | Name | Primary Responsibility | Examples |
|---|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, HTTPS, DNS, DHCP, SSH |
| 6 | Presentation | Data representation, encryption, and compression | Data formatting, encryption |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end transport and process communication | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Framing and MAC-based local delivery | Ethernet, MAC addressing |
| 1 | Physical | Transmits raw bits through a physical medium | Copper, Fiber, Radio |

### 3.1 Application Layer — Layer 7

The Application layer provides network services to applications and enables applications to access network communication functions.

Examples:

- HTTP — Web communication.
- HTTPS — Secure web communication.
- DNS — Domain name resolution.
- DHCP — Automatic IP configuration.
- SSH — Secure remote access.

### 3.2 Presentation Layer — Layer 6

The Presentation layer deals with how data is represented and understood between communicating systems.

Its responsibilities include:

- Data formatting.
- Data translation.
- Encryption and decryption.
- Compression and decompression.

### 3.3 Session Layer — Layer 5

The Session layer establishes, manages, and terminates communication sessions between applications.

Its responsibilities include:

- Session establishment.
- Session management.
- Session termination.
- Coordination of communication exchanges.

### 3.4 Transport Layer — Layer 4

The Transport layer provides end-to-end transport between communicating devices.

Its responsibilities include:

- Segmentation and reassembly.
- Transport-level communication.
- Port addressing.
- Reliability and flow control where supported by the transport protocol.

Common protocols:

- TCP — Transmission Control Protocol.
- UDP — User Datagram Protocol.

### 3.5 Network Layer — Layer 3

The Network layer handles logical addressing and routing between different networks.

Its responsibilities include:

- IPv4 and IPv6 addressing.
- Packet forwarding between networks.
- Path selection through routing.
- Logical network identification.

Common protocols include IPv4, IPv6, and ICMP.

### 3.6 Data Link Layer — Layer 2

The Data Link layer provides communication over a local network link.

Its responsibilities include:

- Ethernet framing.
- MAC addressing.
- Frame delivery.
- Error detection through frame checks.

Ethernet switches primarily operate at this layer and use MAC address tables to make frame-forwarding decisions.

ARP is an IPv4 address-resolution protocol that operates across the Layer 2 and Layer 3 boundary. On Ethernet networks, ARP messages are carried directly inside Ethernet frames.

### 3.7 Physical Layer — Layer 1

The Physical layer transmits raw bits through the physical communication medium.

Examples include:

- Copper Ethernet cables.
- Fiber-optic cables.
- Wireless radio signals.
- Physical network interfaces and transmission components.

## 4. Data Encapsulation and Decapsulation

### 4.1 Data Encapsulation

Encapsulation is the process of adding protocol information as data moves down the networking stack before transmission.

Each layer performs its own function and may add a header or other protocol information.

| Layer | Protocol Data Unit (PDU) | Operation |
|---|---|---|
| Application | Data | Application creates information |
| Transport | Segment / Datagram | TCP or UDP information is added, when applicable |
| Network | Packet | IP header is added |
| Data Link | Frame | Ethernet header and trailer are added |
| Physical | Bits | Frame is transmitted as physical signals |

**Simplified encapsulation sequence:**

`Data → Segment/Datagram → IP Packet → Ethernet Frame → Bits`

### 4.2 Data Decapsulation

Decapsulation is the reverse process. The receiving device processes protocol information as data moves up the networking stack.

The receiving device:

1. Receives physical signals and recovers bits.
2. Processes the Ethernet frame at the Data Link layer.
3. Processes the IP packet at the Network layer.
4. Processes TCP or UDP information at the Transport layer, when applicable.
5. Delivers the resulting data to the appropriate application-layer protocol.

**Simplified decapsulation sequence:**

`Bits → Ethernet Frame → IP Packet → Segment/Datagram → Data`

### 4.3 Important Protocol Distinctions

Different network protocols follow different encapsulation paths:

- ARP is directly encapsulated inside an Ethernet frame.
- ICMP is carried inside an IP packet.
- TCP and UDP use transport-layer headers and port numbers.
- Not every network message follows the same TCP/UDP encapsulation path.

## 5. Understanding ARP and ICMP in Network Communication

### 5.1 Address Resolution Protocol (ARP)

ARP resolves an IPv4 address into its corresponding MAC address on an Ethernet network.

For example, when PC-A needs to communicate with PC-B on the same subnet, it must discover PC-B's MAC address before constructing the Ethernet frame.

ARP communication normally involves:

- **ARP Request:** Broadcast message asking which device owns a particular IPv4 address.
- **ARP Reply:** Normally a unicast response containing the requested MAC address.

ARP is important because IPv4 communication over Ethernet requires the appropriate destination MAC address for local frame delivery.

### 5.2 Internet Control Message Protocol (ICMP)

ICMP is a network-layer control and diagnostic protocol carried inside IP packets.

It is commonly used for network troubleshooting and connectivity testing.

Common ICMP messages demonstrated in this topic:

| Message | ICMP Type | ICMP Code |
|---|---:|---:|
| Echo Request | 8 | 0 |
| Echo Reply | 0 | 0 |

The `ping` command uses ICMP Echo Request and Echo Reply messages to test IP connectivity.

**Important:** ICMP does not use TCP or UDP port numbers.

## 6. Layer 2 Switching and Ethernet Frames

A Layer 2 Ethernet switch forwards frames using MAC address information.

Its basic operations include:

- Learning source MAC addresses from incoming frames.
- Associating learned MAC addresses with switch ports.
- Maintaining a MAC address table.
- Forwarding known unicast frames through the appropriate port.
- Flooding broadcast frames within the same VLAN, excluding the incoming port.

A Layer 2 switch makes forwarding decisions using destination MAC addresses.

A router, in contrast, makes routing decisions using destination IP addresses.

Understanding this difference is important for learning how communication works within a local network and between different IP networks.

## 7. Practical Implementation — Mini-Lab-02

The theoretical concepts in this topic are demonstrated through a Cisco Packet Tracer implementation.

**Mini-Lab-02: OSI Model and Encapsulation**

The lab uses:

- Two end devices: PC-A and PC-B.
- One Cisco 2960 Layer 2 switch.
- Copper Straight-Through connections.
- Static IPv4 addressing.

### IPv4 Addressing

| Configuration | PC-A | PC-B |
|---|---|---|
| IPv4 Address | `192.168.20.10` | `192.168.20.20` |
| Subnet Mask | `255.255.255.0` | `255.255.255.0` |
| Prefix Length | `/24` | `/24` |
| Default Gateway | Not configured | Not configured |

Both PCs belong to the same subnet:

`192.168.20.0/24`

Therefore, they can communicate directly through the Layer 2 switch without requiring a router.

### Practical Activities

The lab demonstrates:

1. Building a basic LAN topology.
2. Configuring IPv4 addresses on both PCs.
3. Observing ARP Request and ARP Reply messages.
4. Examining ICMP Echo Request and Echo Reply PDUs.
5. Understanding Ethernet frame delivery.
6. Observing Layer 2 switch forwarding behavior.
7. Verifying connectivity in both directions using `ping`.

### Practical Verification Results

| Communication Direction | Packets Sent | Packets Received | Packet Loss |
|---|---:|---:|---:|
| PC-A → PC-B | 4 | 4 | 0% |
| PC-B → PC-A | 4 | 4 | 0% |

Both devices successfully communicated in both directions with zero packet loss.

[Open Mini-Lab-02](Mini-Lab-02/)

## 8. Important CCNA Concepts

The following concepts are particularly important when studying the OSI model:

- The OSI model contains seven layers.
- Each layer performs specific networking functions.
- Encapsulation occurs as data moves down the networking stack.
- Decapsulation occurs as data moves up the receiving stack.
- Transport-layer PDUs are commonly called segments for TCP and datagrams for UDP.
- IP packets carry information across networks.
- Ethernet frames provide local network delivery.
- MAC addresses identify network interfaces at the Data Link layer.
- IP addresses provide logical addressing.
- ARP resolves IPv4 addresses into MAC addresses.
- ICMP is carried inside IP packets.
- ICMP Echo Request uses Type 8, Code 0.
- ICMP Echo Reply uses Type 0, Code 0.
- Layer 2 switches forward Ethernet frames using MAC addresses.
- Routers forward packets between networks using IP addressing and routing information.

## 9. Learning and Documentation Structure

This topic is organized into two parts:

| Directory / File | Purpose |
|---|---|
| `README.md` | Theoretical concepts and explanations |
| `Mini-Lab-02/` | Practical Packet Tracer implementation |
| `Mini-Lab-02/README.md` | Detailed practical documentation |
| `Mini-Lab-02/Mini-Lab-02.pkt` | Cisco Packet Tracer project |
| `Mini-Lab-02/*.png` / `*.webp` | Supporting screenshots and evidence |

The practical documentation includes network topology, IP configuration, ARP analysis, ICMP PDU details, connectivity tests, and observed results.

## 10. Conclusion

The OSI Model and Encapsulation topic establishes an essential understanding of how network communication is structured and processed.

By studying the seven OSI layers, encapsulation, decapsulation, ARP, ICMP, and Ethernet switching, learners develop a clearer understanding of how information travels between network devices.

The accompanying Cisco Packet Tracer lab reinforces these concepts through practical network configuration, simulation analysis, and connectivity verification.

**Understanding how data moves through the networking layers is a fundamental step toward becoming a capable network engineer.**

---

**Certification Track:** Cisco CCNA 200-301  
**Topic:** 02 — OSI Model and Encapsulation  
**Practical Lab:** Mini-Lab-02  
**Platform:** Cisco Packet Tracer  
**Repository:** CCNA-200-301
