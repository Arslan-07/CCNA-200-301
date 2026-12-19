# Mini-Lab-02: OSI Model and Encapsulation

## 1. Lab Overview

This practical lab demonstrates how network communication works through the OSI reference model, with a focus on Ethernet communication, ARP, ICMP, and data encapsulation.

Using Cisco Packet Tracer, two PCs are connected through a Cisco 2960 Layer 2 switch. We examine how devices discover MAC addresses, exchange ICMP messages, and communicate over a local area network.

This lab also provides practical insight into how data is encapsulated before transmission and decapsulated at the receiving device.

## 2. Lab Objectives

By completing this lab, we demonstrate how to:

- Understand the seven layers of the OSI reference model.
- Identify the responsibilities of different OSI layers.
- Understand data encapsulation and decapsulation.
- Observe ARP Requests and ARP Replies.
- Understand IPv4-to-MAC address resolution.
- Examine ICMP Echo Request and Echo Reply messages.
- Identify the relationship between Ethernet frames and IP packets.
- Understand how a Layer 2 switch forwards Ethernet frames.
- Verify bidirectional network connectivity using the `ping` command.

## 3. Network Topology

The lab consists of the following devices and connections:

| Device | Quantity | Description |
|---|---:|---|
| PCs | 2 | End devices used for communication |
| Cisco 2960 Switch | 1 | Layer 2 Ethernet switch |
| Copper Straight-Through Cables | 2 | Connect PCs to the switch |

### Network Topology Diagram

![Mini-Lab-02 Network Topology](./Network-Topology.png)

### Physical Connections

| Source Device | Source Interface | Destination Device | Destination Interface |
|---|---|---|---|
| PC-A | FastEthernet0 | Switch0 | FastEthernet0/1 |
| PC-B | FastEthernet0 | Switch0 | FastEthernet0/2 |

Both PCs are connected to the same Layer 2 switch.

No router is required because both PCs belong to the same IPv4 subnet.

## 4. IP Addressing Configuration

Both PCs are configured with static IPv4 addresses.

| Configuration | PC-A | PC-B |
|---|---|---|
| IPv4 Address | 192.168.20.10 | 192.168.20.20 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Prefix Length | /24 | /24 |
| Default Gateway | Not configured | Not configured |

### PC-A IP Configuration

![PC-A IP Configuration](./IP-Configuration-PC-A.png)

### PC-B IP Configuration

![PC-B IP Configuration](./IP-Configuration-PC-B.png)

### Understanding the Subnet

Both devices belong to the following subnet:

`192.168.20.0/24`

| Network Information | Value |
|---|---|
| Network Address | 192.168.20.0 |
| First Usable Address | 192.168.20.1 |
| Last Usable Address | 192.168.20.254 |
| Broadcast Address | 192.168.20.255 |
| Subnet Mask | 255.255.255.0 |

Because both PCs belong to the same subnet, they can communicate directly through the switch without requiring a default gateway.

## 5. Understanding ARP (Address Resolution Protocol)

Before PC-A can send an Ethernet frame to PC-B, it needs to know PC-B's MAC address.

PC-A already knows PC-B's IPv4 address:

`192.168.20.20`

However, it needs the corresponding MAC address to construct the Ethernet frame.

ARP performs this IPv4-to-MAC address resolution.

### 5.1 ARP Request

PC-A sends an ARP Request to discover the MAC address associated with:

`192.168.20.20`

Because PC-A does not initially know PC-B's MAC address, the ARP Request is sent as an Ethernet broadcast frame.

**Destination MAC Address:**

`FFFF.FFFF.FFFF`

The switch receives the frame on FastEthernet0/1 and forwards the broadcast frame through the other relevant ports in the same VLAN, including FastEthernet0/2.

![ARP Request](./ARP-Request.png)

**ARP Request Information:**

| Field | Value |
|---|---|
| Sender IP Address | 192.168.20.10 |
| Sender MAC Address | 000A.413E.4DED |
| Target IP Address | 192.168.20.20 |
| Ethernet Destination MAC | FFFF.FFFF.FFFF |

**Explanation:**

The ARP Request asks which device owns the target IPv4 address and requests that device to identify its MAC address.

### 5.2 ARP Reply

PC-B recognizes that the requested IPv4 address belongs to it.

It responds with an ARP Reply containing its MAC address.

**PC-B MAC Address:**

`0009.7C40.9A2B`

The ARP Reply is sent as a unicast Ethernet frame to PC-A.

![ARP Reply](./ARP-Reply.webp)

**ARP Reply Information:**

