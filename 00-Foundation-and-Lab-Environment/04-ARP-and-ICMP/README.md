# ARP and ICMP

**CCNA 200-301 | Foundation and Lab Environment**

## 1. Introduction

ARP (Address Resolution Protocol) and ICMP (Internet Control Message Protocol) are essential protocols used in IPv4 networks.

- **ARP** resolves an IPv4 address into a MAC address within a local Ethernet network.
- **ICMP** provides network-layer diagnostic and error-reporting functionality.

Understanding these protocols helps network engineers troubleshoot connectivity issues, analyze packet flows, and understand how devices communicate across local and remote networks.

## 2. Learning Objectives

After completing this topic, you should be able to:

- Explain the purpose and operation of ARP.
- Differentiate between ARP Requests and ARP Replies.
- Understand ARP packet fields and Ethernet encapsulation.
- Explain Ethernet broadcast and unicast communication.
- Inspect and interpret an ARP cache.
- Differentiate an ARP cache from a switch MAC address table.
- Explain the purpose and operation of ICMP.
- Identify common ICMP message types and codes.
- Understand ICMP Echo Request and Echo Reply.
- Use ping and other troubleshooting commands.
- Explain how ARP and ICMP work together during IPv4 communication.
- Understand ARP resolution for local and remote destinations.

## 3. Address Resolution Protocol (ARP)

### 3.1 What Is ARP?

Address Resolution Protocol (ARP) is used in IPv4 Ethernet networks to discover the MAC address associated with a known IPv4 address.

Network communication uses:

- **IPv4 Address:** Identifies a device at the network layer.
- **MAC Address:** Identifies a network interface at the data-link layer.

When a device needs to send an Ethernet frame to another device on the same local network, it must know the destination MAC address.

If the required mapping is not available in its ARP cache, the device uses ARP to discover it.

### 3.2 ARP Request

An ARP Request asks:

"Who has this IPv4 address? Please tell me your MAC address."

Important characteristics:

- Opcode: `1`
- Ethernet destination: `FFFF.FFFF.FFFF`
- Target MAC address: Normally `0000.0000.0000` when unknown.
- Sent as an Ethernet broadcast.
- Received by devices in the same broadcast domain.

The switch floods the broadcast frame through the same VLAN, excluding the port on which it was received.

### 3.3 ARP Reply

The device that owns the requested IPv4 address responds with an ARP Reply.

Important characteristics:

- Opcode: `2`
- Normally sent as a unicast Ethernet frame.
- Contains the responding device's MAC and IPv4 addresses.
- Provides the mapping requested by the original sender.

The requesting device can then store the discovered mapping in its ARP cache.

## 4. ARP Packet Structure

An ARP packet contains the following fields:

| Field | Description |
|---|---|
| Hardware Type | Identifies the hardware address type |
| Protocol Type | Identifies the protocol address type |
| Hardware Address Length | Length of the MAC address |
| Protocol Address Length | Length of the IPv4 address |
| Opcode | Identifies Request or Reply |
| Sender MAC Address | MAC address of the sender |
| Sender IP Address | IPv4 address of the sender |
| Target MAC Address | MAC address of the intended target |
| Target IP Address | IPv4 address being resolved |

### Common Ethernet/IPv4 ARP Values

| Field | Value |
|---|---|
| Hardware Type | `0x0001` |
| Protocol Type | `0x0800` |
| Hardware Length | `0x06` |
| Protocol Length | `0x04` |
| ARP Request Opcode | `0x0001` |
| ARP Reply Opcode | `0x0002` |
| Ethernet EtherType | `0x0806` |

**Important:** ARP is directly encapsulated inside an Ethernet frame. It is not encapsulated inside an IPv4 packet.

## 5. Ethernet Broadcast and Unicast

### 5.1 Broadcast

Broadcast communication sends a frame to all devices within the same Layer 2 broadcast domain.

The Ethernet broadcast MAC address is:

`FF:FF:FF:FF:FF:FF`

ARP Requests use this destination address because the sender does not yet know the target MAC address.

A Layer 2 switch forwards broadcast frames through the relevant VLAN ports, excluding the incoming port.

Routers normally do not forward ordinary Layer 2 broadcasts between networks.

### 5.2 Unicast

Unicast communication sends a frame from one device to a specific destination device.

ARP Replies are normally unicast because the responding device has learned the requester's MAC address from the ARP Request.

## 6. ARP Cache

An ARP cache stores IPv4-to-MAC address mappings so that devices do not need to repeat ARP resolution for every packet.

Example command:

```cmd
arp -a
```

This command displays the ARP entries available on a Windows host.

### 6.1 Types of ARP Entries

- **Dynamic:** Learned automatically through ARP communication.
- **Static:** Manually configured and maintained according to the operating system's behavior.

Dynamic entries are subject to aging and can expire after a period of inactivity. The exact behavior and timeout depend on the operating system.

### 6.2 Clearing ARP Cache

```cmd
arp -d
```

This command can delete ARP cache entries in the Packet Tracer PC command environment used in the practical lab.

