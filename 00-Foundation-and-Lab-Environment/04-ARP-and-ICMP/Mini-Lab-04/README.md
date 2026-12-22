# Mini-Lab-04 — ARP and ICMP: Theory, Packet Analysis & Practical Implementation

## Table of Contents

- [Introduction](#1-introduction)
- [Part 1 — Theoretical Foundation](#2-part-1--theoretical-foundation)
  - [ARP Fundamentals](#21-arp-fundamentals)
  - [How ARP Works](#22-how-arp-works)
  - [ARP Request vs ARP Reply](#23-arp-request-vs-arp-reply)
  - [Broadcast vs Unicast](#24-broadcast-vs-unicast)
  - [ARP Cache](#25-arp-cache)
  - [ARP Cache vs Switch MAC Address Table](#26-arp-cache-vs-switch-mac-address-table)
  - [ARP and Different Networks](#27-arp-and-different-networks)
  - [ICMP Fundamentals](#28-icmp-fundamentals)
  - [ICMP Message Types and Codes](#29-icmp-message-types-and-codes)
  - [Ping and Network Troubleshooting](#210-ping-and-network-troubleshooting)
  - [ARP and ICMP Encapsulation](#211-arp-and-icmp-encapsulation)
  - [Complete ARP and ICMP Communication Flow](#212-complete-arp-and-icmp-communication-flow)
- [Part 2 — Practical Implementation](#3-part-2--practical-implementation)
  - [Lab Objectives](#31-lab-objectives)
  - [Network Topology](#32-network-topology)
  - [IP and MAC Configuration](#33-ip-and-mac-configuration)
  - [Connectivity Testing](#34-connectivity-testing)
  - [ARP Cache Inspection](#35-arp-cache-inspection)
  - [Switch MAC Address Table](#36-switch-mac-address-table)
  - [Clearing ARP Cache](#37-clearing-arp-cache)
  - [ARP Request Analysis](#38-arp-request-analysis)
  - [Switch Broadcast Flooding](#39-switch-broadcast-flooding)
  - [ARP Reply Analysis](#310-arp-reply-analysis)
  - [ICMP Packet Analysis](#311-icmp-packet-analysis)
  - [ARP Cache After Resolution](#312-arp-cache-after-resolution)
  - [ARP Cache Hit Experiment](#313-arp-cache-hit-experiment)
  - [Commands Reference](#314-commands-reference)
  - [Final Observations](#315-final-observations)
  - [Learning Outcomes](#316-learning-outcomes)
  - [Lab Conclusion](#317-lab-conclusion)

---

# 1. Introduction

The Address Resolution Protocol (ARP) and Internet Control Message Protocol (ICMP) are important components of IPv4 networking.

ARP helps a device discover the MAC address associated with an IPv4 address on a local network. ICMP provides network-layer control and diagnostic messages, including the Echo Request and Echo Reply messages used by the `ping` command.

In this mini-lab, we first study the theoretical concepts behind ARP and ICMP and then verify their behavior through practical experiments in Cisco Packet Tracer.

The practical work includes:

- Configuring four PCs in the same IPv4 subnet.
- Testing connectivity using ICMP.
- Inspecting ARP cache entries.
- Examining the switch MAC address table.
- Clearing the ARP cache and generating a fresh ARP Request.
- Observing broadcast flooding on a Layer 2 switch.
- Inspecting ARP Request and Reply packets.
- Analyzing ICMP Echo Request and Echo Reply packets.
- Verifying communication using an existing ARP cache entry.

# 2. Part 1 — Theoretical Foundation

This section covers the concepts studied before performing the practical lab.

## 2.1 ARP Fundamentals

**ARP (Address Resolution Protocol)** is used in IPv4 networks to discover the MAC address associated with a known IPv4 address on the local network.

A device needs both IP and MAC addressing information to deliver an IPv4 packet over an Ethernet network.

- IP address identifies the network-layer source and destination.
- MAC address identifies the local Ethernet frame's source and destination interfaces.

### Why Do We Need ARP?

Suppose PC0 wants to communicate with PC1.

| Device | IPv4 Address | MAC Address |
|---|---|---|
| PC0 | 192.168.40.40 | 0010.1113.5004 |
| PC1 | 192.168.40.41 | 000C.CF91.9BED |

PC0 knows PC1's IPv4 address but does not initially know its MAC address.

ARP resolves this information:

`192.168.40.41 → 000C.CF91.9BED`

Once the MAC address is known, PC0 can construct an Ethernet frame addressed to PC1.

### Important Points

- ARP is associated with IPv4 address resolution.
- ARP Requests are normally broadcast.
- ARP Replies are normally unicast.
- ARP maintains IP-to-MAC mappings in an ARP cache.
- ARP is not carried inside an IPv4 packet.
- Ethernet uses EtherType `0x0806` to identify ARP.

## 2.2 How ARP Works

ARP resolution normally follows these steps:

1. A device checks its ARP cache for the destination IPv4 address.
2. If a valid entry exists, it uses the stored MAC address.
3. If no valid entry exists, it generates an ARP Request.
4. The ARP Request is sent as an Ethernet broadcast.
5. Devices in the same broadcast domain receive the request.
6. The device with the matching target IPv4 address generates an ARP Reply.
7. The requesting device learns the sender's MAC address and stores the mapping in its ARP cache.

### Example

PC0 wants to communicate with PC1:

```text
PC0: 192.168.40.40
PC1: 192.168.40.41
```

PC0 broadcasts an ARP Request:

"Who has 192.168.40.41? Tell 192.168.40.40."

PC1 responds:

"192.168.40.41 is at 000C.CF91.9BED."

PC0 can now use PC1's MAC address.

## 2.3 ARP Request vs ARP Reply

| Feature | ARP Request | ARP Reply |
|---|---|---|
| Purpose | Discover a MAC address | Provide the MAC address |
| Opcode | 1 | 2 |
| Ethernet Destination | Broadcast | Normally Unicast |
| Target MAC | Unknown, commonly zeros | Requester's MAC |
| Sender | Device requesting resolution | Device owning target IP |

### ARP Request Example

| Field | Value |
|---|---|
| Sender IP | 192.168.40.40 |
| Sender MAC | 0010.1113.5004 |
| Target IP | 192.168.40.41 |
| Target MAC | 0000.0000.0000 |
| Ethernet Destination | FFFF.FFFF.FFFF |

### ARP Reply Example

| Field | Value |
|---|---|
| Sender IP | 192.168.40.41 |
| Sender MAC | 000C.CF91.9BED |
| Target IP | 192.168.40.40 |
| Target MAC | 0010.1113.5004 |
| Ethernet Destination | 0010.1113.5004 |

## 2.4 Broadcast vs Unicast

### Broadcast

Broadcast means sending a frame to all eligible devices within the same Layer 2 broadcast domain.

Ethernet broadcast MAC:

`FF:FF:FF:FF:FF:FF`

Example: ARP Request.

A Layer 2 switch forwards broadcast frames through eligible ports in the same VLAN, excluding the incoming port.

Routers do not normally forward Layer 2 Ethernet broadcasts between networks.

### Unicast

Unicast means communication between one sender and one intended receiver.

Example: An ARP Reply is normally unicast because the responding device already knows the requester's MAC address.

### Comparison

| Feature | Broadcast | Unicast |
|---|---|---|
| Destination | All eligible devices in broadcast domain | One destination |
| Ethernet MAC | FF:FF:FF:FF:FF:FF | Specific destination MAC |
| Example | ARP Request | ARP Reply |
| Switch Behavior | Flood within VLAN | Forward to learned destination port, if known |

## 2.5 ARP Cache

An ARP cache temporarily stores IPv4-to-MAC address mappings.

This avoids performing a new ARP resolution every time a device communicates with the same local destination.

### View ARP Cache

```cmd
arp -a
```

Example:

```text
Internet Address      Physical Address      Type

192.168.40.41         000c.cf91.9bed        dynamic
192.168.40.42         00e0.b041.87b2        dynamic
```

### Clear ARP Cache

```cmd
arp -d
```

This command clears ARP cache entries supported by the device's command implementation.

### Dynamic and Static Entries

| Type | Explanation |
|---|---|
| Dynamic | Learned automatically through ARP |
| Static | Manually configured and not learned through normal dynamic resolution |

Dynamic entries can expire according to the operating system's ARP cache aging behavior.

**Important:** ARP cache aging behavior and default timers depend on the operating system and configuration.

## 2.6 ARP Cache vs Switch MAC Address Table

These two tables are often confused, but they perform different functions.

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Maintained By | PC or other endpoint | Layer 2 switch |
| Stores | IPv4-to-MAC mapping | MAC-to-port mapping |
| Purpose | Discover destination MAC | Forward Ethernet frames |
| Example | 192.168.40.41 → 000C.CF91.9BED | 000C.CF91.9BED → Fa0/2 |
| Commands | `arp -a` | `show mac address-table` |

### How Does a Switch Learn MAC Addresses?

A switch learns the source MAC address of incoming Ethernet frames and associates it with the ingress port and VLAN.

Example:

```text
MAC Address       Port

0010.1113.5004    Fa0/1
000C.CF91.9BED    Fa0/2
00E0.B041.87B2    Fa0/3
0003.E460.E623    Fa0/4
```

The switch then uses the destination MAC address to make forwarding decisions.

- Known unicast: Forward through the learned destination port.
- Unknown unicast: Flood through eligible ports in the same VLAN, excluding ingress.
- Broadcast: Flood through eligible ports in the same VLAN, excluding ingress.

## 2.7 ARP and Different Networks

ARP resolution depends on whether the destination belongs to the local subnet.

### Same Subnet Communication

Suppose:

```text
PC0: 192.168.40.40/24
PC1: 192.168.40.41/24
```

Both devices belong to `192.168.40.0/24`.

PC0 resolves PC1's MAC address directly.

### Different Subnet Communication

Suppose:

```text
PC0: 192.168.40.40/24
Remote PC: 192.168.50.20/24
Default Gateway: 192.168.40.1
```

PC0 identifies that the remote destination is outside its local subnet.

Instead of resolving the remote PC's MAC address, PC0 resolves the MAC address of its default gateway.

The Ethernet frame is addressed to the router's local interface MAC, while the IP packet retains the remote destination IP.

**Key concept:** For remote IPv4 destinations, the sender normally ARPs for its next-hop gateway, not the remote host.

## 2.8 ICMP Fundamentals

**ICMP (Internet Control Message Protocol)** is a network-layer protocol used for diagnostic, control, and error-reporting messages.

ICMP helps network devices communicate information about network conditions.

### Common Uses

- Testing connectivity using `ping`.
- Reporting destination unreachable conditions.
- Reporting TTL expiration.
- Supporting network troubleshooting.

### ICMP and IPv4

| Feature | Value |
|---|---|
| Protocol | ICMP |
| OSI Layer Association | Layer 3 |
| IPv4 Protocol Number | 1 |
| TCP/UDP Port | Not applicable |
| Encapsulation | Inside IPv4 |

ICMP does not use TCP or UDP port numbers.

### Ping

The `ping` command normally sends ICMP Echo Request messages and waits for ICMP Echo Reply messages.

- Echo Request: Type 8, Code 0.
- Echo Reply: Type 0, Code 0.

A successful ping confirms that ICMP communication worked for those probes. It does not guarantee that every application or service is available.

## 2.9 ICMP Message Types and Codes

ICMP messages use Type and Code fields to identify the message and its specific condition.

### Important ICMP Types

| Type | Message | Purpose |
|---:|---|---|
| 0 | Echo Reply | Responds to an Echo Request |
| 3 | Destination Unreachable | Indicates a delivery problem |
| 5 | Redirect | Informs a host about a better gateway |
| 8 | Echo Request | Requests an Echo Reply |
| 11 | Time Exceeded | Indicates a TTL or reassembly timeout condition |

### Common Type 3 — Destination Unreachable Codes

| Code | Meaning |
|---:|---|
| 0 | Network Unreachable |
| 1 | Host Unreachable |
| 2 | Protocol Unreachable |
| 3 | Port Unreachable |
| 4 | Fragmentation Needed and DF Set |
| 13 | Communication Administratively Prohibited |

### Common Type 11 — Time Exceeded Codes

| Code | Meaning |
|---:|---|
| 0 | TTL Exceeded in Transit |
| 1 | Fragment Reassembly Time Exceeded |

### Type 5 — Redirect

ICMP Redirect messages can inform a host that another gateway is a better next hop.

Common codes identify the type of redirected destination, such as network, host, or TOS-specific variants.

### Traceroute

Traceroute uses probes with controlled TTL values to discover intermediate Layer 3 hops.

When a router decrements a packet's TTL to zero, it normally discards the packet and can send an ICMP Time Exceeded message back to the source.

This helps identify the path through the network.

**Note:** Not every failed ping generates an ICMP error message. Filtering, timeouts, and other conditions can also cause ping failures.

## 2.10 Ping and Network Troubleshooting

Ping is a basic tool for checking IP connectivity.

### Basic Command

```cmd
ping 192.168.40.41
```

### Common Ping Results

| Result | Meaning |
|---|---|
| Reply from | ICMP Echo Reply received |
| Request timed out | No reply received before timeout |
| Destination host unreachable | A device reports that the destination cannot be reached |
| General failure | Local system or network stack could not complete the operation |

### Useful Troubleshooting Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Check basic IP configuration |
| `ipconfig /all` | Check detailed IP and physical address information |
| `ping` | Test IP connectivity |
| `arp -a` | Inspect ARP cache |
| `arp -d` | Clear ARP cache |
| `tracert` | Trace the Layer 3 path |
| `nslookup` | Test DNS name resolution |

### Suggested Troubleshooting Approach

1. Check physical connectivity and link status.
2. Verify IP address and subnet mask.
3. Verify default gateway if communicating with a remote network.
4. Check ARP resolution for the local destination or next hop.
5. Verify switch and router forwarding.
6. Test ICMP connectivity.
7. Investigate filtering, routing, and application-level issues where necessary.

This is a practical troubleshooting guide, not a mandatory sequence for every failure.

## 2.11 ARP and ICMP Encapsulation

ARP and ICMP use different encapsulation methods.

### ARP Encapsulation

ARP is carried directly inside an Ethernet frame.

```text
Ethernet Frame
└── ARP Message
```

EtherType:

`0x0806`

### ICMP Encapsulation

ICMP is carried inside an IPv4 packet, which is then encapsulated in an Ethernet frame.

```text
Ethernet Frame
└── IPv4 Packet
    └── ICMP Message
```

EtherType for IPv4:

`0x0800`

IPv4 Protocol Number for ICMP:

`1`

### Encapsulation Comparison

| Information | ARP | ICMP |
|---|---|---|
| Ethernet Header | Yes | Yes |
| IPv4 Header | No | Yes |
| Protocol Information | ARP | ICMP |
| EtherType | 0x0806 | 0x0800 |
| IPv4 Protocol Number | Not applicable | 1 |

## 2.12 Complete ARP and ICMP Communication Flow

Consider PC0 communicating with PC1 for the first time, with no valid ARP cache entry.

```text
PC0
 |
 | 1. Check ARP Cache
 |
 | 2. ARP Request (Broadcast)
 v
Switch
 |
 | 3. Flood Broadcast Frame
 |
 +----------+----------+
 |          |          |
PC1        PC2        PC3
 |
 | 4. Recognizes Target IP
 |
 | 5. ARP Reply (Unicast)
 v
Switch
 |
 | 6. Forward to PC0
 v
PC0
 |
 | 7. Store IP-to-MAC Mapping
 |
 | 8. ICMP Echo Request
 v
PC1
 |
 | 9. ICMP Echo Reply
 v
PC0
```

### Summary of the Flow

1. PC0 checks its ARP cache.
2. No valid mapping is available.
3. PC0 sends an ARP Request as a broadcast.
4. Switch floods the request to eligible ports.
5. PC1 recognizes its IPv4 address.
6. PC1 sends an ARP Reply to PC0.
7. PC0 stores PC1's MAC address in its ARP cache.
8. PC0 sends an ICMP Echo Request.
9. PC1 sends an ICMP Echo Reply.

When a valid ARP cache entry already exists, the ARP resolution steps can be skipped.

---

# 3. Part 2 — Practical Implementation

This section documents the experiments actually performed in Cisco Packet Tracer.

## 3.1 Lab Objectives

- Configure four PCs in one IPv4 subnet.
- Verify connectivity between the PCs.
- Inspect ARP cache entries.
- Verify switch MAC address learning.
- Clear the ARP cache.
- Observe a fresh ARP Request.
- Inspect broadcast flooding.
- Analyze ARP Request and Reply packets.
- Analyze ICMP Echo Request and Echo Reply packets.
- Verify an ARP Cache Hit.

## 3.2 Network Topology

The practical topology consists of four PCs connected to one Cisco 2960 Layer 2 switch.

![Network Topology](Network-Topology.png)

### Device Connections

| Device | Switch Port |
|---|---|
| PC0 | Fa0/1 |
| PC1 | Fa0/2 |
| PC2 | Fa0/3 |
| PC3 | Fa0/4 |

## 3.3 IP and MAC Configuration

All PCs were configured with unique IPv4 addresses in the same `/24` subnet.

### IP Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.40.40 | 255.255.255.0 | Not configured |
| PC1 | 192.168.40.41 | 255.255.255.0 | Not configured |
| PC2 | 192.168.40.42 | 255.255.255.0 | Not configured |
| PC3 | 192.168.40.43 | 255.255.255.0 | Not configured |

### FastEthernet MAC Address Table

The physical addresses were checked using:

```cmd
ipconfig /all
```

| Device | FastEthernet0 Physical Address | Switch Port |
|---|---|---|
| PC0 | 0010.1113.5004 | Fa0/1 |
| PC1 | 000C.CF91.9BED | Fa0/2 |
| PC2 | 00E0.B041.87B2 | Fa0/3 |
| PC3 | 0003.E460.E623 | Fa0/4 |

**Note:** Only FastEthernet0 MAC addresses are relevant to this Ethernet lab. Bluetooth physical addresses were not used.

### PC0 IP Configuration

![PC0 Configuration](IP-Configuration-PC0.png)

### PC1 IP Configuration

![PC1 Configuration](IP-Configuration-PC1.png)

### PC2 IP Configuration

![PC2 Configuration](IP-Configuration-PC2.png)

### PC3 IP Configuration

![PC3 Configuration](IP-Configuration-PC3.png)

## 3.4 Connectivity Testing

We used PC0 as the source device and tested connectivity to the other three PCs.

### Commands

```cmd
ping 192.168.40.41
ping 192.168.40.42
ping 192.168.40.43
```

### Results

| Source | Destination | Sent | Received | Loss | Maximum RTT |
|---|---|---:|---:|---:|---:|
| PC0 | PC1 | 4 | 4 | 0% | 1 ms |
| PC0 | PC2 | 4 | 4 | 0% | 1 ms |
| PC0 | PC3 | 4 | 4 | 0% | 0 ms |

All six? No — these were three source-to-destination tests from PC0, each with four successful Echo Replies.

All three destinations were reachable from PC0 during the tests.

### Ping Test Evidence

![PC0 Ping and Packet Analysis](PC0-to-PC1-ARP-and-ICMP-Packet-Analysis.png)

## 3.5 ARP Cache Inspection

After pinging the three destination PCs, we inspected PC0's ARP cache.

### Command

```cmd
arp -a
```

### Observed Entries

| Internet Address | Physical Address | Type |
|---|---|---|
| 192.168.40.41 | 000c.cf91.9bed | Dynamic |
| 192.168.40.42 | 00e0.b041.87b2 | Dynamic |
| 192.168.40.43 | 0003.e460.e623 | Dynamic |

This confirmed that PC0 had learned the MAC addresses associated with the three destination IPv4 addresses.

![PC0 ARP Cache](PC0-ARP-Cache.png)

## 3.6 Switch MAC Address Table

On Switch0, we executed:

```cisco
show mac address-table
```

### Observed MAC Address Table

```text
Vlan    Mac Address       Type        Ports
1       0003.e460.e623    DYNAMIC     Fa0/4
1       000c.cf91.9bed    DYNAMIC     Fa0/2
1       0010.1113.5004    DYNAMIC     Fa0/1
1       00e0.b041.87b2    DYNAMIC     Fa0/3
```

The table confirmed that the switch had dynamically learned the MAC addresses of all four PCs.

![Switch MAC Address Table](Switch-MAC-Address-Table.png)

## 3.7 Clearing the ARP Cache

To observe fresh ARP resolution, we cleared PC0's ARP cache.

### Commands

```cmd
arp -d
arp -a
```

### Observed Result

```text
No ARP Entries Found
```

This confirmed that the ARP cache was empty at the time of the check.

![PC0 ARP Cache Clear and ARP Request Analysis](PC0-ARP-Cache-Clear-and-ARP-Request-Analysis.png)

## 3.8 ARP Request Analysis

After clearing the ARP cache, we executed:

```cmd
ping 192.168.40.41
```

PC0 needed PC1's MAC address, so it generated an ARP Request.

### Observed ARP Request Information

| Field | Observed Value |
|---|---|
| Sender MAC | 0010.1113.5004 |
| Sender IP | 192.168.40.40 |
| Target MAC | 0000.0000.0000 |
| Target IP | 192.168.40.41 |
| Ethernet Destination | FFFF.FFFF.FFFF |

This confirmed that PC0 was asking for the MAC address associated with `192.168.40.41`.

## 3.9 Switch Broadcast Flooding

Switch0 received the ARP Request on Fa0/1.

### Inbound Information

| Field | Value |
|---|---|
| Source MAC | 0010.1113.5004 |
| Destination MAC | FFFF.FFFF.FFFF |
| Sender IP | 192.168.40.40 |
| Target IP | 192.168.40.41 |
| Incoming Port | Fa0/1 |

### Outbound Ports

The switch forwarded the broadcast frame through:

- Fa0/2
- Fa0/3
- Fa0/4

The incoming port Fa0/1 was excluded.

This demonstrated Layer 2 broadcast flooding within the same VLAN.

![Switch0 ARP Broadcast Flooding](Switch0-ARP-Request-Broadcast-Flooding.png)

## 3.10 ARP Reply Analysis

PC1 received the ARP Request and recognized that `192.168.40.41` was its own IPv4 address.

It generated an ARP Reply.

### Inbound ARP Request at PC1

| Field | Value |
|---|---|
| Source MAC | 0010.1113.5004 |
| Destination MAC | FFFF.FFFF.FFFF |
| Sender IP | 192.168.40.40 |
| Target IP | 192.168.40.41 |

### Outbound ARP Reply from PC1

| Field | Value |
|---|---|
| Source MAC | 000C.CF91.9BED |
| Destination MAC | 0010.1113.5004 |
| Sender IP | 192.168.40.41 |
| Target IP | 192.168.40.40 |

The outbound frame demonstrated that PC1 replied directly to PC0 using a unicast destination MAC address.

![PC1 ARP Request and ARP Reply](PC1-ARP-Request-and-ARP-Reply.png)

## 3.11 ICMP Packet Analysis

After ARP resolution, PC0 sent an ICMP Echo Request to PC1.

### ICMP Echo Request at PC1

| Field | Value |
|---|---|
| Ethernet Source MAC | 0010.1113.5004 |
| Ethernet Destination MAC | 000C.CF91.9BED |
| IPv4 Source | 192.168.40.40 |
| IPv4 Destination | 192.168.40.41 |
| ICMP Type | 8 — Echo Request |
| ICMP Code | 0 |

### ICMP Echo Reply from PC1

| Field | Value |
|---|---|
| Ethernet Source MAC | 000C.CF91.9BED |
| Ethernet Destination MAC | 0010.1113.5004 |
| IPv4 Source | 192.168.40.41 |
| IPv4 Destination | 192.168.40.40 |
| ICMP Type | 0 — Echo Reply |
| ICMP Code | 0 |

The packet analysis demonstrated the use of Ethernet MAC addresses at Layer 2 and IPv4 addresses at Layer 3.

![PC1 ICMP Echo Request and Echo Reply](PC1-ICMP-Echo-Request-and-Echo-Reply.png)

## 3.12 ARP Cache After Resolution

After successful communication, we checked PC0's ARP cache again.

### Command

```cmd
arp -a
```

### Observed Entry

```text
Internet Address      Physical Address      Type

192.168.40.41         000c.cf91.9bed        dynamic
```

PC0 had successfully learned PC1's MAC address.

![PC0 ARP Cache After Resolution](PC0-ARP-Cache-After-ARP-Resolution.png)

## 3.13 ARP Cache Hit Experiment

We performed another ping to PC1 while its ARP mapping was already present in PC0's ARP cache.

### Command

```cmd
ping 192.168.40.41
```

### Observed Packet Information

**Layer 2 — Ethernet II Header**

| Field | Value |
|---|---|
| Source MAC | 0010.1113.5004 |
| Destination MAC | 000C.CF91.9BED |

**Layer 3 — IP Header**

| Field | Value |
|---|---|
| Source IP | 192.168.40.40 |
| Destination IP | 192.168.40.41 |

**ICMP Message**

| Field | Value |
|---|---|
| Message Type | 8 — Echo Request |
| Code | 0 |

### Experiment Result

The PDU information showed that PC0 used the existing destination MAC address and sent the ICMP Echo Request directly.

No new ARP resolution was required for this communication because the required mapping was already available.

This demonstrated an ARP Cache Hit.

**Important:** This does not mean ARP is disabled. It means the existing valid mapping was sufficient for the communication.

![PC0 ARP Cache and ICMP Packet Analysis](PC0-to-PC1-ARP-and-ICMP-Packet-Analysis.png)

## 3.14 Commands Reference

### PC Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed configuration and MAC addresses |
| `ping 192.168.40.41` | Test PC1 connectivity |
| `ping 192.168.40.42` | Test PC2 connectivity |
| `ping 192.168.40.43` | Test PC3 connectivity |
| `arp -a` | Display ARP cache |
| `arp -d` | Clear ARP cache |

### Switch Commands

| Command | Purpose |
|---|---|
| `show mac address-table` | Display MAC address table |
| `show mac address-table dynamic` | Display dynamically learned MAC addresses |

## 3.15 Final Observations

The following observations were confirmed during the practical experiments:

| Experiment | Observation |
|---|---|
| PC0 to PC1 ping | Successful |
| PC0 to PC2 ping | Successful |
| PC0 to PC3 ping | Successful |
| ARP cache inspection | Three dynamic entries observed |
| Switch MAC table | Four PC MAC addresses observed |
| ARP cache clearing | No ARP entries found after clearing |
| ARP Request | Broadcast destination MAC observed |
| Switch flooding | Request forwarded through Fa0/2, Fa0/3 and Fa0/4 |
| ARP Reply | PC1 responded using its MAC address |
| ICMP Echo Request | Type 8, Code 0 |
| ICMP Echo Reply | Type 0, Code 0 |
| ARP Cache Hit | Existing MAC mapping used for direct ICMP transmission |

## 3.16 Learning Outcomes

After completing the theoretical lessons and practical experiments, we learned:

1. ARP resolves IPv4 addresses into MAC addresses.
2. ARP Requests are normally broadcast.
3. ARP Replies are normally unicast.
4. A Layer 2 switch floods broadcast frames within the same VLAN, excluding the incoming port.
5. ARP cache stores IPv4-to-MAC mappings.
6. A switch MAC address table stores MAC-to-port mappings.
7. ARP cache entries can be cleared and learned again.
8. ICMP Echo Request uses Type 8, Code 0.
9. ICMP Echo Reply uses Type 0, Code 0.
10. ICMP is encapsulated inside IPv4.
11. ARP is carried directly inside an Ethernet frame.
12. A valid ARP cache entry avoids unnecessary ARP resolution.
13. For remote destinations, a host normally resolves the MAC address of its next-hop gateway.
14. Ping is useful for connectivity testing but does not guarantee that every application service is available.

## 3.17 Lab Conclusion

This mini-lab connected theoretical networking concepts with actual packet-level observations in Cisco Packet Tracer.

The theoretical section explained ARP, ICMP, ARP cache behavior, broadcast and unicast communication, ICMP message types, encapsulation, and basic network troubleshooting.

The practical section demonstrated these concepts using four PCs and one Cisco 2960 Layer 2 switch.

We verified successful connectivity, inspected ARP and MAC address tables, cleared the ARP cache, observed ARP broadcast flooding, analyzed ARP Request and Reply packets, and examined ICMP Echo Request and Echo Reply messages.

Finally, the ARP Cache Hit experiment demonstrated that a device can reuse an existing IP-to-MAC mapping to send ICMP communication without performing a new ARP resolution.

**Final takeaway:**

ARP helps a device discover the MAC address needed for local Ethernet delivery, while ICMP provides network-layer diagnostic and control messages. Understanding both protocols is essential for troubleshooting IPv4 communication.

---

# 4. Lab Project File

The complete Cisco Packet Tracer project is included in this directory.

[Mini-Lab-04.pkt](Mini-Lab-04.pkt)

Open the project in Cisco Packet Tracer to inspect the topology and repeat the practical experiments.

---

**Lab:** Mini-Lab-04

**Topic:** ARP and ICMP

**Environment:** Cisco Packet Tracer

**Devices:** 4 PCs + 1 Cisco 2960 Layer 2 Switch

**Network:** 192.168.40.0/24

**Status:** Completed

