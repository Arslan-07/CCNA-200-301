# Mini-Lab-06 — Network Devices and Components

![CCNA](https://img.shields.io/badge/CCNA-200--301-blue)
![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-green)
![Lab Type](https://img.shields.io/badge/Lab-Practical-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Lab Overview

This practical lab demonstrates the roles, functions, and interactions of fundamental networking devices in a small routed network.

Using Cisco Packet Tracer, a network was designed and implemented with one router, two Layer 2 switches, two wired PCs, one wireless access point, and one wireless laptop.

The practical exercises demonstrate:

- Router-based communication between two IPv4 networks.
- Ethernet switching and dynamic MAC address learning.
- Wireless connectivity through an Access Point.
- IPv4 addressing and default gateway configuration.
- ARP Request and ARP Reply operations.
- ARP cache and router ARP table verification.
- Routing table inspection.
- ICMP-based connectivity testing.
- Packet-level analysis using Cisco Packet Tracer Simulation Mode.

The lab combines theoretical networking concepts with practical configuration, troubleshooting, and verification.

## 2. Lab Objectives

The main objectives were to:

1. Understand the functions of routers, switches, wireless access points, and network interface cards.
2. Connect two different IPv4 networks through a router.
3. Configure router interfaces with static IPv4 addresses.
4. Verify router interface status using Cisco IOS commands.
5. Examine directly connected and local routes.
6. Observe dynamic MAC address learning on Layer 2 switches.
7. Configure a wireless access point using WPA2-PSK and AES.
8. Connect a wireless laptop to the access point.
9. Understand how a default gateway enables communication with remote networks.
10. Analyze ARP Requests and Replies in Simulation Mode.
11. Inspect ARP caches on end devices and the router.
12. Verify communication between wired and wireless devices.

## 3. Network Topology

The practical topology consists of two separate IPv4 LANs interconnected through Router0.

- LAN 1: `192.168.60.0/24`
- LAN 2: `192.168.70.0/24`

Router0 provides Layer 3 connectivity between the two networks.

Switch0 connects PC0 to LAN 1, while Switch1 connects PC1 and Access Point0 to LAN 2. Laptop0 accesses LAN 2 wirelessly through Access Point0.

### 3.1 Network Topology Diagram

![Complete Mini-Lab-06 Network Topology](Network-Topology.png)

### 3.2 Device Inventory

| Device | Model / Type | Quantity | Function |
|---|---|---:|---|
| Router0 | Cisco 1941 | 1 | Layer 3 routing between LANs |
| Switch0 | Cisco 2960 | 1 | Ethernet switching in LAN 1 |
| Switch1 | Cisco 2960 | 1 | Ethernet switching in LAN 2 |
| PC0 | End Device | 1 | Wired network client |
| PC1 | End Device | 1 | Wired network client |
| Access Point0 | Access Point-PT | 1 | Wireless network access |
| Laptop0 | Wireless Laptop | 1 | Wireless network client |

### 3.3 Physical and Wireless Connections

| Source Device | Source Interface | Destination Device | Destination Interface / Connection |
|---|---|---|---|
| Router0 | GigabitEthernet0/0 | Switch0 | GigabitEthernet0/1 |
| Router0 | GigabitEthernet0/1 | Switch1 | GigabitEthernet0/1 |
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | Switch1 | FastEthernet0/1 |
| Access Point0 | Ethernet uplink | Switch1 | GigabitEthernet0/2 |
| Laptop0 | Wireless0 | Access Point0 | Wireless association |

All wired connections use Copper Straight-Through cables. Laptop0 connects to Access Point0 wirelessly.

## 4. IPv4 Addressing Scheme

The network uses two `/24` IPv4 subnets.

### 4.1 IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | 192.168.60.1 | 255.255.255.0 | N/A |
| Router0 | GigabitEthernet0/1 | 192.168.70.1 | 255.255.255.0 | N/A |
| PC0 | FastEthernet0 | 192.168.60.10 | 255.255.255.0 | 192.168.60.1 |
| PC1 | FastEthernet0 | 192.168.70.10 | 255.255.255.0 | 192.168.70.1 |
| Laptop0 | Wireless0 | 192.168.70.20 | 255.255.255.0 | 192.168.70.1 |

### 4.2 Addressing Observations

- PC0 belongs to LAN 1 (`192.168.60.0/24`).
- PC1 and Laptop0 belong to LAN 2 (`192.168.70.0/24`).
- Router0 provides the default gateway for each subnet.
- End devices use manually configured IPv4 addresses.
- DHCP and DNS servers were not configured in this lab.

### 4.3 PC0 IP Configuration

![PC0 IPv4 Configuration](IP-Configuration-PC0.png)

### 4.4 PC1 IP Configuration

![PC1 IPv4 Configuration](IP-Configuration-PC1.png)

### 4.5 Laptop0 IP Configuration

![Laptop0 IPv4 Configuration](IP-Configuration-Laptop0.png)

## 5. Router Configuration and Verification

Router0 is the central Layer 3 device responsible for communication between the two IPv4 networks.

Its two GigabitEthernet interfaces were configured with the gateway addresses for their respective subnets.

### 5.1 Router0 Configuration

The following Cisco IOS commands were used:

```cisco
enable
configure terminal
hostname Router0

interface gigabitEthernet 0/0
ip address 192.168.60.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.70.1 255.255.255.0
no shutdown
exit

end
```

### 5.2 Interface Status Verification

Command:

```cisco
show ip interface brief
```

Observed output:

```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.60.1    YES manual up                    up
GigabitEthernet0/1     192.168.70.1    YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```

**Analysis:**

- GigabitEthernet0/0 is configured with `192.168.60.1`.
- GigabitEthernet0/1 is configured with `192.168.70.1`.
- Both routed physical interfaces show `up/up`.
- VLAN1 is administratively down, but this does not prevent the two physical routed interfaces from operating.

**Screenshot evidence:**

![Router0 IP Interface Status](Router0-IP-Interface-Status.png)

![Router0 IP Interface Status After ARP](Router0-IP-Interface-Status-After-ARP.png)

### 5.3 Routing Table Verification

Command:

```cisco
show ip route
```

Observed routing-table entries:

```text
Gateway of last resort is not set

192.168.60.0/24 is variably subnetted, 2 subnets, 2 masks
C 192.168.60.0/24 is directly connected, GigabitEthernet0/0
L 192.168.60.1/32 is directly connected, GigabitEthernet0/0

192.168.70.0/24 is variably subnetted, 2 subnets, 2 masks
C 192.168.70.0/24 is directly connected, GigabitEthernet0/1
L 192.168.70.1/32 is directly connected, GigabitEthernet0/1
```

**Route code explanation:**

- `C` — Connected route: a network directly connected to the router.
- `L` — Local route: the router's own interface IP address, represented as a `/32` host route.

**Analysis:**

Router0 automatically installed connected and local routes for both operational interfaces.

Since both LANs are directly connected to Router0, no static routes or dynamic routing protocols were required for communication between these two networks.

A default route was not configured because this lab only required communication between the directly connected LANs.

**Screenshot evidence:**

![Router0 Routing Table](Router0-Routing-Table.png)

## 6. Ethernet Switching and MAC Address Learning

Layer 2 switches learn MAC addresses by examining the source MAC address of incoming Ethernet frames.

They associate each learned MAC address with the interface on which the frame arrived.

This lab demonstrated dynamic MAC address learning on Switch0 and Switch1.

### 6.1 Switch0 MAC Address Learning

Command:

```cisco
show mac address-table
```

After PC0 generated traffic, the observed entries included:

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0003.E4CC.C56D | DYNAMIC | Fa0/1 |
| 1 | 00D0.BA03.D301 | DYNAMIC | Gig0/1 |

**Analysis:**

- `0003.E4CC.C56D` belongs to PC0 and was learned on Fa0/1.
- `00D0.BA03.D301` belongs to Router0's LAN 1 interface and was learned on Gig0/1.
- Both entries were dynamically learned.

### 6.2 Switch1 MAC Address Learning

After PC1 and Laptop0 generated network traffic, Switch1 displayed the following entries:

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0001.97C1.776C | DYNAMIC | Gig0/2 |
| 1 | 0001.C7B6.3E98 | DYNAMIC | Fa0/1 |
| 1 | 00D0.BA03.D302 | DYNAMIC | Gig0/1 |

**MAC address identification:**

- `0001.97C1.776C` belongs to Laptop0's wireless NIC and was learned on Gig0/2.
- `0001.C7B6.3E98` belongs to PC1 and was learned on Fa0/1.
- `00D0.BA03.D302` belongs to Router0's LAN 2 interface and was learned on Gig0/1.

The Laptop0 MAC address was learned through the access point's Ethernet uplink connected to Switch1 Gig0/2.

**Important:** These entries demonstrate source-MAC learning. They do not identify Access Point0's own MAC address.

The observed entries belong to VLAN 1. No additional VLAN configuration was implemented in this lab.

### 6.2.1 Switch1 MAC Address Table — After Laptop0 Traffic

The following screenshot provides practical evidence of dynamic MAC address learning on Switch1 after Laptop0 generated traffic.

![Switch1 MAC Address Table After Laptop0 Traffic](Switch1-MAC-Address-Table-After-Laptop0-Traffic.png)

**Verification:**

| MAC Address | Learned Port | Associated Device |
|---|---|---|
| 0001.97C1.776C | Gig0/2 | Laptop0 |
| 0001.C7B6.3E98 | Fa0/1 | PC1 |
| 00D0.BA03.D302 | Gig0/1 | Router0 |

**Observation:** Switch1 learned Laptop0's wireless NIC MAC address through GigabitEthernet0/2, the port connected to Access Point0.

## 7. Wireless Access Point Configuration

Access Point0 provides wireless connectivity to Laptop0 and bridges the wireless client into LAN 2.

The access point is connected to Switch1 through its Ethernet uplink.

### 7.1 Access Point0 Wireless Settings

| Setting | Configured Value |
|---|---|
| Device | Access Point0 |
| SSID | CCNA-LAB-WIFI |
| Port Status | On |
| Wireless Band | 2.4 GHz |
| Channel | 6 |
| Coverage Range | 140 meters |
| Authentication | WPA2-PSK |
| Encryption | AES |

A pre-shared key was configured for wireless authentication. The key is intentionally not reproduced in this public documentation.

**Screenshot evidence:**

![Access Point Wireless Configuration](Access-Point-Wireless-Configuration.png)

### 7.2 Laptop0 Wireless Association

Laptop0 connected to the configured SSID using its Wireless0 interface.

The wireless client showed:

- Infrastructure Mode.
- Wireless-N Notebook Adapter.
- Adapter status: Active.
- Successful association with the access point.

**Screenshot evidence:**

![Laptop0 Wireless Association](Laptop0-Wireless-Association.png)

### 7.3 Access Point Function

Access Point0 operates as a Layer 2 wireless bridge in this topology.

It provides connectivity between the wireless client and the wired LAN. It does not perform inter-subnet routing; Router0 performs that function.

Laptop0 uses a manually configured IPv4 address on its wireless interface.

## 8. ARP Fundamentals and Packet-Level Analysis

Address Resolution Protocol (ARP) resolves an IPv4 address into the corresponding MAC address on a local IPv4 network.

When a host needs to send an Ethernet frame to a destination on its local subnet, it needs the destination MAC address.

When the destination belongs to a remote subnet, the host resolves the MAC address of its default gateway instead.

This process was examined through Packet Tracer Simulation Mode.

### 8.1 PC0 Generates an ARP Request

PC0 uses:

- IPv4 address: `192.168.60.10`
- Default gateway: `192.168.60.1`

When PC0 needed to communicate with a device outside its local subnet, it first needed the MAC address of its default gateway.

The observed ARP Request contained:

| Field | Observed Value |
|---|---|
| Ethernet Source MAC | 0003.E4CC.C56D |
| Ethernet Destination MAC | FFFF.FFFF.FFFF |
| ARP Sender IP | 192.168.60.10 |
| ARP Target IP | 192.168.60.1 |
| Ethernet Delivery | Broadcast |

**Analysis:**

PC0 sent a broadcast ARP Request because it did not yet know the gateway's MAC address.

The target protocol address was `192.168.60.1`, not PC1's IP address, because PC1 belongs to a different subnet.

**Screenshot evidence:**

![PC0 ARP Request PDU Details](PC0-ARP-Request-PDU-Details.png)

### 8.2 Switch0 Forwards the ARP Request

Switch0 received the ARP Request through FastEthernet0/1.

It forwarded the broadcast frame toward Router0 through GigabitEthernet0/1.

| Field | Observation |
|---|---|
| Ingress Interface | Fa0/1 |
| Observed Egress Interface | Gig0/1 |
| Ethernet Destination | FFFF.FFFF.FFFF |
| Frame Type | Broadcast |

**Analysis:**

Switch0 forwards broadcast frames within the same VLAN through eligible ports, excluding the ingress port.

The observed PDU event confirms forwarding toward Router0 through GigabitEthernet0/1.

**Screenshot evidence:**

![Switch0 ARP Request Forwarding](Switch0-ARP-Request-Forwarding.png)

### 8.3 Router0 Receives the ARP Request and Sends a Reply

Router0 received the ARP Request on GigabitEthernet0/0.

The requested IPv4 address, `192.168.60.1`, belongs to Router0's interface. Router0 therefore responded with an ARP Reply.

Observed ARP Reply details:

| Field | Observed Value |
|---|---|
| Ethernet Source MAC | 00D0.BA03.D301 |
| Ethernet Destination MAC | 0003.E4CC.C56D |
| ARP Sender IP | 192.168.60.1 |
| ARP Target IP | 192.168.60.10 |

The ARP Reply provided PC0 with the MAC address of its default gateway.

**Screenshot evidence:**

![Router0 ARP Request and Reply](Router0-ARP-Request-and-Reply.png)

### 8.4 Switch0 Forwards the ARP Reply

Switch0 received the ARP Reply through GigabitEthernet0/1.

It forwarded the frame to PC0 through FastEthernet0/1.

| Field | Observed Value |
|---|---|
| Ingress Interface | Gig0/1 |
| Egress Interface | Fa0/1 |
| Source MAC | 00D0.BA03.D301 |
| Destination MAC | 0003.E4CC.C56D |

Unlike the ARP Request, the observed ARP Reply was a unicast Ethernet frame.

**Screenshot evidence:**

![Switch0 ARP Reply Forwarding](Switch0-ARP-Reply-Forwarding.png)

### 8.5 PC0 Receives the ARP Reply

PC0 received the ARP Reply from Router0.

The Ethernet destination MAC was PC0's own MAC address, `0003.E4CC.C56D`.

PC0 could now use the learned gateway MAC address for Ethernet delivery to its default gateway.

**Screenshot evidence:**

![PC0 ARP Reply Reception](PC0-ARP-Reply-Reception.png)

### 8.6 PC0 ARP Cache Verification

Command:

```text
arp -a
```

Observed entry:

```text
192.168.60.1    00d0.ba03.d301    dynamic
```

**Analysis:**

PC0 successfully learned the MAC address associated with its default gateway.

This confirms the gateway ARP resolution process.

**Screenshot evidence:**

![PC0 ARP Cache Verification](PC0-ARP-Cache-Verification.png)

## 9. Router ARP Table Verification

Router0's ARP table was inspected using:

```cisco
show arp
```

Observed entries included:

| Protocol Address | Hardware Address | Interface |
|---|---|---|
| 192.168.60.1 | 00D0.BA03.D301 | GigabitEthernet0/0 |
| 192.168.60.10 | 0003.E4CC.C56D | GigabitEthernet0/0 |
| 192.168.70.1 | 00D0.BA03.D302 | GigabitEthernet0/1 |
| 192.168.70.10 | 0001.C7B6.3E98 | GigabitEthernet0/1 |

**Analysis:**

- Router0 has its own interface MAC address on each routed interface.
- It learned PC0's MAC address on LAN 1.
- It learned PC1's MAC address on LAN 2.
- The ARP table provides IP-to-MAC mappings used for local Ethernet delivery.

**Screenshot evidence:**

![Router0 ARP Table](Router0-ARP-Table.png)

## 10. ARP Verification on PC1 and Laptop0

ARP cache inspection was also performed on PC1 and Laptop0.

### 10.1 PC1 ARP Cache

Command:

```text
arp -a
```

Observed entry:

```text
192.168.70.1    00d0.ba03.d302    dynamic
```

**Analysis:**

PC1 learned the MAC address of Router0's LAN 2 interface, which is its default gateway.

**Screenshot evidence:**

![PC1 ARP Cache Verification](PC1-ARP-Cache-Verification.png)

### 10.2 Laptop0 ARP Cache Before Communication

Before generating network traffic, Laptop0 displayed:

```text
No ARP Entries Found
```

This provided the initial ARP cache state for the experiment.

**Screenshot evidence:**

![Laptop0 ARP Cache Before Communication](Laptop0-ARP-Cache-Before-Communication.png)

### 10.3 Laptop0 ARP Cache After Communication

After communicating with the gateway and other devices, Laptop0's ARP cache contained:

```text
192.168.70.1     00d0.ba03.d302    dynamic
192.168.70.10    0001.c7b6.3e98    dynamic
```

**Analysis:**

- `192.168.70.1` maps to Router0's LAN 2 interface MAC address.
- `192.168.70.10` maps to PC1's MAC address.

Laptop0 therefore learned the MAC addresses of its default gateway and a local network device.

**Screenshot evidence:**

![Laptop0 ARP Resolution Verification](Laptop0-ARP-Resolution-Verification.png)

## 11. End-to-End Connectivity Testing

Connectivity was tested using the `ping` command, which uses ICMP Echo Request and Echo Reply messages.

The tests verified communication within each LAN, between the two routed LANs, and between wired and wireless devices.

### 11.1 Connectivity Results

| Source | Destination | Destination IP | Observed Result |
|---|---|---|---|
| PC0 | PC1 | 192.168.70.10 | 4/4 replies, 0% loss |
| PC1 | PC0 | 192.168.60.10 | 4/4 replies, 0% loss |
| Laptop0 | PC0 | 192.168.60.10 | 4/4 replies, 0% loss |
| PC0 | Laptop0 | 192.168.70.20 | 4/4 replies, 0% loss |
| Laptop0 | Router0 gateway | 192.168.70.1 | 4/4 replies, 0% loss |
| Laptop0 | PC1 | 192.168.70.10 | 4/4 replies, 0% loss |
| Laptop0 | PC0 | 192.168.60.10 | 4/4 replies, 0% loss |

### 11.2 Connectivity Analysis

**PC0 to PC1**

PC0 successfully communicated with PC1 across the two different IPv4 networks. Router0 provided the required Layer 3 forwarding.

**PC1 to PC0**

The reverse-direction test also succeeded, confirming bidirectional connectivity between the wired clients in the two LANs.

**Laptop0 to PC0**

Laptop0 successfully communicated with PC0 through its wireless association with Access Point0 and the routed network path.

**PC0 to Laptop0**

The reverse-direction test also succeeded, confirming connectivity between the wired PC and wireless laptop.

**Laptop0 to Gateway and PC1**

Laptop0 successfully reached its local default gateway and PC1 on the same subnet.

### 11.3 TTL Observations

Successful ping outputs showed different TTL values:

- Gateway responses: TTL 255.
- PC1 responses: TTL 128.
- PC0 responses across Router0: TTL 127.

These values are consistent with different initial TTL values and the decrement introduced when a packet is routed.

TTL can provide a useful diagnostic clue, but it does not independently establish the operating system or identity of a responding device.

**Additional observation:** During one earlier PC0-to-PC1 test, the first echo request timed out while the following three succeeded. Later tests completed with 0% packet loss. The initial timeout was observed during the ARP/ICMP experiment, but its exact cause was not independently established.

## 12. Key Technical Concepts Demonstrated

| Networking Concept | Practical Demonstration |
|---|---|
| Router | Connected two separate IPv4 networks |
| Layer 3 Routing | Forwarded packets between LAN 1 and LAN 2 |
| Layer 2 Switching | Dynamically learned source MAC addresses |
| MAC Address Table | Mapped MAC addresses to switch ports |
| Wireless Access Point | Provided wireless access to LAN 2 |
| NIC | Provided network interfaces and MAC addresses |
| Default Gateway | Provided the next hop for remote-subnet traffic |
| ARP | Resolved local IPv4 addresses into MAC addresses |
| ARP Request | Broadcast to discover a target MAC address |
| ARP Reply | Returned the requested MAC address |
| ICMP | Verified connectivity using ping |
| Routing Table | Displayed connected and local routes |

## 13. Important Practical Observations

1. A switch learns MAC addresses from the source MAC field of incoming Ethernet frames.
2. An ARP Request is broadcast within its local Layer 2 broadcast domain.
3. An ARP Reply is normally transmitted as a unicast Ethernet frame.
4. A host communicating with a remote subnet resolves the MAC address of its default gateway rather than the remote host's MAC address.
5. A router connects separate IP networks and forwards packets using its routing table.
6. A wireless access point provides wireless-to-wired Layer 2 connectivity in this topology.
7. A wireless client's MAC address can be learned by the switch through the access point's wired uplink.
8. Successful ICMP tests demonstrate connectivity between the tested endpoints.
9. Connected routes are automatically installed when the corresponding router interfaces are configured and operational.
10. ARP caches maintain recently learned IP-to-MAC mappings.

## 14. Lab Scope and Limitations

This practical lab concentrated on routers, Layer 2 switches, wireless access points, NICs, ARP, IPv4 addressing, and basic network connectivity.

The following topics were covered theoretically but were not implemented as separate devices or configurations in this practical topology:

- Dedicated modem or ONT.
- Dedicated firewall appliance and firewall policy configuration.
- Layer 3 switch configuration.
- Repeater and standalone bridge configuration.
- DHCP server configuration.
- Static or dynamic routing beyond the directly connected networks.
- Additional VLAN creation and inter-VLAN routing.

Router0 was used for routing between two directly connected LANs. It was not configured as a dedicated firewall.

## 15. Project Files and Screenshot Evidence

The complete Cisco Packet Tracer project is included in this directory.

### 15.1 Packet Tracer Project

**Project filename:** `Mini-Lab-06.pkt`

[Open Mini-Lab-06 Packet Tracer Project](Mini-Lab-06.pkt)

### 15.2 Screenshot Evidence Index

All 20 PNG screenshots are stored in the same directory as this README.

| No. | Screenshot Filename | Description |
|---:|---|---|
| 1 | `Network-Topology.png` | Complete network topology |
| 2 | `Access-Point-Wireless-Configuration.png` | Access point wireless configuration |
| 3 | `IP-Configuration-Laptop0.png` | Laptop0 IPv4 configuration |
| 4 | `IP-Configuration-PC0.png` | PC0 IPv4 configuration |
| 5 | `IP-Configuration-PC1.png` | PC1 IPv4 configuration |
| 6 | `Laptop0-ARP-Cache-Before-Communication.png` | Laptop0 ARP cache before communication |
| 7 | `Laptop0-ARP-Resolution-Verification.png` | Laptop0 ARP cache after communication |
| 8 | `Laptop0-Wireless-Association.png` | Laptop0 wireless association |
| 9 | `PC0-ARP-Cache-Verification.png` | PC0 ARP cache verification |
| 10 | `PC0-ARP-Reply-Reception.png` | PC0 receives ARP Reply |
| 11 | `PC0-ARP-Request-PDU-Details.png` | PC0 ARP Request PDU details |
| 12 | `PC1-ARP-Cache-Verification.png` | PC1 ARP cache verification |
| 13 | `Router0-ARP-Request-and-Reply.png` | Router0 ARP packet analysis |
| 14 | `Router0-ARP-Table.png` | Router0 ARP table |
| 15 | `Router0-IP-Interface-Status-After-ARP.png` | Router interface status after ARP activity |
| 16 | `Router0-IP-Interface-Status.png` | Router interface status |
| 17 | `Router0-Routing-Table.png` | Router routing table |
| 18 | `Switch0-ARP-Reply-Forwarding.png` | Switch0 forwards ARP Reply |
| 19 | `Switch0-ARP-Request-Forwarding.png` | Switch0 forwards ARP Request |
| 20 | `Switch1-MAC-Address-Table-After-Laptop0-Traffic.png` | Switch1 MAC learning after Laptop0 traffic |

## 16. How to Reproduce the Lab

1. Open Cisco Packet Tracer.
2. Open `Mini-Lab-06.pkt`.
3. Inspect the topology and device connections.
4. Verify Router0's interface configuration.
5. Inspect the routing table using `show ip route`.
6. Verify the IPv4 configuration of PC0, PC1, and Laptop0.
7. Confirm Laptop0's wireless association with Access Point0.
8. Generate network traffic using the `ping` command.
9. Inspect switch MAC address tables using `show mac address-table`.
10. Inspect end-device ARP caches using `arp -a`.
11. Inspect Router0's ARP table using `show arp`.
12. Use Simulation Mode to observe ARP Request and ARP Reply forwarding.

## 17. Conclusion

This practical lab demonstrated how different networking devices work together to provide wired and wireless connectivity across separate IPv4 networks.

Router0 successfully connected the `192.168.60.0/24` and `192.168.70.0/24` networks. Switch0 and Switch1 dynamically learned MAC addresses, while Access Point0 provided wireless connectivity to Laptop0.

ARP packet analysis demonstrated how a host discovers the MAC address of its default gateway and how switches forward broadcast ARP Requests and unicast ARP Replies.

The successful connectivity tests confirmed communication between the tested wired and wireless endpoints, including communication across the two routed LANs.

Overall, this lab strengthened practical understanding of network devices, Ethernet switching, IPv4 routing, wireless access, MAC address learning, ARP resolution, and ICMP-based connectivity verification.

---

**Project:** CCNA 200-301  
**Topic:** Network Devices and Components  
**Practical Lab:** Mini-Lab-06  
**Simulation Platform:** Cisco Packet Tracer  
**Project File:** `Mini-Lab-06.pkt`  
**Screenshot Evidence:** 20 PNG files