Actual Windows behavior and permissions may differ depending on the command syntax and system configuration.

After clearing the cache, use:

```cmd
arp -a
```

to inspect the remaining entries.

## 7. ARP Cache vs Switch MAC Address Table

These two tables are important but serve different purposes.

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Maintained by | End devices | Ethernet switches |
| Mapping | IPv4 to MAC | MAC to VLAN and port |
| Main purpose | IP-to-MAC resolution | Ethernet frame forwarding |
| Common inspection | `arp -a` | `show mac address-table` |

### How a Switch Learns MAC Addresses

A switch examines the source MAC address of incoming Ethernet frames.

It records the source MAC address along with the VLAN and incoming interface.

The switch then uses its MAC address table to determine where to forward frames based on their destination MAC address.

If the destination MAC is unknown, the switch floods the frame within the relevant VLAN, excluding the incoming port.

## 8. Internet Control Message Protocol (ICMP)

### 8.1 What Is ICMP?

Internet Control Message Protocol (ICMP) is a network-layer protocol used for diagnostic messages and error reporting in IP networks.

ICMP for IPv4:

- Is identified by IP Protocol Number `1`.
- Is encapsulated inside an IPv4 packet.
- Does not use TCP or UDP port numbers.
- Supports tools such as `ping` and `tracert`.

ICMP helps identify connectivity problems and provides information about packet delivery.

### 8.2 Common ICMP Message Types

| Type | Message | Purpose |
|---|---|---|
| 0 | Echo Reply | Responds to an Echo Request |
| 3 | Destination Unreachable | Indicates that a destination or service cannot be reached |
| 5 | Redirect | Informs a host of a potentially better route |
| 8 | Echo Request | Requests an ICMP response |
| 11 | Time Exceeded | Indicates that a packet's TTL expired or reassembly time was exceeded |

### 8.3 Common ICMP Codes

**Destination Unreachable — Type 3**

| Code | Meaning |
|---|---|
| 0 | Network Unreachable |
| 1 | Host Unreachable |
| 2 | Protocol Unreachable |
| 3 | Port Unreachable |
| 4 | Fragmentation Needed and DF Set |
| 13 | Communication Administratively Prohibited |

**Time Exceeded — Type 11**

| Code | Meaning |
|---|---|
| 0 | TTL Exceeded in Transit |
| 1 | Fragment Reassembly Time Exceeded |

These messages help diagnose routing, reachability, and packet-delivery problems.

## 9. ICMP Echo Request and Echo Reply

The `ping` command commonly uses ICMP Echo messages to test IP connectivity.

### Echo Request

- ICMP Type: `8`
- Code: `0`
- Sent by the source device.
- Requests a response from the destination.

### Echo Reply

- ICMP Type: `0`
- Code: `0`
- Sent by the responding device.
- Indicates that the Echo Request reached the destination and a response returned.

A successful ping confirms that ICMP communication worked for the tested packets. It does not guarantee that every application, port, or network service is functioning correctly.

Firewalls and security policies may also block or rate-limit ICMP traffic.

## 10. How ARP and ICMP Work Together

ARP and ICMP perform different functions but can work together during a connectivity test.

Consider two devices on the same subnet:

- PC0: `192.168.40.40`
- PC1: `192.168.40.41`
- Subnet Mask: `255.255.255.0`

When PC0 sends a ping to PC1:

1. PC0 checks whether PC1 belongs to its local subnet.
2. PC0 checks its ARP cache for PC1's MAC address.
3. If no mapping exists, PC0 sends an ARP Request.
4. The switch floods the ARP broadcast within the VLAN.
5. PC1 recognizes its IPv4 address and sends an ARP Reply.
6. PC0 learns PC1's MAC address.
7. PC0 sends an ICMP Echo Request inside an IPv4 packet and Ethernet frame.
8. PC1 receives the request and sends an ICMP Echo Reply.
9. PC0 receives the response and reports the ping result.

### Encapsulation

ARP communication:

`Ethernet Frame → ARP`

ICMP communication:

`Ethernet Frame → IPv4 Packet → ICMP Message`

This distinction is important for CCNA packet analysis.

## 11. ARP Resolution: Local vs Remote Destinations

ARP resolution depends on whether the destination belongs to the local IPv4 subnet.

### Same Subnet

When the destination is on the same subnet:

- The source device resolves the destination device's MAC address.
- It sends the Ethernet frame directly to that destination MAC.

### Different Subnet

When the destination belongs to a different subnet:

- The source device identifies that the destination is remote.
- It uses its routing table to select the next hop, normally the default gateway.
- It resolves the default gateway's MAC address using ARP.
- It sends the Ethernet frame to the gateway's MAC address.
- The IP destination remains the remote destination's IPv4 address.

**Important:** ARP does not resolve the MAC address of a remote host across a router. It resolves the MAC address of the local next hop.

## 12. Network Troubleshooting Commands

