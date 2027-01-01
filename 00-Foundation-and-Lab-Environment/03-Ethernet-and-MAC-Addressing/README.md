# Ethernet and MAC Addressing

## 1. Introduction

Ethernet and MAC addressing are fundamental concepts in computer networking and are essential for understanding how devices communicate within a Local Area Network (LAN).

Ethernet defines how devices transmit data over wired network connections. It uses MAC addresses for Layer 2 addressing and Ethernet frames to carry data across a local network.

In switched Ethernet networks, Layer 2 switches learn MAC addresses from incoming frames and use their MAC address tables to make forwarding decisions.

This topic explores Ethernet fundamentals, Ethernet frame structure, MAC addressing, Layer 2 switching, frame forwarding, ARP, and important CCNA 200-301 concepts.

## 2. Learning Objectives

After studying this topic, you should be able to:

- Explain Ethernet and its role in LAN communication.
- Understand the relationship between IEEE 802.3 and Ethernet.
- Identify the fields of an Ethernet II frame.
- Understand the structure and purpose of MAC addresses.
- Differentiate between unicast, broadcast, and multicast communication.
- Explain how switches learn MAC addresses.
- Understand MAC address tables and CAM tables.
- Differentiate between known unicast, unknown unicast, and broadcast forwarding.
- Explain the relationship between ARP and Ethernet.
- Differentiate between an ARP cache and a switch MAC address table.
- Understand collision domains and broadcast domains.
- Explain Ethernet speed, duplex, and auto-negotiation.
- Understand dynamic MAC address aging.
- Use basic commands to inspect network configuration and switch MAC address tables.

## 3. Ethernet Fundamentals

Ethernet is one of the most widely used technologies for wired Local Area Networks.

It primarily operates at the Data Link Layer (Layer 2) of the OSI model, while its physical transmission functions operate at the Physical Layer (Layer 1).

Ethernet provides mechanisms for:

- Identifying devices through MAC addresses.
- Encapsulating network-layer packets into Ethernet frames.
- Transmitting frames over wired network media.
- Detecting transmission errors using the Frame Check Sequence.
- Supporting communication between devices connected to switches.

### IEEE 802.3

IEEE 802.3 is the family of standards that defines Ethernet technology.

It covers Ethernet operation, physical media, signaling, and related specifications.

Common Ethernet technologies include:

| Standard | Technology | Typical Speed |
|---|---|---:|
| 10BASE-T | Ethernet over twisted-pair copper | 10 Mbps |
| 100BASE-TX | Fast Ethernet | 100 Mbps |
| 1000BASE-T | Gigabit Ethernet | 1 Gbps |
| 10GBASE-T | 10-Gigabit Ethernet over twisted-pair copper | 10 Gbps |

Ethernet networks can use copper or fiber-optic media, depending on the technology and network requirements.

## 4. Ethernet II Frame Structure

Ethernet transmits information in units called frames.

An Ethernet II frame contains addressing information, a protocol identifier, payload data, and an error-detection field.

### Ethernet II Frame Fields

| Field | Size | Purpose |
|---|---:|---|
| Destination MAC Address | 6 bytes | Identifies the intended destination interface |
| Source MAC Address | 6 bytes | Identifies the sending interface |
| EtherType | 2 bytes | Identifies the encapsulated protocol |
| Data and Padding | 46–1500 bytes | Carries the payload |
| Frame Check Sequence (FCS) | 4 bytes | Detects transmission errors |

### Preamble and Start Frame Delimiter

Before the Ethernet frame, the physical transmission includes:

- **Preamble:** 7 bytes, used for synchronization.
- **Start Frame Delimiter (SFD):** 1 byte, marks the beginning of the frame.

### Ethernet Frame Size

A conventional Ethernet frame has:

- Minimum size: 64 bytes.
- Maximum size: 1518 bytes.
- Maximum VLAN-tagged frame size: 1522 bytes.

These conventional frame-size values exclude the preamble and SFD. The 802.1Q VLAN tag adds 4 bytes to the frame.

### Common EtherType Values

| EtherType | Protocol |
|---|---|
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |

EtherType identifies the protocol carried inside an Ethernet II frame.

### Frame Check Sequence (FCS)

The FCS is a 4-byte field used for error detection.

Ethernet uses a Cyclic Redundancy Check (CRC) calculation to help the receiving interface identify corrupted frames.

**Important:** FCS detects transmission errors; it does not repair corrupted frames.

## 5. MAC Addressing

MAC stands for Media Access Control.

A MAC address is a Layer 2 address associated with a network interface and is used for communication over Ethernet networks.

A standard Ethernet MAC address is:

- 48 bits long.
- Equivalent to 6 bytes.
- Represented using hexadecimal notation.

Example:

`00:07:EC:3C:06:84`

