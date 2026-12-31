# Network Devices and Components

![CCNA](https://img.shields.io/badge/CCNA-200--301-blue)
![Domain](https://img.shields.io/badge/Domain-Network%20Fundamentals-green)
![Focus](https://img.shields.io/badge/Focus-Network%20Devices-orange)

## Overview

Network devices are the physical and logical components that enable communication between computers, servers, wireless clients, and other network-connected systems.

Each network device performs a specific role in transmitting, forwarding, connecting, securing, or extending network communication.

Understanding these devices is essential for designing, configuring, troubleshooting, and maintaining modern networks.

This section covers the fundamental network devices and components included in the Cisco CCNA 200-301 Network Fundamentals curriculum.

## Learning Objectives

After completing this topic, you should be able to:

- Identify common network devices and their functions.
- Understand how hubs, switches, and routers handle network traffic.
- Differentiate Layer 2 and Layer 3 switching.
- Explain the purpose of wireless access points.
- Understand the roles of modems, gateways, and firewalls.
- Explain how Network Interface Cards enable network connectivity.
- Understand the operation of repeaters and bridges.
- Identify the differences between major networking devices.
- Understand how different network components work together in a real-world network.
- Apply these concepts when analyzing and troubleshooting network communication.

---

## 1. Network Devices Overview

A network device is a hardware component that participates in network communication.

Network devices help endpoints communicate within a local network, connect different networks, provide wireless access, and control traffic.

### Common Network Devices

| Device | Primary Function |
|---|---|
| Hub | Broadcasts incoming signals to all connected ports |
| Switch | Forwards Ethernet frames using MAC addresses |
| Router | Connects different IP networks and forwards packets |
| Layer 3 Switch | Performs switching and inter-VLAN routing |
| Wireless Access Point | Connects wireless clients to a wired LAN |
| Modem | Converts signals for communication over a particular access technology |
| Gateway | Provides a path or translation between different networks or systems |
| Firewall | Controls network traffic according to security policies |
| NIC | Provides a device with a network interface |
| Repeater | Regenerates or retransmits signals to extend communication |
| Bridge | Connects LAN segments and filters frames using MAC addresses |

### Important Concepts

**Network Interface:** The connection through which a device communicates with a network.

**MAC Address:** A Layer 2 address used for communication on a local network segment.

**IP Address:** A logical Layer 3 address used to identify devices and networks for IP communication.

**Default Gateway:** The next-hop device an endpoint normally uses to reach destinations outside its local IP subnet.

**Network Segment:** A portion of a network separated by a physical or logical boundary.

---

## 2. Hub vs Switch

Hubs and switches are used to connect devices in a LAN, but their forwarding behavior is significantly different.

### 2.1 Hub

A hub is a basic networking device that operates at the Physical Layer (Layer 1) of the OSI model.

When a hub receives an electrical or optical signal on one port, it repeats that signal through its other ports.

A traditional Ethernet hub does not examine MAC addresses or make forwarding decisions.

**Characteristics:**

- Operates at OSI Layer 1.
- Repeats incoming signals to other ports.
- Does not maintain a MAC address table.
- All connected devices share the same collision domain.
- Typically operates in half-duplex mode.
- Can create unnecessary network traffic.

### 2.2 Switch

An Ethernet switch is primarily a Layer 2 networking device that forwards Ethernet frames using MAC addresses.

A switch dynamically learns source MAC addresses and associates them with incoming ports.

It uses its MAC address table to forward frames toward known destinations.

**Characteristics:**

- Primarily operates at OSI Layer 2.
- Learns source MAC addresses.
- Maintains a MAC address table.
- Forwards known unicast frames toward the appropriate port.
- Floods unknown unicast and broadcast frames within the applicable VLAN, subject to forwarding rules.
- Provides a separate collision domain per switch port.
- Supports full-duplex communication on appropriate links.

### 2.3 How a Switch Learns MAC Addresses

When a switch receives an Ethernet frame, it examines the source MAC address.

It records the source MAC address and the interface on which the frame arrived.

For example:

| MAC Address | Switch Port |
|---|---|
| AA:AA:AA:AA:AA:01 | Fa0/1 |
| BB:BB:BB:BB:BB:02 | Fa0/2 |
| CC:CC:CC:CC:CC:03 | Fa0/3 |

If a frame arrives for a destination MAC already present in the table, the switch can forward it through the associated port.

If the destination is unknown, the switch floods the frame through other eligible ports in the same VLAN.

### 2.4 Hub vs Switch Comparison

| Feature | Hub | Switch |
|---|---|---|
| OSI Layer | Layer 1 | Primarily Layer 2 |
| Address Learning | No | Yes |
| MAC Address Table | No | Yes |
| Forwarding | Repeats signals | MAC-based frame forwarding |
| Collision Domains | One shared domain | Separate per port |
| Duplex | Half-duplex | Full-duplex supported |
| Efficiency | Low | Higher |
| Modern LAN Usage | Obsolete in modern networks | Widely used |

**Key CCNA takeaway:** A hub repeats signals, whereas a switch makes forwarding decisions based on MAC addresses.

---

## 3. Router Fundamentals

A router is a Layer 3 networking device responsible for forwarding IP packets between different IP networks.

Unlike a Layer 2 switch, which primarily forwards Ethernet frames within a VLAN, a router makes forwarding decisions using destination IP addresses and its routing information.

### 3.1 Primary Functions

- Connects different IP networks.
- Forwards packets between networks.
- Maintains a routing table.
- Selects appropriate next hops and outgoing interfaces.
- Separates broadcast domains between routed interfaces.
- Can provide additional services such as NAT, ACLs, and DHCP, depending on configuration and platform.

### 3.2 How Routing Works

Consider two different LANs:

| Network | Network Address | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 2 | 192.168.20.0/24 | 192.168.20.1 |

PC-A on LAN 1 wants to communicate with PC-B on LAN 2.

The general process is:

1. PC-A identifies that the destination IP belongs to a different subnet.
2. PC-A sends the packet toward its default gateway.
3. The router receives the Ethernet frame and processes the IP packet.
4. The router checks its routing table.
5. It selects the appropriate outgoing interface or next hop.
6. The router creates a new Layer 2 frame for the outgoing network.
7. The packet is forwarded toward PC-B.

The source and destination IP addresses normally remain unchanged during ordinary routing, while the Layer 2 source and destination addresses are rewritten for the outgoing link.

### 3.3 Routing Table

A routing table contains information that helps a router determine where to forward packets.

Common route codes include:

| Code | Meaning |
|---|---|
| C | Connected |
| L | Local |
| S | Static |
| R | RIP |
| O | OSPF |
| D | EIGRP |

**Connected Route (C):** Represents a network directly connected to an active routed interface.

**Local Route (L):** Represents the router's own interface IP address, usually as a /32 IPv4 route.

**Static Route (S):** A manually configured route.

**Dynamic Route:** A route learned through a routing protocol.

### 3.4 Important Router Commands

```cisco
enable
show ip interface brief
show ip route
show arp
show running-config
```

### 3.5 Default Gateway

A default gateway is the router or Layer 3 interface that an endpoint uses to reach destinations outside its local subnet.

For example:

```text
PC IP Address:    192.168.10.10
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.10.1
```

The gateway must be reachable on the endpoint's local network.

**Key CCNA takeaway:** Routers connect different IP networks and use routing information to forward packets.

---

## 4. Layer 2 vs Layer 3 Switch

Switches can operate at different network layers depending on their capabilities and configuration.

### 4.1 Layer 2 Switch

A Layer 2 switch primarily forwards Ethernet frames using MAC addresses.

Its major functions include:

- MAC address learning.
- Frame forwarding and filtering.
- VLAN membership.
- Access and trunk port operation.
- Spanning Tree Protocol support.

A traditional Layer 2 switch does not perform ordinary IP routing between VLANs.

### 4.2 Layer 3 Switch

A Layer 3 switch combines Layer 2 switching capabilities with Layer 3 routing functionality.

It can forward Ethernet frames and route IP packets between different networks.

Common capabilities include:

- Inter-VLAN routing.
- Switched Virtual Interfaces (SVIs).
- Static routing.
- Dynamic routing on supported platforms.
- High-speed routing within campus networks.

### 4.3 Inter-VLAN Routing

VLANs create separate Layer 2 broadcast domains.

Devices in different VLANs generally require Layer 3 routing to communicate.

A Layer 3 switch can provide this routing using SVIs.

Example:

```cisco
configure terminal

ip routing

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

The switch can then route traffic between VLAN 10 and VLAN 20, assuming the VLANs and required interfaces are operational.

### 4.4 Comparison

| Feature | Layer 2 Switch | Layer 3 Switch |
|---|---|---|
| Main Forwarding | MAC address | MAC and IP |
| Ethernet Switching | Yes | Yes |
| IP Routing | No, traditionally | Yes |
| VLAN Support | Yes | Yes |
| Inter-VLAN Routing | Requires external Layer 3 device | Supported |
| SVI | Management SVI possible | Routing SVIs supported |
| Routing Table | No ordinary IP routing table | Yes |

**Key CCNA takeaway:** Layer 2 switches forward frames, while Layer 3 switches can also route packets between IP networks.

---

## 5. Wireless Access Points

A Wireless Access Point (AP) provides wireless connectivity to devices such as laptops, smartphones, and tablets.

It allows wireless clients to communicate with a wired LAN through an IEEE 802.11 wireless connection.

### 5.1 Primary Functions

- Provides wireless network access.
- Advertises a wireless network using an SSID.
- Associates wireless clients.
- Bridges wireless traffic to the wired LAN in a typical infrastructure deployment.
- Supports wireless authentication and encryption.
- Operates on configured wireless channels and frequency bands.

### 5.2 Important Wireless Terms

**SSID:** Service Set Identifier; the wireless network name.

**BSSID:** Basic Service Set Identifier; identifies a particular wireless access point radio interface, commonly represented by a MAC address.

**Channel:** A selected portion of the wireless frequency band used for communication.

**Authentication:** The process used to verify a client's permission to join a wireless network.

**Encryption:** Protects wireless communication from unauthorized reading.

### 5.3 Wireless Security

Common wireless security methods include:

| Security Method | Description |
|---|---|
| Open | No wireless authentication protection |
| WEP | Legacy and insecure encryption |
| WPA | Older wireless security standard |
| WPA2 | Widely used wireless security standard |
| WPA3 | Newer wireless security standard with improved protections |

WPA2-Personal commonly uses a Pre-Shared Key (PSK) with AES-based CCMP encryption.

WPA3-Personal uses SAE authentication and provides improved security compared with older Personal modes.

### 5.4 Access Point vs Wireless Router

| Feature | Access Point | Wireless Router |
|---|---|---|
| Wireless Connectivity | Yes | Yes |
| Routing | Normally no | Yes |
| LAN Bridging | Yes | Yes |
| DHCP Server | Depends on deployment | Commonly available |
| NAT | Normally no | Commonly available |
| Main Purpose | Extend wireless LAN access | Connect and manage networks |

**Key CCNA takeaway:** A standard access point provides wireless access to an existing network; it does not necessarily perform routing or NAT.

---

## 6. Modem and Gateway

Modems and gateways are important components in network connectivity, particularly when connecting local networks to service provider infrastructure.

### 6.1 Modem

A modem is a device that performs modulation and demodulation or the corresponding signal-processing functions required by a communication technology.

It allows data communication over a particular access medium.

Examples include:

- Cable modem.
- DSL modem.
- Cellular modem.

Modern broadband equipment may integrate modem, routing, switching, and wireless access point functions into one device.

### 6.2 Gateway

A gateway provides a path or translation between different networks, protocols, or systems.

In everyday IP networking, the term default gateway normally refers to the local Layer 3 device used to reach destinations outside the local subnet.

Gateways can also perform protocol translation or application-level functions in other networking contexts.

### 6.3 Modem vs Gateway

| Feature | Modem | Gateway |
|---|---|---|
| Primary Role | Access-medium signal processing | Connects or translates between networks/systems |
| Network Layer | Depends on access technology | Depends on gateway function |
| Internet Access | Commonly part of the access connection | May provide the local path to other networks |
| Typical Example | Cable modem | Default gateway router |

**Important:** A modem is not automatically the default gateway. Many installations use separate modem/ONT and router devices, while others combine these functions in one integrated gateway.

---

## 7. Firewall Fundamentals

A firewall is a network security device or software function that controls traffic according to defined security policies.

Its purpose is to permit authorized communication and restrict unwanted or unauthorized traffic.

### 7.1 Primary Functions

- Filters inbound and outbound traffic.
- Enforces security policies.
- Controls access between network zones.
- Helps protect internal systems.
- Can inspect connection state and application traffic.
- May provide NAT, VPN, and intrusion prevention features depending on the platform.

### 7.2 Firewall Types

**Packet-Filtering Firewall**

Examines packet header information such as source IP, destination IP, protocol, and ports.

**Stateful Firewall**

Tracks connection state and uses that information when making traffic decisions.

**Next-Generation Firewall (NGFW)**

Can provide deeper inspection and additional security features, such as application awareness and intrusion prevention.

**Host-Based Firewall**

Runs on an individual endpoint and controls traffic to and from that host.

### 7.3 Firewall vs Router

| Feature | Router | Firewall |
|---|---|---|
| Main Purpose | Forward packets between networks | Enforce traffic security policies |
| Routing | Primary function | May support routing |
| Traffic Filtering | Can support ACLs | Core function |
| Connection Inspection | Platform dependent | Often supported |
| Security Enforcement | Limited or configurable | Primary responsibility |

A router can filter traffic using Access Control Lists (ACLs), but this does not automatically make it equivalent to a dedicated stateful firewall.

**Key CCNA takeaway:** Routing determines where traffic should go; firewall policy determines whether traffic should be allowed.

---

## 8. Network Interface Card (NIC)

A Network Interface Card (NIC) is a hardware or virtual interface that enables a device to communicate over a network.

NICs may provide wired Ethernet, wireless connectivity, or other network technologies.

### 8.1 NIC Functions

- Provides network connectivity.
- Sends and receives network frames.
- Uses a MAC address for Layer 2 communication.
- Interfaces with the operating system's networking stack.
- Supports link negotiation and communication features according to its capabilities.

### 8.2 Types of NICs

**Ethernet NIC**

Provides wired network connectivity through an Ethernet interface.

**Wireless NIC**

Provides wireless network connectivity through Wi-Fi.

**Virtual NIC**

Provides a network interface to a virtual machine or virtualized system.

### 8.3 MAC Address

A MAC address is commonly a 48-bit Layer 2 address represented in hexadecimal.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are used in Ethernet and Wi-Fi frame communication.

A device can have multiple NICs, and each interface can have its own MAC address.

For example, a laptop may have:

- Ethernet interface MAC address.
- Wireless interface MAC address.
- Bluetooth interface MAC address.

These addresses belong to different interfaces and should not be confused.

### 8.4 Useful Commands

Windows:

```cmd
ipconfig /all
getmac
```

Cisco switch:

```cisco
show mac address-table
```

**Key CCNA takeaway:** A NIC provides network connectivity, while its MAC address identifies the interface at Layer 2.

---

## 9. Repeater and Bridge

Repeaters and bridges are networking devices with different responsibilities.

### 9.1 Repeater

A repeater operates at the Physical Layer (Layer 1).

It regenerates or retransmits signals to extend the distance over which network communication can travel.

**Characteristics:**

- Operates at Layer 1.
- Does not make MAC-based forwarding decisions.
- Does not maintain a MAC address table.
- Extends the physical reach of a communication medium.

### 9.2 Bridge

A network bridge operates at Layer 2.

It connects LAN segments and forwards or filters Ethernet frames based on MAC addresses.

**Characteristics:**

- Operates at Layer 2.
- Learns MAC addresses.
- Can filter unnecessary traffic between segments.
- Helps separate collision domains.
- Traditional bridges are largely superseded by modern switches.

### 9.3 Repeater vs Bridge

| Feature | Repeater | Bridge |
|---|---|---|
| OSI Layer | Layer 1 | Layer 2 |
| Main Function | Regenerates signals | Connects LAN segments |
| MAC Learning | No | Yes |
| Frame Filtering | No | Yes |
| Address-Based Decisions | No | Yes |

**Key CCNA takeaway:** A repeater extends physical signal reach, whereas a bridge connects and filters Layer 2 network segments.

---

## 10. Complete Network Device Comparison

The following table summarizes the major differences between the devices covered in this topic.

| Device | OSI Layer / Function | Main Responsibility |
|---|---|---|
| Hub | Layer 1 | Repeats signals |
| Repeater | Layer 1 | Regenerates signals |
| Bridge | Layer 2 | Connects and filters LAN segments |
| Switch | Primarily Layer 2 | Forwards frames using MAC addresses |
| Router | Layer 3 | Routes packets between networks |
| Layer 3 Switch | Layer 2 and Layer 3 | Switching and IP routing |
| Access Point | Layer 2 bridging with wireless PHY | Wireless LAN connectivity |
| Modem | Access technology dependent | Communication over service provider medium |
| Gateway | Function dependent | Connects or translates between networks/systems |
| Firewall | Security function across network layers | Controls traffic using security policies |
| NIC | Interface hardware | Provides network connectivity |

### Collision Domains and Broadcast Domains

**Collision Domain**

A network area in which simultaneous transmissions can collide in traditional shared-medium Ethernet.

- A hub creates one shared collision domain.
- Each switch port provides a separate collision domain.

**Broadcast Domain**

A network area in which Layer 2 broadcasts are forwarded.

- A traditional Layer 2 switch forwards broadcasts within the same VLAN.
- Each VLAN forms a separate Layer 2 broadcast domain.
- A router separates broadcast domains between its routed interfaces.

---

## 11. Real-World Network Architecture

A typical small office network may include:

1. ISP access equipment such as a modem or ONT.
2. A router or integrated gateway.
3. A firewall or security function.
4. One or more Ethernet switches.
5. Wireless access points.
6. End devices such as PCs, laptops, printers, and servers.

### Example Architecture

```text
              Internet
                  |
             ISP Network
                  |
              Modem / ONT
                  |
           Router / Firewall
                  |
             Core Switch
             /         \
       Access Switch   Access Point
          /    \            |
         PC   Printer      Laptop
```

This is a conceptual example. Actual network designs vary depending on the organization, security requirements, scale, and available equipment.

### How Devices Work Together

- ISP equipment provides connectivity to the service provider.
- Router forwards traffic between IP networks.
- Firewall applies security policies.
- Switch connects wired devices within the LAN.
- Access Point connects wireless clients to the LAN.
- NIC enables individual endpoints to communicate.
- Repeater or bridge may be used where specific connectivity requirements exist.

Understanding the responsibilities of each device makes network design and troubleshooting easier.

---

## 12. Important CCNA Exam Concepts

Remember these fundamental distinctions:

1. Hub = Physical Layer signal repetition.
2. Switch = MAC-based Ethernet frame forwarding.
3. Router = IP packet forwarding between networks.
4. Layer 2 switch = Primarily MAC-based forwarding.
5. Layer 3 switch = Switching plus routing capabilities.
6. Access Point = Wireless client connectivity to a LAN.
7. Modem = Access-medium signal processing.
8. Default Gateway = Next-hop device for destinations outside the local subnet.
9. Firewall = Traffic filtering and security policy enforcement.
10. NIC = Network interface hardware or virtual interface.
11. Repeater = Physical signal regeneration.
12. Bridge = Layer 2 segment connectivity and MAC-based filtering.
13. Each switch port creates a separate collision domain.
14. Each VLAN is a separate broadcast domain.
15. Routers separate broadcast domains between routed interfaces.

---

## 13. Practical Implementation

The concepts covered in this theory section are reinforced through a Cisco Packet Tracer mini-lab.

### Mini-Lab-06: Network Devices and Components

The practical implementation demonstrates:

- Router-based communication between two IP networks.
- Ethernet switching and MAC address learning.
- Wireless connectivity through an Access Point.
- End-device NIC addressing.
- Default gateway configuration.
- ARP Request and ARP Reply behavior.
- ARP cache verification.
- Routing table verification.
- End-to-end connectivity testing.

**Practical Lab:** [Open Mini-Lab-06 – Network Devices and Components](Mini-Lab-06/README.md)

---

## 14. Conclusion

Network devices form the foundation of modern communication infrastructure.

Understanding the differences between hubs, switches, routers, Layer 3 switches, wireless access points, modems, gateways, firewalls, NICs, repeaters, and bridges is essential for building and troubleshooting networks.

This topic establishes the theoretical foundation required for further CCNA studies, particularly switching, routing, wireless networking, network security, and infrastructure troubleshooting.

**Theory completed. Practical implementation and verification are documented separately in Mini-Lab-06.**