The following commands are useful for basic IPv4 and connectivity troubleshooting.

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IPv4 configuration |
| `ipconfig /all` | Displays detailed network adapter information |
| `ping <IP>` | Tests IP connectivity using ICMP Echo messages |
| `arp -a` | Displays ARP cache entries |
| `arp -d` | Deletes ARP cache entries, subject to system permissions and syntax |
| `tracert <IP>` | Traces the route toward a destination |
| `nslookup <domain>` | Queries DNS information |

### Basic Troubleshooting Sequence

1. Verify the device's IP address and subnet mask.
2. Check the default gateway when communicating with remote networks.
3. Inspect ARP cache entries.
4. Test connectivity using ping.
5. Use tracert to investigate the path toward a remote destination.
6. Check switch MAC address learning when investigating Layer 2 connectivity.

## 13. Practical Implementation — Mini-Lab-04

The concepts in this topic were implemented and verified in Cisco Packet Tracer.

**Lab:** Mini-Lab-04 — ARP and ICMP Packet Analysis

### Network Topology

The practical topology contains:

- Four end devices (PC0, PC1, PC2, PC3).
- One Cisco Catalyst 2960 Layer 2 switch.
- One IPv4 subnet: `192.168.40.0/24`.

### IP Addressing

| Device | IPv4 Address | Switch Port |
|---|---|---|
| PC0 | `192.168.40.40/24` | Fa0/1 |
| PC1 | `192.168.40.41/24` | Fa0/2 |
| PC2 | `192.168.40.42/24` | Fa0/3 |
| PC3 | `192.168.40.43/24` | Fa0/4 |

All four PCs belong to the same subnet. Default gateways were not configured because the lab focused on communication within a single local network.

### Practical Activities

The lab covered:

- Configuring IPv4 addresses on all four PCs.
- Verifying network adapter information using `ipconfig /all`.
- Testing connectivity between PCs using ping.
- Inspecting ARP cache entries using `arp -a`.
- Inspecting the switch MAC address table.
- Clearing PC0's ARP cache.
- Capturing and analyzing an ARP Request.
- Observing broadcast flooding through the switch.
- Analyzing the ARP Reply from PC1.
- Inspecting ICMP Echo Request and Echo Reply packets.
- Verifying the ARP cache after address resolution.

### Verified Results

The practical tests confirmed:

- PC0 successfully pinged PC1, PC2, and PC3.
- Each ping test reported 4 packets sent, 4 received, and 0% packet loss.
- PC0 learned the corresponding MAC addresses of the other PCs through ARP.
- The switch dynamically learned the four PC MAC addresses on Fa0/1 through Fa0/4.
- Clearing PC0's ARP cache resulted in no ARP entries being displayed.
- A new communication attempt triggered ARP resolution for PC1.
- The switch flooded the ARP Request through the other ports in the VLAN.
- PC1 responded with an ARP Reply.
- ICMP Echo Request and Echo Reply messages were successfully exchanged.

### Lab Deliverables

The Mini-Lab-04 directory contains:

- Packet Tracer project file: `Mini-Lab-04.pkt`
- 14 screenshots documenting configuration, connectivity, ARP resolution, switch forwarding, and ICMP packet analysis.
- Detailed practical documentation: `Mini-Lab-04/README.md`

For the complete topology, screenshots, packet analysis, and command outputs, see:

**[Mini-Lab-04 — ARP and ICMP Packet Analysis](Mini-Lab-04/README.md)**

## 14. Important CCNA Concepts

Remember these points for the CCNA 200-301 exam:

1. ARP resolves IPv4 addresses into MAC addresses on a local IPv4 network.
2. ARP Request uses an Ethernet broadcast.
3. ARP Reply is normally unicast.
4. ARP uses EtherType `0x0806`.
5. ARP is not encapsulated inside IPv4.
6. ICMP for IPv4 uses IP Protocol Number `1`.
7. ICMP Echo Request is Type `8`.
8. ICMP Echo Reply is Type `0`.
9. A switch learns MAC addresses from incoming frames' source MAC addresses.
10. A switch MAC address table maps MAC addresses to VLANs and ports.
11. An ARP cache maps IPv4 addresses to MAC addresses.
12. For remote destinations, a host normally resolves the default gateway's MAC address.
13. Routers separate Layer 2 broadcast domains.
14. A successful ping does not prove that all application services are available.

## 15. Learning Outcomes

After completing this topic and its practical implementation, the learner should understand how IPv4-to-MAC resolution works, how switches handle Ethernet broadcasts, and how ICMP supports network diagnostics.

The combination of theory, Packet Tracer simulation, command-line verification, and packet inspection provides a foundation for understanding Layer 2 and Layer 3 communication.

## 16. Conclusion

ARP and ICMP are fundamental protocols in IPv4 networking.

ARP enables devices to discover the MAC addresses needed for local Ethernet delivery, while ICMP supports diagnostics and error reporting at the network layer.

Understanding their packet structures, forwarding behavior, and interaction is essential for troubleshooting connectivity and preparing for more advanced CCNA topics such as routing, VLANs, and network troubleshooting.

**Next Step:** Continue with the next topic in the CCNA 200-301 Foundation and Lab Environment section.