The same address may also be displayed in Cisco-style notation:

`0007.EC3C.0684`

### MAC Address Structure

A traditional universally administered MAC address is divided into two portions:

| Portion | Size | Purpose |
|---|---:|---|
| Organizationally Unique Identifier (OUI) | First 24 bits | Identifies an organizationally assigned address block |
| Device-specific portion | Last 24 bits | Identifies an interface within that address block |

The IEEE manages MAC address allocation.

MAC addresses can also be locally administered, so an address is not guaranteed to be globally unique in every real-world situation.

### Unicast MAC Address

A unicast MAC address identifies an individual network interface.

A unicast frame is intended for one destination interface.

Example:

`00:07:EC:3C:06:84`

### Broadcast MAC Address

The Ethernet broadcast MAC address is:

`FF:FF:FF:FF:FF:FF`

A broadcast frame is intended for all devices within the relevant Layer 2 broadcast domain.

Switches forward broadcast frames through eligible ports in the same VLAN, excluding the incoming port.

### Multicast MAC Address

A multicast MAC address identifies a group of network interfaces.

Multicast communication allows traffic to be delivered to devices that belong to a particular multicast group.

### Important MAC Address Concepts

| Concept | Explanation |
|---|---|
| MAC Address Length | 48 bits |
| Address Representation | Hexadecimal |
| OUI | First 24 bits of a traditional MAC allocation |
| Unicast | One destination interface |
| Broadcast | All devices in the relevant broadcast domain |
| Multicast | A group of destination interfaces |

## 6. IP Address vs MAC Address

IP addresses and MAC addresses perform different functions in network communication.

| Feature | IP Address | MAC Address |
|---|---|---|
| OSI Layer | Layer 3 | Layer 2 |
| Address Type | Logical address | Link-layer address |
| Main Purpose | Identifies devices and networks for IP communication | Identifies interfaces for local Ethernet delivery |
| Example | 192.168.30.10 | 00:07:EC:3C:06:84 |
| Used By | Routers and end devices | Ethernet interfaces and switches |

An IP address helps identify the destination at the network layer, while a MAC address is used for local Ethernet frame delivery.

When two devices communicate within the same IPv4 subnet, the sending device uses ARP to resolve the destination IPv4 address into a MAC address when a suitable ARP entry is not already available.

When communication is destined for a different IPv4 network, the sender normally resolves the MAC address of its default gateway and sends the Ethernet frame to that router interface.

## 7. Layer 2 Switching

A Layer 2 switch connects devices within a LAN and forwards Ethernet frames based on destination MAC addresses.

Cisco Catalyst switches maintain a MAC address table, commonly called a CAM table.

This table associates learned MAC addresses with VLANs and switch ports.

### How a Switch Learns MAC Addresses

When an Ethernet frame arrives at a switch:

1. The switch receives the frame on an incoming interface.
2. It examines the Source MAC Address.
3. It learns the source MAC address if appropriate.
4. It associates the address with the incoming port and VLAN.
5. It examines the Destination MAC Address.
6. It makes a forwarding decision.

**Key Rule:**

- A switch learns using the Source MAC Address.
- A switch forwards using the Destination MAC Address.

### MAC Address Table Example

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0007.ec3c.0684 | DYNAMIC | Fa0/1 |
| 1 | 0060.2f7b.cde7 | DYNAMIC | Fa0/2 |
| 1 | 0050.0f72.b818 | DYNAMIC | Fa0/3 |

This example shows how a switch associates each learned MAC address with its VLAN and corresponding interface.

### Important Cisco IOS Commands

Display the complete MAC address table:

`show mac address-table`

Display dynamic MAC address entries:

`show mac address-table dynamic`

These commands help network engineers inspect how a switch has learned connected devices.

## 8. Ethernet Frame Forwarding

A Layer 2 switch examines the destination MAC address and checks its MAC address table to determine how to forward a frame.

There are three important forwarding situations.

### 8.1 Known Unicast

When the destination MAC address is already present in the MAC address table, the switch forwards the frame through the associated switch port.

The frame is not normally flooded to all other ports.

### 8.2 Unknown Unicast

When the destination MAC address is not present in the MAC address table, the switch floods the frame through eligible ports in the same VLAN, excluding the incoming port.

This allows the frame to reach its destination when the switch does not yet know the destination interface's location.

### 8.3 Broadcast

When the destination MAC address is:

`FF:FF:FF:FF:FF:FF`

The switch floods the broadcast frame through eligible ports within the same VLAN, excluding the incoming port.

### Forwarding Summary

| Frame Type | Switch Action |
|---|---|
| Known Unicast | Forward through the associated destination port |
| Unknown Unicast | Flood within the same VLAN, excluding the incoming port |
| Broadcast | Flood within the same VLAN, excluding the incoming port |

