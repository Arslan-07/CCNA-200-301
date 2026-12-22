# Mini-Lab-04: ARP and ICMP Packet Analysis

## CCNA 200-301 | Foundation and Lab Environment

This mini-lab explores how ARP (Address Resolution Protocol) and ICMP (Internet Control Message Protocol) work together during IPv4 communication in a local area network.

The lab was performed in Cisco Packet Tracer using four PCs connected to a Cisco 2960 Layer 2 switch. We configured IPv4 addresses, verified connectivity, inspected ARP caches, examined the switch MAC address table, cleared ARP entries, and analyzed ARP and ICMP packets through Packet Tracer Simulation Mode.

This README is divided into two main parts:

- **Part 1 – Theoretical Foundation:** The networking concepts covered before the practical lab.
- **Part 2 – Practical Implementation:** The actual topology, configuration, commands, outputs, and packet observations from Mini-Lab-04.

---

# Part 1 – Theoretical Foundation

## 1. Introduction to ARP

ARP stands for Address Resolution Protocol.

Its primary purpose in an IPv4 Ethernet network is to discover the MAC address associated with a known IPv4 address.

An IPv4 device needs a destination MAC address to construct an Ethernet frame for communication on its local network.

For example, suppose PC0 wants to communicate with PC1:

| Device | IPv4 Address | MAC Address |
|---|---|---|
| PC0 | 192.168.40.40 | 0010.1113.5004 |
| PC1 | 192.168.40.41 | 000C.CF91.9BED |

PC0 knows PC1's IPv4 address, but it may not know PC1's MAC address.

If the required mapping is not already available in its ARP cache, PC0 uses ARP to discover it.

**ARP mapping:**

`IPv4 Address → MAC Address`

ARP is used to resolve IPv4 addresses to MAC addresses on the local network. It is not used to discover a remote host's MAC address across a router.

## 2. ARP Request and ARP Reply

ARP resolution normally involves two messages.

### 2.1 ARP Request

An ARP Request asks which device owns a particular IPv4 address.

The requesting device sends an Ethernet broadcast frame because it does not yet know the destination MAC address.

Important characteristics:

- ARP Opcode: `1`
- Ethernet Destination MAC: `FFFF.FFFF.FFFF`
- Target MAC field: commonly `0000.0000.0000` when unknown
- Purpose: Discover the MAC address associated with a target IPv4 address.

### 2.2 ARP Reply

The device that owns the requested IPv4 address responds with its MAC address.

Important characteristics:

- ARP Opcode: `2`
- Ethernet Destination MAC: normally the requester's unicast MAC address
- Purpose: Inform the requester of the corresponding MAC address.

### ARP Request vs ARP Reply

| Feature | ARP Request | ARP Reply |
|---|---|---|
| Opcode | 1 | 2 |
| Ethernet destination | Broadcast | Usually unicast |
| Target MAC in request/reply | Unknown in a normal request | Requester's MAC in normal reply |
| Purpose | Ask for a MAC address | Provide a MAC address |

## 3. ARP Packet Fields

ARP contains several important fields.

| Field | Description |
|---|---|
| Hardware Type | Identifies the hardware network type |
| Protocol Type | Identifies the protocol address type |
| Hardware Address Length | Length of the hardware address |
| Protocol Address Length | Length of the protocol address |
| Opcode | Identifies Request or Reply |
| Sender MAC Address | MAC address of the sender |
| Sender IP Address | IPv4 address of the sender |
| Target MAC Address | MAC address of the target, if known |
| Target IP Address | IPv4 address being resolved |

Common Ethernet/IPv4 ARP values:

| Field | Value | Meaning |
|---|---|---|
| Hardware Type | `0x0001` | Ethernet |
| Protocol Type | `0x0800` | IPv4 |
| Hardware Address Length | `0x06` | 6 bytes |
| Protocol Address Length | `0x04` | 4 bytes |
| Opcode | `0x0001` | ARP Request |
| Opcode | `0x0002` | ARP Reply |