| Field | Value |
|---|---|
| Sender IP Address | 192.168.20.20 |
| Sender MAC Address | 0009.7C40.9A2B |
| Target IP Address | 192.168.20.10 |
| Ethernet Destination MAC | 000A.413E.4DED |

**Explanation:**

PC-B provides its MAC address to PC-A. PC-A can now use this MAC address as the destination MAC in Ethernet frames sent to PC-B.

### ARP Key Takeaways

- ARP resolves IPv4 addresses into MAC addresses.
- ARP Requests use Ethernet broadcast delivery.
- ARP Replies are normally sent using unicast delivery.
- ARP is directly encapsulated inside an Ethernet frame.
- ARP is not carried inside an IPv4 packet.

## 6. Understanding ICMP (Internet Control Message Protocol)

After ARP resolution, PC-A knows PC-B's MAC address.

PC-A can now send an ICMP Echo Request to test IP connectivity with PC-B.

ICMP is carried inside IP packets and is commonly used for network diagnostics.

### 6.1 ICMP Echo Request

PC-A sends an ICMP Echo Request toward PC-B.

**Source IPv4 Address:** `192.168.20.10`

**Destination IPv4 Address:** `192.168.20.20`

**ICMP Information:**

| Field | Value |
|---|---|
| ICMP Type | 8 |
| ICMP Code | 0 |
| Message | Echo Request |

![ICMP Echo Request PDU Details](./ICMP-Echo-Request-PDU-Details.webp)

**Explanation:**

ICMP Type 8 identifies an Echo Request. PC-A sends this message to ask PC-B to respond, allowing connectivity to be tested.

### 6.2 ICMP Echo Reply

PC-B receives the Echo Request and responds with an ICMP Echo Reply.

**Source IPv4 Address:** `192.168.20.20`

**Destination IPv4 Address:** `192.168.20.10`

**ICMP Information:**

| Field | Value |
|---|---|
| ICMP Type | 0 |
| ICMP Code | 0 |
| Message | Echo Reply |

![ICMP Echo Reply PDU Details](./ICMP-Echo-Reply-PDU-Details.png)

**Explanation:**

ICMP Type 0 identifies an Echo Reply. PC-B sends this response back to PC-A.

**Important:** ICMP does not use TCP or UDP port numbers. ICMP messages are carried inside IP packets.

## 7. Ping Verification

Connectivity was tested in both directions using the Command Prompt on the PCs in Cisco Packet Tracer.

### 7.1 PC-A to PC-B

**Command:**

```bash
ping 192.168.20.20
```

![Ping Test PC-A to PC-B](./Ping-Test-PC-A-to-PC-B.png)

**Observed Results:**

| Metric | Result |
|---|---:|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| TTL | 128 |
| Minimum RTT | 0 ms |
| Maximum RTT | 0 ms |
| Average RTT | 0 ms |

**Result:** Successful. PC-A received all four replies from PC-B.

### 7.2 PC-B to PC-A

**Command:**

```bash
ping 192.168.20.10
```

![Ping Test PC-B to PC-A](./Ping-Test-PC-B-to-PC-A.png)

**Observed Results:**

| Metric | Result |
|---|---:|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| TTL | 128 |
| Minimum RTT | 0 ms |
| Maximum RTT | 1 ms |
| Average RTT | 0 ms |

**Result:** Successful. PC-B received all four replies from PC-A.

### Connectivity Verification Summary

| Communication Direction | Sent | Received | Packet Loss | Status |
|---|---:|---:|---:|---|
| PC-A → PC-B | 4 | 4 | 0% | Successful |
| PC-B → PC-A | 4 | 4 | 0% | Successful |

Both PCs successfully communicated in both directions with zero packet loss.

## 8. OSI Model: Seven Layers

The OSI model is a seven-layer reference model that helps explain how network communication works.

| Layer | Name | Main Responsibility | Examples |
|---|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, HTTPS, DNS, DHCP, SSH |
| 6 | Presentation | Data representation, encryption and compression | Data formatting, encryption |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end transport and process communication | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Framing and MAC-based local delivery | Ethernet, MAC, ARP |
| 1 | Physical | Transmits raw bits through a physical medium | Copper, Fiber, Radio |

**Note:** The OSI model is a conceptual reference model. Real-world protocols and their functions do not always fit perfectly into one individual OSI layer. For example, TLS provides security functions often associated with the Presentation layer, but its practical implementation operates across the application and transport boundary in common TCP/IP networking.

## 9. Data Encapsulation and Decapsulation