These are the basic Layer 2 forwarding behaviors covered in CCNA.

## 9. ARP and Ethernet Communication

ARP stands for Address Resolution Protocol.

In IPv4 Ethernet networks, ARP resolves a local IPv4 address into its corresponding MAC address.

For example:

`192.168.30.20 → 0060.2f7b.cde7`

This mapping allows an IPv4 device to identify the destination MAC address required for local Ethernet delivery.

In Ethernet II, ARP is identified by EtherType `0x0806`.

ARP is directly carried in an Ethernet frame rather than inside an IPv4 packet.

### ARP Cache

An end device maintains an ARP cache containing recently learned IPv4-to-MAC address mappings.

Windows command:

`arp -a`

Example:

| IPv4 Address | MAC Address | Type |
|---|---|---|
| 192.168.30.20 | 0060.2f7b.cde7 | Dynamic |
| 192.168.30.39 | 0050.0f72.b818 | Dynamic |

### ARP Cache vs Switch MAC Address Table

These tables serve different purposes.

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Maintained By | End device | Layer 2 switch |
| Mapping | IPv4 Address → MAC Address | MAC Address → VLAN and switch port |
| Purpose | Resolve IPv4 addresses into MAC addresses | Forward Ethernet frames |
| Command | `arp -a` | `show mac address-table` |

**Important:** An ARP cache does not tell a PC which switch port leads to another device. Similarly, a switch MAC address table does not normally provide IPv4-to-MAC mappings.

## 10. Collision Domains and Broadcast Domains

Understanding collision domains and broadcast domains is important when working with Ethernet networks.

### Collision Domain

A collision domain is a network segment in which simultaneous transmissions could collide when the medium is shared.

In a traditional switched Ethernet network:

- Each switch port represents a separate collision domain.
- A switch separates collision domains between its ports.
- A hub creates a shared collision domain.
- Full-duplex Ethernet allows simultaneous transmission and reception without normal Ethernet collisions.

### Broadcast Domain

A broadcast domain is the group of devices that receive a Layer 2 broadcast frame.

By default, devices connected to ports in the same VLAN belong to the same broadcast domain.

A router or Layer 3 boundary separates broadcast domains.

Different VLANs create separate Layer 2 broadcast domains, even when they exist on the same physical switch.

### Comparison

| Feature | Collision Domain | Broadcast Domain |
|---|---|---|
| Main Concern | Frame transmission collisions | Layer 2 broadcast propagation |
| Switch | Separates collision domains per port | Does not separate broadcasts within the same VLAN |
| Router | Separates collision domains between interfaces | Separates broadcast domains |
| VLAN | Not primarily a collision-domain boundary | Creates a separate broadcast domain |

## 11. Ethernet Speed, Duplex, and Auto-Negotiation

Ethernet interfaces operate at supported speeds and duplex settings.

### Ethernet Speed

Speed refers to the rate at which an interface can transmit data.

Common Ethernet speeds include:

- 10 Mbps
- 100 Mbps
- 1 Gbps
- 10 Gbps

### Half-Duplex

In half-duplex operation, an interface can transmit or receive at a time, but not both simultaneously.

Traditional shared Ethernet networks used half-duplex communication.

### Full-Duplex

In full-duplex operation, an interface can transmit and receive simultaneously.

Modern switched Ethernet links commonly operate in full-duplex mode.

Full-duplex Ethernet eliminates normal Ethernet collisions on the link.

### Auto-Negotiation

Auto-negotiation allows connected Ethernet interfaces to exchange capabilities and select compatible operating parameters, such as speed and duplex.

Both ends should use compatible settings.

A speed or duplex mismatch can cause performance problems, errors, and unreliable connectivity.

**CCNA Tip:** When troubleshooting Ethernet connectivity, check interface status, speed, duplex, and error counters.

Useful Cisco IOS commands include:

`show interfaces`

`show interfaces status`

## 12. Dynamic MAC Address Aging

Switches maintain dynamic MAC address entries for devices communicating through their ports.

When a learned entry is not refreshed by relevant traffic within its configured aging period, the switch can remove that entry from its MAC address table.

This process is called Dynamic MAC Address Aging.

Many Cisco switches commonly use a default dynamic MAC aging time of 300 seconds, although the actual setting depends on the platform and configuration.

A network engineer can inspect relevant MAC address-table information and platform-specific settings to investigate aging behavior.

**Important:** The Mini-Lab-03 experiment demonstrated dynamic MAC learning, but did not independently measure the MAC aging timer. The aging period is therefore included as theoretical knowledge, not as a verified practical result.

## 13. Important Commands

### Windows PC Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays basic IP configuration |
| `ipconfig /all` | Displays detailed network adapter information |
| `ping <IP-address>` | Tests IP connectivity with a destination |
| `arp -a` | Displays the ARP cache |