ARP is directly encapsulated in an Ethernet frame. It is not carried inside an IPv4 packet.

The Ethernet EtherType for ARP is `0x0806`.

## 4. Broadcast and Unicast

### 4.1 Broadcast

A broadcast frame is addressed to all devices in the relevant Layer 2 broadcast domain.

The standard Ethernet broadcast MAC address is:

`FF:FF:FF:FF:FF:FF`

An ARP Request is a common example of Ethernet broadcast traffic.

A Layer 2 switch forwards a broadcast frame through eligible ports in the same VLAN, excluding the port on which the frame arrived.

Routers do not normally forward Layer 2 broadcasts between different networks.

### 4.2 Unicast

Unicast communication is directed toward one specific destination MAC address.

An ARP Reply is normally sent as a unicast frame to the original requester.

An ICMP Echo Request sent after successful ARP resolution is also carried in an Ethernet unicast frame when communicating with a known local destination.

## 5. ARP Cache

Devices maintain an ARP cache containing recently learned IPv4-to-MAC address mappings.

This helps avoid unnecessary ARP resolution for every communication attempt.

Windows and Packet Tracer PC command:

```cmd
arp -a
```

Displays the ARP cache.

Example:

```text
Internet Address      Physical Address      Type

192.168.40.41         000c.cf91.9bed         dynamic
```

This means that IPv4 address `192.168.40.41` is associated with MAC address `000c.cf91.9bed`.

### Clearing ARP Entries

In the Packet Tracer PC environment used in this lab:

```cmd
arp -d
```

This command was used to clear the ARP entries.

After clearing, running:

```cmd
arp -a
```

can show:

```text
No ARP Entries Found
```

### Dynamic and Static ARP Entries

- **Dynamic:** Learned automatically through ARP communication.
- **Static:** Manually configured and maintained according to the operating system's implementation.

ARP cache aging and entry behavior depend on the operating system and configuration.

## 6. ARP Cache vs Switch MAC Address Table

These two tables are important but serve different purposes.

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Main purpose | Resolve IPv4 to MAC | Associate MAC with switch port |
| Mapping | IP → MAC | MAC → Port |
| Maintained by | End devices | Switch |
| Example command | `arp -a` | `show mac address-table` |
| Information learned from | ARP resolution | Source MAC addresses of received frames |

A switch learns a MAC address by examining the source MAC address of an incoming Ethernet frame and associating it with the ingress port and VLAN.

The switch uses the destination MAC address to decide where to forward a frame.

## 7. ICMP – Internet Control Message Protocol

ICMP is a network-layer control and diagnostic protocol used with IP.

It supports functions such as:

- Connectivity testing
- Error reporting
- Network troubleshooting
- Diagnostic operations

The `ping` utility uses ICMP Echo Request and Echo Reply messages.

Important IPv4 information:

| Feature | Value |
|---|---|
| IPv4 Protocol Number | `1` |
| Encapsulation | ICMP inside IPv4 |
| TCP/UDP ports | Not used |

ICMP is not a TCP or UDP application protocol. It is carried directly inside an IP packet.

## 8. Important ICMP Message Types

| Type | Message | Purpose |
|---|---|---|
| 0 | Echo Reply | Response to an Echo Request |
| 3 | Destination Unreachable | Reports that a destination or required service is unreachable |
| 5 | Redirect | Informs a host about a potentially better route |
| 8 | Echo Request | Used by ping to test reachability |
| 11 | Time Exceeded | Reports that a packet's TTL expired or a reassembly timer expired |

### Common Type 3 Codes

| Code | Meaning |
|---|---|
| 0 | Network unreachable |
| 1 | Host unreachable |
| 2 | Protocol unreachable |
| 3 | Port unreachable |
| 4 | Fragmentation needed and DF set |
| 13 | Communication administratively prohibited |

### Common Type 11 Codes