Encapsulation is the process of adding protocol information as data moves down the network stack before transmission.

Decapsulation is the reverse process, in which the receiving device processes the protocol information as data moves up the network stack.

### 9.1 Encapsulation

When data is transmitted, it moves from higher layers toward lower layers.

| Layer | Data Unit | What Happens |
|---|---|---|
| Application | Data | Application creates information |
| Transport | Segment / Datagram | TCP or UDP information is added, when applicable |
| Network | Packet | IP header is added |
| Data Link | Frame | Ethernet header and trailer are added |
| Physical | Bits | Frame is transmitted as physical signals |

**Simplified encapsulation sequence:**

`Data → Segment/Datagram → IP Packet → Ethernet Frame → Bits`

### 9.2 Decapsulation

At the receiving device, the process happens in reverse.

1. Physical layer receives signals and recovers bits.
2. Data Link layer processes the Ethernet frame.
3. Network layer processes the IP packet.
4. Transport layer processes TCP or UDP information, when applicable.
5. Application-layer protocols process the application data.

**Simplified decapsulation sequence:**

`Bits → Ethernet Frame → IP Packet → Segment/Datagram → Data`

**Important Protocol Distinctions:**

- ARP is directly encapsulated inside an Ethernet frame.
- ICMP is carried inside an IP packet.
- TCP and UDP use transport-layer headers and ports.
- Not every network message follows the same TCP/UDP encapsulation path.

## 10. How the Layer 2 Switch Handles Frames

The Cisco 2960 switch operates primarily at OSI Layer 2.

It learns MAC addresses by examining the source MAC address of incoming Ethernet frames and associating those addresses with the ports on which they arrive.

It uses its MAC address table to make forwarding decisions based on destination MAC addresses.

In this lab:

- PC-A is connected to Switch Fa0/1.
- PC-B is connected to Switch Fa0/2.
- The switch learns source MAC addresses.
- It forwards known unicast frames through the appropriate port.
- It floods broadcast frames within the same VLAN, excluding the incoming port.

**Key distinction:**

A Layer 2 switch forwards Ethernet frames using MAC addresses, while a router makes routing decisions using destination IP addresses.

## 11. Important Technical Observations

This lab demonstrates the following networking concepts:

1. Two devices in the same IPv4 subnet can communicate without a router.
2. A Layer 2 switch forwards Ethernet frames using MAC address information.
3. ARP resolves an IPv4 address to a MAC address.
4. ARP Requests use Ethernet broadcast delivery.
5. ARP Replies are normally sent using unicast delivery.
6. ICMP Echo Request uses Type 8, Code 0.
7. ICMP Echo Reply uses Type 0, Code 0.
8. ICMP does not use TCP or UDP ports.
9. Encapsulation adds protocol information before transmission.
10. Decapsulation processes protocol information at the receiving device.
11. Successful ping tests confirm bidirectional IP connectivity between the two PCs.

## 12. Lab Files

| File | Description |
|---|---|
| `Mini-Lab-02.pkt` | Cisco Packet Tracer project file |
| `Network-Topology.png` | Network topology screenshot |
| `IP-Configuration-PC-A.png` | PC-A IP configuration |
| `IP-Configuration-PC-B.png` | PC-B IP configuration |
| `ARP-Request.png` | ARP Request simulation |
| `ARP-Reply.webp` | ARP Reply simulation |
| `ICMP-Echo-Request-PDU-Details.webp` | ICMP Echo Request PDU details |
| `ICMP-Echo-Reply-PDU-Details.png` | ICMP Echo Reply PDU details |
| `Ping-Test-PC-A-to-PC-B.png` | PC-A to PC-B connectivity test |
| `Ping-Test-PC-B-to-PC-A.png` | PC-B to PC-A connectivity test |

## 13. Conclusion

Mini-Lab-02 provided practical experience with the OSI reference model, Ethernet communication, ARP, ICMP, and data encapsulation.

By building a small LAN in Cisco Packet Tracer, we observed how devices use ARP to discover MAC addresses, how Ethernet switches forward frames, and how ICMP verifies IP connectivity.

Both PCs successfully exchanged ping messages in both directions with 0% packet loss.

This practical exercise builds a foundation for understanding Ethernet switching, IPv4 communication, network troubleshooting, and the protocol operations covered throughout the CCNA 200-301 curriculum.

---

**Lab Status:** Completed

**Platform:** Cisco Packet Tracer

**Certification Track:** CCNA 200-301

**Repository:** [CCNA-200-301](https://github.com/Arslan-07/CCNA-200-301)