### Cisco Switch Commands

| Command | Purpose |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `show version` | Displays switch model and IOS information |
| `show interfaces` | Displays interface information and statistics |
| `show interfaces status` | Displays interface status and related details |
| `show mac address-table` | Displays the MAC address table |
| `show mac address-table dynamic` | Displays dynamic MAC address entries |

## 14. Practical Application: Mini-Lab-03

The concepts in this topic were reinforced through a Cisco Packet Tracer practical exercise.

### Lab Overview

Three PCs were connected to a Cisco Catalyst 2960 Layer 2 switch.

Each PC was configured with an IPv4 address in the same subnet:

`192.168.30.0/24`

### Network Addressing

| Device | IPv4 Address | MAC Address |
|---|---|---|
| PC-A | 192.168.30.10 | 0007.EC3C.0684 |
| PC-B | 192.168.30.20 | 0060.2F7B.CDE7 |
| PC-C | 192.168.30.39 | 0050.0F72.B818 |

### Practical Activities

During the lab:

1. Configured three PCs with static IPv4 addresses.
2. Inspected IP and MAC information using `ipconfig /all`.
3. Tested connectivity between all three PCs using ICMP ping.
4. Examined the switch MAC address table.
5. Compared MAC table entries before and after PC-C generated traffic.
6. Observed the switch learning PC-C's source MAC address on Fa0/3.
7. Inspected the ARP cache using `arp -a`.
8. Compared the ARP cache with the switch MAC address table.

### Verified Practical Results

All six directed connectivity tests were successful, with four replies received out of four packets sent in each test.

The MAC address learning experiment showed:

- PC-A learned on Fa0/1.
- PC-B learned on Fa0/2.
- PC-C was initially absent from the observed table.
- After PC-C generated traffic, its MAC address appeared on Fa0/3.

These observations demonstrated dynamic MAC address learning and the relationship between Ethernet traffic and switch forwarding information.

### Lab Resources

The practical files are available in:

[Mini-Lab-03 — Ethernet and MAC Address Learning](./Mini-Lab-03/)

The directory includes the Packet Tracer project, topology, configuration screenshots, ping results, MAC address table observations, and detailed lab documentation.

## 15. Key CCNA Concepts to Remember

- Ethernet is a fundamental technology for wired LAN communication.
- IEEE 802.3 defines Ethernet standards.
- Ethernet primarily operates at OSI Layer 2, with physical transmission at Layer 1.
- A standard Ethernet MAC address is 48 bits long.
- The Ethernet broadcast MAC address is `FF:FF:FF:FF:FF:FF`.
- Ethernet II uses EtherType to identify the encapsulated protocol.
- The FCS uses CRC for error detection.
- A switch learns source MAC addresses from incoming frames.
- A switch forwards frames based on destination MAC addresses.
- A MAC address table associates MAC addresses with VLANs and switch ports.
- Known unicast traffic is forwarded to the associated port.
- Unknown unicast and broadcast traffic are flooded within the relevant VLAN, excluding the incoming port.
- ARP resolves IPv4 addresses into MAC addresses on a local IPv4 Ethernet network.
- An ARP cache and a switch MAC address table are different tables.
- Each switch port is a separate collision domain.
- Ports in the same VLAN belong to the same broadcast domain.
- Full-duplex Ethernet supports simultaneous transmission and reception.
- Dynamic MAC address entries can expire after their configured aging period.

## 16. Learning Outcomes

After completing this topic and its practical exercise, the following skills and concepts were developed:

- Understanding Ethernet communication and frame encapsulation.
- Identifying Ethernet frame fields and EtherType values.
- Understanding MAC address structure and address types.
- Differentiating logical IP addressing from physical/link-layer addressing.
- Understanding Layer 2 switching and dynamic MAC learning.
- Interpreting switch MAC address tables.
- Understanding Ethernet frame forwarding behavior.
- Explaining ARP-based address resolution.
- Differentiating ARP caches from switch MAC address tables.
- Understanding collision domains and broadcast domains.
- Recognizing the importance of Ethernet speed and duplex settings.
- Using basic Windows and Cisco IOS commands for network inspection.

## 17. Conclusion

Ethernet and MAC addressing form the foundation of communication within switched Local Area Networks.

Understanding Ethernet frame structure, MAC address types, switch learning behavior, and frame forwarding is essential for troubleshooting and designing reliable networks.

The theoretical concepts in this topic, combined with the Mini-Lab-03 Packet Tracer exercise, provide practical insight into how Ethernet devices communicate and how Layer 2 switches learn and forward traffic.

These fundamentals are an important part of the knowledge required for the Cisco CCNA 200-301 certification and for developing practical networking skills.