| Code | Meaning |
|---|---|
| 0 | TTL exceeded in transit |
| 1 | Fragment reassembly time exceeded |

Traceroute uses TTL-based probes and ICMP Time Exceeded messages to help identify intermediate routing hops.

Not every connectivity failure necessarily produces an ICMP error response. Firewalls and other policies may silently discard traffic.

## 9. ICMP Echo Request and Echo Reply

A normal IPv4 ping exchange uses two ICMP message types.

### Echo Request

| Field | Value |
|---|---|
| ICMP Type | 8 |
| ICMP Code | 0 |
| Purpose | Request a response from the destination |

### Echo Reply

| Field | Value |
|---|---|
| ICMP Type | 0 |
| ICMP Code | 0 |
| Purpose | Respond to the Echo Request |

Example:

```text
PC0 → PC1: ICMP Echo Request
PC1 → PC0: ICMP Echo Reply
```

A successful ping demonstrates that the destination responded to ICMP Echo traffic. It does not guarantee that every application or service is working.

## 10. Ping and Network Troubleshooting Commands

The following commands were covered during the theoretical lessons.

| Command | Purpose |
|---|---|
| `ping <IP-address>` | Test IP connectivity |
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Display detailed adapter information, including MAC address |
| `arp -a` | Display ARP cache |
| `arp -d` | Clear ARP entries in the lab environment |
| `tracert <IP-address>` | Trace the route to a destination |
| `nslookup <domain>` | Query DNS information |

### Common Ping Problems

A ping failure may be caused by:

- Physical connectivity problems
- Incorrect IP configuration
- ARP resolution problems
- Incorrect subnet mask
- Routing issues
- Firewall or ICMP filtering
- An unavailable destination

A useful troubleshooting approach is to check physical connectivity, IP configuration, local ARP resolution, switching, routing, and ICMP behavior. The order can vary depending on the symptoms.

## 11. How ARP and ICMP Work Together

Consider two devices in the same IPv4 subnet.

PC0 wants to ping PC1.

### Normal Communication Sequence

1. PC0 checks whether the destination IPv4 address is local.
2. PC0 checks its ARP cache for the destination MAC address.
3. If the mapping is missing, PC0 generates an ARP Request.
4. The switch forwards the broadcast to eligible ports in the VLAN.
5. PC1 recognizes its IPv4 address and responds with an ARP Reply.
6. PC0 learns the IPv4-to-MAC mapping.
7. PC0 sends an ICMP Echo Request inside an IPv4 packet and Ethernet frame.
8. PC1 responds with an ICMP Echo Reply.

### Encapsulation Difference

**ARP:**

```text
Ethernet Frame
└── ARP Message
```

**ICMP:**

```text
Ethernet Frame
└── IPv4 Packet
    └── ICMP Message
```

For a remote IPv4 destination, the source device normally resolves the MAC address of its default gateway rather than the remote destination host.

---

# Part 2 – Practical Implementation

## 12. Lab Objectives

The practical objectives were:

1. Build a small LAN using four PCs and one Layer 2 switch.
2. Configure IPv4 addressing.
3. Identify each PC's FastEthernet MAC address.
4. Test connectivity between PC0 and the other PCs.
5. Inspect PC0's ARP cache.
6. Inspect the switch MAC address table.
7. Clear ARP entries and observe a new ARP resolution.
8. Analyze ARP Request broadcast forwarding.
9. Inspect the ARP Request and Reply at PC1.
10. Analyze ICMP Echo Request and Echo Reply.
11. Verify the learned ARP mapping after resolution.
12. Inspect the ICMP packet and the Simulation Event List in Packet Tracer.

## 13. Network Topology

The lab contains:

- One Cisco 2960 Layer 2 switch.
- Four PCs: PC0, PC1, PC2, and PC3.
- Four Ethernet connections.

### Topology

![Mini-Lab-04 Network Topology](Network-Topology.png)

### Switch Port Connections

| Device | Switch Port |
|---|---|
| PC0 | Fa0/1 |
| PC1 | Fa0/2 |
| PC2 | Fa0/3 |
| PC3 | Fa0/4 |

The port assignments are also consistent with the MAC addresses learned in the switch's MAC address table.

## 14. IPv4 Address Configuration

All four PCs were configured in the same IPv4 subnet.

### IP Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.40.40 | 255.255.255.0 | Not configured |
| PC1 | 192.168.40.41 | 255.255.255.0 | Not configured |
| PC2 | 192.168.40.42 | 255.255.255.0 | Not configured |
| PC3 | 192.168.40.43 | 255.255.255.0 | Not configured |

### PC0 Configuration

![PC0 IP Configuration](IP-Configuration-PC0.png)

### PC1 Configuration

![PC1 IP Configuration](IP-Configuration-PC1.png)

### PC2 Configuration

![PC2 IP Configuration](IP-Configuration-PC2.png)

### PC3 Configuration

![PC3 IP Configuration](IP-Configuration-PC3.png)

### Subnet Information

All devices belong to:

`192.168.40.0/24`

| Item | Value |
|---|---|
| Network Address | 192.168.40.0 |
| Broadcast Address | 192.168.40.255 |
| First Usable Address | 192.168.40.1 |
| Last Usable Address | 192.168.40.254 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | /24 |

Since all four PCs are in the same subnet, they can communicate through the Layer 2 switch without requiring a router for this lab.

## 15. FastEthernet MAC Address Verification

We used the following command on the PCs:

```cmd
ipconfig /all
```

This command displays detailed network adapter information, including the Physical Address, which represents the adapter's MAC address.

The lab uses the FastEthernet0 Physical Address, not the Bluetooth adapter's Physical Address.

### Actual IP and MAC Address Table

| Device | IPv4 Address | FastEthernet0 MAC Address | Switch Port |
|---|---|---|---|
| PC0 | 192.168.40.40 | 0010.1113.5004 | Fa0/1 |
| PC1 | 192.168.40.41 | 000C.CF91.9BED | Fa0/2 |
| PC2 | 192.168.40.42 | 00E0.B041.87B2 | Fa0/3 |
| PC3 | 192.168.40.43 | 0003.E460.E623 | Fa0/4 |

These are the actual addresses observed in the lab.

## 16. Connectivity Testing from PC0

We tested connectivity from PC0 to the other three PCs.

### PC0 to PC1

```cmd
ping 192.168.40.41
```

Result: 4 packets sent, 4 received, 0% packet loss.

### PC0 to PC2

```cmd
ping 192.168.40.42
```

Result: 4 packets sent, 4 received, 0% packet loss.

### PC0 to PC3

```cmd
ping 192.168.40.43
```

Result: 4 packets sent, 4 received, 0% packet loss.

### Combined Connectivity Evidence

![Ping Test PC0 to PC1, PC2, and PC3](Ping-Test-PC0-to-PC1-PC2-and-PC3.png)

### Ping Results Summary

| Source | Destination | Packets Sent | Packets Received | Loss | TTL |
|---|---|---:|---:|---:|---:|
| PC0 | PC1 | 4 | 4 | 0% | 128 |
| PC0 | PC2 | 4 | 4 | 0% | 128 |
| PC0 | PC3 | 4 | 4 | 0% | 128 |

Observed response times:

| Destination | Minimum | Maximum | Average |
|---|---:|---:|---:|
| PC1 | 0 ms | 1 ms | 0 ms |
| PC2 | 0 ms | 1 ms | 0 ms |
| PC3 | 0 ms | 0 ms | 0 ms |

All three connectivity tests were successful.

## 17. Inspecting PC0's ARP Cache

After connectivity testing, we inspected PC0's ARP cache.

Command:

```cmd
arp -a
```

### Actual Output

```text
Internet Address      Physical Address      Type

192.168.40.41         000c.cf91.9bed         dynamic
192.168.40.42         00e0.b041.87b2         dynamic
192.168.40.43         0003.e460.e623         dynamic
```

### Screenshot Evidence

![PC0 ARP Cache](PC0-ARP-Cache.png)

### Observation

PC0 had three dynamic ARP entries:

- PC1's IPv4 address mapped to PC1's MAC address.
- PC2's IPv4 address mapped to PC2's MAC address.
- PC3's IPv4 address mapped to PC3's MAC address.

This demonstrates the IPv4-to-MAC mapping maintained in PC0's ARP cache.

## 18. Inspecting the Switch MAC Address Table

We inspected the switch's learned MAC addresses using:

```cisco
Switch#show mac address-table
```

### Actual Output

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

1       0003.e460.e623    DYNAMIC     Fa0/4
1       000c.cf91.9bed    DYNAMIC     Fa0/2
1       0010.1113.5004    DYNAMIC     Fa0/1
1       00e0.b041.87b2    DYNAMIC     Fa0/3
```

### Screenshot Evidence

![Switch MAC Address Table](Switch-MAC-Address-Table.png)

### Observation

The switch learned all four PCs' source MAC addresses and associated them with their respective switch ports.

| MAC Address | Learned Port | Device |
|---|---|---|
| 0003.e460.e623 | Fa0/4 | PC3 |
| 000c.cf91.9bed | Fa0/2 | PC1 |
| 0010.1113.5004 | Fa0/1 | PC0 |
| 00e0.b041.87b2 | Fa0/3 | PC2 |

This confirms the difference between an endpoint's ARP cache and the switch's MAC address table.

## 19. Clearing PC0's ARP Cache

To observe ARP resolution again, we cleared PC0's ARP cache.

Command:

```cmd
arp -d
```

We then checked the cache:

```cmd
arp -a
```

### Actual Result

```text
No ARP Entries Found
```

The ARP cache was empty after the clearing operation.

We then initiated communication with PC1:

```cmd
ping 192.168.40.41
```

### Screenshot Evidence

![PC0 ARP Cache Clear and ARP Request Analysis](PC0-ARP-Cache-Clear-and-ARP-Request-Analysis.png)

This screenshot includes the cache-clearing command, the empty-cache result, the ping command, and the selected ARP Request PDU details.

## 20. Analyzing PC0's ARP Request

The selected ARP Request PDU at PC0 showed the following details:

| ARP Field | Actual Value |
|---|---|
| Hardware Type | `0x0001` |
| Protocol Type | `0x0800` |
| Hardware Address Length | `0x06` |
| Protocol Address Length | `0x04` |
| Opcode | `0x0001` |
| Source MAC | `0010.1113.5004` |
| Source IP | `192.168.40.40` |
| Target MAC | `0000.0000.0000` |
| Target IP | `192.168.40.41` |

### Interpretation

PC0 was asking:

"Which device has IPv4 address 192.168.40.41? Please provide your MAC address."

The target MAC field contained zeros because PC0 did not yet know PC1's MAC address.

The ARP Request was sent as an Ethernet broadcast.

This is a practical example of ARP resolving a known IPv4 address into a MAC address.

## 21. Analyzing ARP Broadcast Forwarding at Switch0

We selected the ARP Request event at Switch0 in Packet Tracer Simulation Mode.

### Inbound Information

- Source device: PC0
- Incoming port: Fa0/1
- Source MAC: `0010.1113.5004`
- Destination MAC: `FFFF.FFFF.FFFF`
- Sender IPv4 address: `192.168.40.40`
- Target IPv4 address: `192.168.40.41`

### Outbound Information

Switch0 forwarded the broadcast frame through:

- Fa0/2
- Fa0/3
- Fa0/4

The frame was not sent back through its incoming port, Fa0/1.

### Screenshot Evidence

![Switch0 ARP Request Broadcast Flooding](Switch0-ARP-Request-Broadcast-Flooding.png)

### Observation

The switch received a broadcast Ethernet frame from PC0 and flooded it to the other eligible ports in the same VLAN.

All three other PCs received the ARP Request.

PC1 was the device whose IPv4 address matched the target IP address.

## 22. Analyzing ARP Request and ARP Reply at PC1

We inspected the PDU at PC1 to examine the incoming ARP Request and outgoing ARP Reply.

### Inbound PDU – ARP Request

At PC1, the inbound PDU showed:

```text
Source MAC:      0010.1113.5004
Destination MAC: FFFF.FFFF.FFFF

ARP Packet Src. IP:  192.168.40.40
ARP Packet Dest. IP: 192.168.40.41
```

This was the broadcast ARP Request sent by PC0.

PC1 recognized that the requested target IP address was its own IPv4 address.

### Outbound PDU – ARP Reply

PC1 generated an ARP Reply containing:

```text
Source MAC:      000C.CF91.9BED
Destination MAC: 0010.1113.5004

ARP Packet Src. IP:  192.168.40.41
ARP Packet Dest. IP: 192.168.40.40
```

PC1 provided its MAC address to PC0.

### Screenshot Evidence

![PC1 ARP Request and ARP Reply](PC1-ARP-Request-and-ARP-Reply.png)

### Observation

The screenshot shows both directions:

- Inbound ARP Request at PC1.
- Outbound ARP Reply from PC1.

This demonstrates how the destination device responds to an ARP Request and provides its MAC address to the requesting device.

## 23. Analyzing ICMP Echo Request and Echo Reply at PC1

After ARP resolution, we inspected the ICMP PDU at PC1.

### Inbound PDU – ICMP Echo Request

The inbound packet contained:

| Field | Value |
|---|---|
| Source IPv4 | 192.168.40.40 |
| Destination IPv4 | 192.168.40.41 |
| ICMP Type | 8 |
| Source MAC | 0010.1113.5004 |
| Destination MAC | 000C.CF91.9BED |

This was the Echo Request transmitted by PC0.

### Outbound PDU – ICMP Echo Reply

The outbound packet contained:

| Field | Value |
|---|---|
| Source IPv4 | 192.168.40.41 |
| Destination IPv4 | 192.168.40.40 |
| ICMP Type | 0 |
| Source MAC | 000C.CF91.9BED |
| Destination MAC | 0010.1113.5004 |

This was the Echo Reply generated by PC1.

### Screenshot Evidence

![PC1 ICMP Echo Request and Echo Reply](PC1-ICMP-Echo-Request-and-Echo-Reply.png)

### Observation

This packet analysis demonstrates that:

- PC0 transmitted an ICMP Echo Request.
- PC1 received the request.
- PC1 generated an ICMP Echo Reply.
- The IPv4 source and destination addresses reversed in the reply.
- The Ethernet source and destination MAC addresses also reversed.

The ICMP message types were:

- Type 8: Echo Request
- Type 0: Echo Reply

## 24. PC0 ARP Cache After ARP Resolution

After the ARP and ICMP packet analysis, we checked PC0's ARP cache again using:

```cmd
arp -a
```

### Actual Output

```text
Internet Address      Physical Address      Type

192.168.40.41         000c.cf91.9bed         dynamic
```

### Screenshot Evidence

![PC0 ARP Cache After ARP Resolution](PC0-ARP-Cache-After-ARP-Resolution.png)

### Observation

PC0's ARP cache now contained the mapping:

`192.168.40.41 → 000c.cf91.9bed`

This confirms that PC0 had learned PC1's MAC address after the ARP resolution process.

The screenshot is the cache verification evidence following the packet analysis.

## 25. PC0 Outbound ICMP Packet Analysis

We also inspected the outbound PDU at PC0 in Simulation Mode.

The selected PDU showed the IPv4 and ICMP information for communication with PC1.

### IPv4 Header Information

| Field | Actual Value |
|---|---|
| Version | 4 |
| DSCP | `0x00` |
| Identification | `0x0001` |
| Flags | `0x0` |
| TTL | 128 |
| Protocol | `0x01` |
| Fragment Offset | `0x000` |
| Source IP | 192.168.40.40 |
| Destination IP | 192.168.40.41 |

### ICMP Information

| Field | Actual Value |
|---|---|
| Type | `0x08` |
| Code | `0x00` |
| Identification | `0x0002` |
| Sequence Number | 1 |

### Ethernet Information

The outbound ICMP frame used:

| Field | Value |
|---|---|
| Source MAC | 0010.1113.5004 |
| Destination MAC | 000C.CF91.9BED |

### Screenshot Evidence

![PC0 to PC1 ARP and ICMP Packet Analysis](PC0-to-PC1-ARP-and-ICMP-Packet-Analysis.png)

### Understanding the Simulation Event List

The Simulation Event List in this screenshot showed both ICMP and ARP events.

The visible sequence included:

| Time (sec) | Last Device | At Device | Type |
|---|---|---|---|
| 0.000 | — | PC0 | ICMP |
| 0.000 | — | PC0 | ARP |
| 0.001 | PC0 | Switch0 | ARP |
| 0.002 | Switch0 | PC1 | ARP |
| 0.002 | Switch0 | PC2 | ARP |
| 0.002 | Switch0 | PC3 | ARP |
| 0.003 | PC1 | Switch0 | ARP |
| 0.004 | Switch0 | PC0 | ARP |
| 0.004 | PC0 | PC0 | ICMP |
| 0.005 | Switch0 | PC0 | ICMP |

### Interpretation

The Event List shows that:

1. PC0 initiated ICMP communication.
2. An ARP event was generated at PC0.
3. The ARP Request was forwarded through Switch0.
4. PC1, PC2, and PC3 received the broadcast.
5. PC1 returned an ARP Reply.
6. Switch0 forwarded the ARP Reply to PC0.
7. ICMP communication continued.

The first ICMP entry in the Event List represents an event generated at PC0. It should not be interpreted as proof that the ICMP Ethernet frame was transmitted before the ARP resolution completed.

The screenshot contains evidence of both ARP resolution and ICMP communication.

**Important distinction:** This particular capture shows ARP events as well as ICMP events. Therefore, it must not be described as proof that the subsequent ping reused a cached MAC address without another ARP exchange.

The separate `PC0-ARP-Cache-After-ARP-Resolution.png` screenshot verifies the learned mapping after this packet-analysis sequence.

---

# Part 3 – Practical Results and Key Learnings

## 26. Practical Results

The lab successfully demonstrated the following:

| No. | Practical Activity | Result |
|---:|---|---|
| 1 | Configured four PCs in one IPv4 subnet | Successful |
| 2 | Verified FastEthernet MAC addresses | Successful |
| 3 | Tested PC0 connectivity to PC1 | Successful |
| 4 | Tested PC0 connectivity to PC2 | Successful |
| 5 | Tested PC0 connectivity to PC3 | Successful |
| 6 | Inspected PC0's ARP cache | Successful |
| 7 | Inspected the switch MAC address table | Successful |
| 8 | Cleared PC0's ARP cache | Successful |
| 9 | Captured an ARP Request | Successful |
| 10 | Observed switch broadcast flooding | Successful |
| 11 | Inspected ARP Request and Reply at PC1 | Successful |
| 12 | Inspected ICMP Echo Request and Reply at PC1 | Successful |
| 13 | Verified PC1's learned MAC mapping in PC0's ARP cache | Successful |
| 14 | Analyzed IPv4 and ICMP PDU details at PC0 | Successful |

## 27. Important Concepts Learned

### ARP

- ARP resolves IPv4 addresses into MAC addresses.
- An ARP Request is normally an Ethernet broadcast.
- An ARP Reply is normally unicast.
- ARP is directly encapsulated in Ethernet, not IPv4.
- ARP cache entries store IP-to-MAC mappings.

### Switching

- A switch learns source MAC addresses on incoming ports.
- A switch maintains a MAC address table.
- Broadcast frames are flooded within the same VLAN to eligible ports.
- The ingress port is excluded from normal broadcast flooding.

### ICMP

- ICMP is carried inside IPv4.
- Echo Request uses Type 8, Code 0.
- Echo Reply uses Type 0, Code 0.
- ICMP does not use TCP or UDP ports.

### Packet Analysis

- Ethernet headers contain source and destination MAC addresses.
- IPv4 headers contain source and destination IP addresses.
- ICMP messages provide the diagnostic information.
- Packet Tracer Simulation Mode allows inspection of inbound and outbound PDUs.

## 28. Limitations and Scope of This Lab

This practical lab focused on same-subnet communication through a Layer 2 switch.

The following concepts were covered in theory but were not separately tested as practical experiments in this lab:

- Communication between different IPv4 subnets.
- Default gateway forwarding.
- Static ARP configuration.
- Traceroute testing.
- ICMP error-message generation.
- ARP cache aging and expiration timing.

These are not claimed as practical results of Mini-Lab-04.

---

# Part 4 – Lab Files and Resources

## 29. Packet Tracer Project

The complete Packet Tracer project is available here:

[Download Mini-Lab-04.pkt](Mini-Lab-04.pkt)

Open the project in Cisco Packet Tracer to inspect the topology, device configuration, and simulation activities.

## 30. Screenshots Included

The following screenshots document the practical work:

| No. | Screenshot | Description |
|---:|---|---|
| 1 | `Network-Topology.png` | Four-PC network topology |
| 2 | `IP-Configuration-PC0.png` | PC0 IPv4 configuration |
| 3 | `IP-Configuration-PC1.png` | PC1 IPv4 configuration |
| 4 | `IP-Configuration-PC2.png` | PC2 IPv4 configuration |
| 5 | `IP-Configuration-PC3.png` | PC3 IPv4 configuration |
| 6 | `Ping-Test-PC0-to-PC1-PC2-and-PC3.png` | PC0 connectivity tests |
| 7 | `PC0-ARP-Cache.png` | PC0 ARP cache with three mappings |
| 8 | `Switch-MAC-Address-Table.png` | Learned switch MAC addresses |
| 9 | `PC0-ARP-Cache-Clear-and-ARP-Request-Analysis.png` | ARP cache clearing and ARP Request analysis |
| 10 | `Switch0-ARP-Request-Broadcast-Flooding.png` | Switch broadcast forwarding |
| 11 | `PC1-ARP-Request-and-ARP-Reply.png` | ARP Request and Reply at PC1 |
| 12 | `PC1-ICMP-Echo-Request-and-Echo-Reply.png` | ICMP Request and Reply at PC1 |
| 13 | `PC0-ARP-Cache-After-ARP-Resolution.png` | ARP cache after resolution |
| 14 | `PC0-to-PC1-ARP-and-ICMP-Packet-Analysis.png` | PC0 outbound ICMP PDU and Simulation Event List |

---

## 31. Conclusion

This mini-lab provided practical experience with ARP resolution and ICMP communication in a switched IPv4 LAN.

By configuring four PCs, testing connectivity, examining ARP caches, inspecting the switch MAC address table, and analyzing packet details in Cisco Packet Tracer, we observed how devices discover MAC addresses and exchange ICMP messages.

The lab also demonstrated the difference between endpoint ARP caches and switch MAC address tables, as well as the role of broadcast forwarding in ARP resolution.

Understanding these processes is important for CCNA-level network troubleshooting because successful communication depends on correct IP addressing, Layer 2 forwarding, MAC address resolution, and appropriate network-layer packet handling.

**Lab Status:** Completed

**Technology:** Cisco Packet Tracer

**Certification Track:** CCNA 200-301
