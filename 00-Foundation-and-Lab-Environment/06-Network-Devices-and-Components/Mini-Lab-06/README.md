# Mini-Lab-06 — Network Devices and Components

![Cisco Networking](https://img.shields.io/badge/Cisco-CCNA%20200--301-blue)
![Platform](https://img.shields.io/badge/Platform-Packet%20Tracer-green)
![Lab Type](https://img.shields.io/badge/Lab-Practical-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Lab Overview

This practical lab demonstrates the roles and interactions of fundamental networking devices in a small routed network.

Using Cisco Packet Tracer, a network was constructed with one router, two switches, two wired PCs, one wireless access point, and one wireless laptop.

The lab focuses on how switches learn MAC addresses, how routers connect different IP networks, how wireless clients join a LAN through an access point, and how ARP resolves IPv4 addresses into MAC addresses.

The practical work also includes router interface verification, routing-table inspection, ARP-table inspection, Simulation Mode packet analysis, and end-to-end connectivity testing.

## 2. Lab Objectives

By completing this lab, the following concepts were demonstrated:

- Identify the roles of routers, switches, wireless access points, PCs, and NICs.
- Connect two different IPv4 networks through a router.
- Configure router interfaces with static IPv4 addresses.
- Verify interface status and directly connected routes.
- Understand how switches dynamically learn source MAC addresses.
- Configure a wireless access point using WPA2-PSK authentication and AES encryption.
- Associate a wireless laptop with the access point.
- Understand the role of a default gateway when communicating with a remote subnet.
- Observe ARP Request and ARP Reply messages in Simulation Mode.
- Inspect ARP caches on end devices and the router.
- Verify connectivity between wired and wireless devices across different networks.

## 3. Network Topology

The topology consists of two separate IPv4 LANs connected through a Cisco router.

- LAN 1 uses network `192.168.60.0/24`.
- LAN 2 uses network `192.168.70.0/24`.
- Router0 provides Layer 3 connectivity between these networks.
- Switch0 connects PC0 to LAN 1.
- Switch1 connects PC1 and the wireless access point to LAN 2.
- Laptop0 connects wirelessly through Access Point0.

### Topology Diagram

![Mini-Lab-06 Network Topology](Network-Topology.png)

### 3.1 Device Inventory

| Device | Model / Type | Quantity | Function |
|---|---|---:|---|
| Router0 | Cisco 1941 | 1 | Connects the two IP networks |
| Switch0 | Cisco 2960 | 1 | Connects LAN 1 devices |
| Switch1 | Cisco 2960 | 1 | Connects LAN 2 devices |
| PC0 | End Device | 1 | Wired client in LAN 1 |
| PC1 | End Device | 1 | Wired client in LAN 2 |
| Access Point0 | Access Point-PT | 1 | Provides wireless LAN access |
| Laptop0 | Wireless Laptop | 1 | Wireless client in LAN 2 |

### 3.2 Physical and Wireless Connections

| Source Device | Interface | Destination Device | Interface / Connection |
|---|---|---|---|
| Router0 | GigabitEthernet0/0 | Switch0 | GigabitEthernet0/1 |
| Router0 | GigabitEthernet0/1 | Switch1 | GigabitEthernet0/1 |
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | Switch1 | FastEthernet0/1 |
| Access Point0 | Ethernet uplink | Switch1 | GigabitEthernet0/2 |
| Laptop0 | Wireless0 | Access Point0 | Wireless association |

All wired connections use Copper Straight-Through cables. Laptop0 connects wirelessly; no Ethernet cable is used for its connection.

## 4. IPv4 Addressing Scheme

The network uses two different `/24` IPv4 subnets.

### 4.1 IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | 192.168.60.1 | 255.255.255.0 | N/A |
| Router0 | GigabitEthernet0/1 | 192.168.70.1 | 255.255.255.0 | N/A |
| PC0 | FastEthernet0 | 192.168.60.10 | 255.255.255.0 | 192.168.60.1 |
| PC1 | FastEthernet0 | 192.168.70.10 | 255.255.255.0 | 192.168.70.1 |
| Laptop0 | Wireless0 | 192.168.70.20 | 255.255.255.0 | 192.168.70.1 |

**Addressing observations:**

- PC0 belongs to `192.168.60.0/24`.
- PC1 and Laptop0 belong to `192.168.70.0/24`.
- Router0 has an interface in each subnet.
- Both end-device LANs use the router interface in their respective subnet as the default gateway.
- The end devices use manually assigned IPv4 addresses.
- DHCP and DNS servers were not configured in this lab.

### 4.2 IP Configuration Evidence

**PC0**

![PC0 IP Configuration](IP-Configuration-PC0.png)

**PC1**

![PC1 IP Configuration](IP-Configuration-PC1.png)

**Laptop0**

![Laptop0 IP Configuration](IP-Configuration-Laptop0.png)

## 5. Router Configuration

Router0 is the central Layer 3 device connecting the two networks.

Its GigabitEthernet interfaces were assigned the gateway addresses for their respective subnets.

### 5.1 Configuration Commands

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

The following command was used:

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
- Both physical routed interfaces are `up/up`.
- Router0 can use both interfaces for communication with their directly connected networks.
- VLAN1 is administratively down; it is not required for the two routed physical interfaces used in this lab.

**Screenshot evidence:**

![Router0 Interface Status](Router0-IP-Interface-Status.png)

![Router0 Interface Status After ARP](Router0-IP-Interface-Status-After-ARP.png)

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

**Analysis:**

The routing table contains two important route types:

- `C` — Connected route: identifies a network directly connected to the router.
- `L` — Local route: identifies the router's own interface IP address as a `/32` host route.

Router0 automatically installs these routes when its interfaces are configured and operational.

Because both networks are directly connected to Router0, no static route or dynamic routing protocol is required for communication between these two LANs.

A default route was not configured, which is acceptable for this lab because communication is limited to the two directly connected networks.

**Screenshot evidence:**

![Router0 Routing Table](Router0-Routing-Table.png)

## 6. Switch MAC Address Learning

Ethernet switches learn MAC addresses by examining the source MAC address of incoming frames.

The switch records the source MAC address and the interface on which the frame arrived in its MAC address table.

This lab demonstrated dynamic MAC address learning on both switches.

### 6.1 Switch0 MAC Address Table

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

- `0003.E4CC.C56D` is PC0's MAC address, learned on FastEthernet0/1.
- `00D0.BA03.D301` is the Router0 MAC address on its LAN 1 interface, learned on GigabitEthernet0/1.
- Both entries are dynamic.

### 6.2 Switch1 MAC Address Table

After PC1 and Laptop0 generated traffic, the observed entries were:

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 1 | 0001.97C1.776C | DYNAMIC | Gig0/2 |
| 1 | 0001.C7B6.3E98 | DYNAMIC | Fa0/1 |
| 1 | 00D0.BA03.D302 | DYNAMIC | Gig0/1 |

**Analysis:**

- `0001.C7B6.3E98` is PC1's MAC address, learned on FastEthernet0/1.
- `00D0.BA03.D302` is Router0's LAN 2 interface MAC address, learned on GigabitEthernet0/1.
- `0001.97C1.776C` is Laptop0's wireless NIC MAC address, learned on GigabitEthernet0/2 through the access point's Ethernet uplink.

This confirms that Switch1 learned Laptop0's source MAC address through the port connected to Access Point0.

**Important:** These entries demonstrate source-MAC learning. They do not identify the access point's own MAC address.

The switches used VLAN 1 in the observed MAC address tables. No additional VLAN configuration was part of this lab.

## 7. Wireless Access Point Configuration

Access Point0 provides wireless connectivity to Laptop0 and bridges the wireless client into LAN 2.

The access point is connected to Switch1 through its Ethernet uplink.

### 7.1 Wireless Configuration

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

A pre-shared key was configured for wireless authentication. Its value is intentionally not reproduced in this public README.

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

### 7.3 Wireless Access Point Function

Access Point0 operates as a Layer 2 wireless bridge in this topology.

It provides connectivity between the wireless client and the wired LAN. It does not perform the inter-subnet routing function; Router0 performs that function.

Laptop0 receives its IPv4 configuration from the static configuration assigned to its wireless interface.

## 8. ARP Fundamentals and Practical Verification

Address Resolution Protocol (ARP) resolves an IPv4 address into the corresponding MAC address on a local IPv4 network.

A device uses ARP when it needs the destination MAC address for local Ethernet delivery.

If the destination IP belongs to a remote subnet, the sender resolves the MAC address of its default gateway rather than attempting to resolve the remote host's MAC address directly.

This behavior was demonstrated using PC0 and Router0.

### 8.1 PC0 ARP Request

PC0 was configured with:

- IPv4 address: `192.168.60.10`
- Default gateway: `192.168.60.1`

When PC0 needed to communicate outside its local subnet, it first needed the MAC address associated with its default gateway.

The observed ARP Request contained:

| Field | Value |
|---|---|
| Ethernet Source MAC | 0003.E4CC.C56D |
| Ethernet Destination MAC | FFFF.FFFF.FFFF |
| ARP Sender IP | 192.168.60.10 |
| ARP Target IP | 192.168.60.1 |
| Frame Type | Broadcast |

**Analysis:**

PC0 sent a broadcast ARP Request because it did not yet know the gateway's MAC address.

The target protocol address was `192.168.60.1`, not PC1's IP address. This is because PC1 belongs to a different subnet.

**Screenshot evidence:**

![PC0 ARP Request PDU Details](PC0-ARP-Request-PDU-Details.png)

### 8.2 Switch0 ARP Request Forwarding

Switch0 received the ARP Request on FastEthernet0/1.

It forwarded the broadcast frame toward Router0 through GigabitEthernet0/1.

**Observed forwarding information:**

| Item | Observation |
|---|---|
| Ingress Interface | Fa0/1 |
| Egress Interface | Gig0/1 |
| Ethernet Destination | FFFF.FFFF.FFFF |
| Frame Type | Broadcast |

This demonstrates how a Layer 2 switch forwards a broadcast frame within the same VLAN.

**Screenshot evidence:**

![Switch0 ARP Request Forwarding](Switch0-ARP-Request-Forwarding.png)

### 8.3 Router0 ARP Reply

Router0 received the ARP Request on GigabitEthernet0/0.

Because the requested IPv4 address `192.168.60.1` belongs to Router0's interface, it responded with an ARP Reply.

Observed ARP Reply details:

| Field | Value |
|---|---|
| Ethernet Source MAC | 00D0.BA03.D301 |
| Ethernet Destination MAC | 0003.E4CC.C56D |
| ARP Sender IP | 192.168.60.1 |
| ARP Target IP | 192.168.60.10 |

The ARP Reply provided PC0 with the MAC address of its default gateway.

**Screenshot evidence:**

![Router0 ARP Request and Reply](Router0-ARP-Request-and-Reply.png)

### 8.4 Switch0 ARP Reply Forwarding

Switch0 received the ARP Reply from Router0 through GigabitEthernet0/1.

It forwarded the frame to PC0 through FastEthernet0/1.

| Item | Observation |
|---|---|
| Ingress Interface | Gig0/1 |
| Egress Interface | Fa0/1 |
| Source MAC | 00D0.BA03.D301 |
| Destination MAC | 0003.E4CC.C56D |

Unlike the ARP Request, the ARP Reply was a unicast Ethernet frame.

**Screenshot evidence:**

![Switch0 ARP Reply Forwarding](Switch0-ARP-Reply-Forwarding.png)

### 8.5 PC0 ARP Reply Reception

PC0 received the ARP Reply and learned the gateway's MAC address.

The Ethernet destination MAC in the observed PDU was PC0's MAC address, `0003.E4CC.C56D`.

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

This confirms the ARP resolution process for the local gateway.

**Screenshot evidence:**

![PC0 ARP Cache Verification](PC0-ARP-Cache-Verification.png)

## 9. Router ARP Table Verification

The router's ARP table was inspected using:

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

The router's own interface addresses and the learned neighboring device addresses are visible in the table.

**Analysis:**

- Router0 has its own interface MAC address on each routed interface.
- It learned PC0's MAC address on the LAN 1 interface.
- It learned PC1's MAC address on the LAN 2 interface.
- The ARP table provides the IP-to-MAC mappings required for local Ethernet delivery.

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

This confirms that PC1 learned the MAC address of its default gateway.

**Screenshot evidence:**

![PC1 ARP Cache Verification](PC1-ARP-Cache-Verification.png)

### 10.2 Laptop0 ARP Cache Before Communication

Before generating network traffic, Laptop0 showed:

```text
No ARP Entries Found
```

This provided the initial state for the ARP verification.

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

Laptop0 therefore learned the MAC addresses of both its default gateway and a device on its local subnet.

**Screenshot evidence:**

![Laptop0 ARP Resolution Verification](Laptop0-ARP-Resolution-Verification.png)

## 11. End-to-End Connectivity Testing

Connectivity was tested using ICMP echo requests with the `ping` command.

These tests verified communication within each LAN, between the two routed LANs, and between wired and wireless devices.

### 11.1 Connectivity Results

| Source | Destination | Destination IP | Result |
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

PC0 successfully communicated with PC1 across the two different IPv4 networks.

The traffic was forwarded through Router0 because the destination belonged to a remote subnet.

**PC1 to PC0**

The reverse-direction test also succeeded, confirming bidirectional communication between the two wired LANs.

**Laptop0 to PC0**

Laptop0 successfully communicated with PC0 through its wireless connection to Access Point0, Switch1, Router0, and Switch0.

**PC0 to Laptop0**

The reverse-direction test also succeeded, confirming connectivity between the wired PC and the wireless laptop.

**Laptop0 to Gateway and PC1**

Laptop0 successfully reached its local default gateway and PC1 on the same subnet.

### 11.3 TTL Observations

Some successful ping outputs showed different TTL values:

- Gateway responses: TTL 255.
- PC1 responses: TTL 128.
- PC0 responses across Router0: TTL 127.

These values are consistent with the different initial TTL values used by the responding devices and the hop decrement introduced by routed forwarding. TTL is useful as a diagnostic clue, but it should not be treated as definitive proof of a device's operating system or identity.

**Important observation:** During one earlier PC0-to-PC1 test, the first echo request timed out while the following three succeeded. Later connectivity tests completed with 0% packet loss. The initial timeout was observed during the ARP/ICMP experiment; its exact cause was not independently established.

## 12. Key Technical Concepts Demonstrated

| Concept | Practical Demonstration |
|---|---|
| Router | Connected two different IPv4 networks |
| Layer 3 Routing | Forwarded traffic between LAN 1 and LAN 2 |
| Layer 2 Switching | Learned MAC addresses dynamically |
| MAC Address Table | Mapped source MAC addresses to switch ports |
| Wireless Access Point | Connected Laptop0 to the wired LAN |
| NIC | Provided network interfaces and MAC addresses |
| Default Gateway | Provided the next hop for remote-subnet communication |
| ARP | Resolved local IPv4 addresses into MAC addresses |
| ARP Request | Broadcast to discover a target MAC address |
| ARP Reply | Returned the requested MAC address |
| ICMP | Verified end-to-end connectivity using ping |
| Routing Table | Displayed directly connected and local routes |

## 13. Important Practical Observations

1. A switch learns MAC addresses from the source MAC field of incoming Ethernet frames.
2. An ARP Request is broadcast within its local Layer 2 broadcast domain.
3. An ARP Reply is normally sent as a unicast Ethernet frame.
4. A host communicating with a remote subnet resolves the MAC address of its default gateway, not the remote host's MAC address.
5. A router connects separate IP networks and forwards packets using its routing table.
6. A wireless access point provides wireless-to-wired Layer 2 connectivity in this topology.
7. A wireless client's MAC address can be learned by the switch through the access point's wired uplink.
8. Successful ICMP tests demonstrate connectivity between the tested endpoints.
9. A router's connected routes are automatically installed when the corresponding interfaces are configured and operational.
10. An ARP cache stores recently learned IP-to-MAC mappings.

## 14. Lab Scope and Limitations

This lab concentrated on routers, Layer 2 switches, wireless access points, NICs, ARP, and basic IP connectivity.

The following topics were studied theoretically but were not implemented as separate devices or configurations in this practical topology:

- Dedicated modem or ONT.
- Dedicated firewall appliance and firewall policy configuration.
- Layer 3 switch configuration.
- Repeater and standalone bridge configuration.
- DHCP server configuration.
- Static or dynamic routing beyond the directly connected networks.
- Additional VLAN creation or inter-VLAN routing.

The lab used a router to connect two directly connected LANs. It did not configure Router0 as a dedicated firewall.

## 15. Project Files and Evidence

The complete Cisco Packet Tracer project is available below.

**Packet Tracer Project:**

[Download / Open Mini-Lab-06.pkt](Mini-Lab-06.pkt)

### Screenshot Evidence Index

All screenshots are stored in the same directory as this README.

| No. | Screenshot Filename | Description |
|---:|---|---|
| 1 | `Network-Topology.png` | Complete network topology |
| 2 | `Access-Point-Wireless-Configuration.png` | Wireless access point settings |
| 3 | `IP-Configuration-PC0.png` | PC0 IPv4 configuration |
| 4 | `IP-Configuration-PC1.png` | PC1 IPv4 configuration |
| 5 | `IP-Configuration-Laptop0.png` | Laptop0 IPv4 configuration |
| 6 | `Laptop0-Wireless-Association.png` | Laptop0 wireless association |
| 7 | `Router0-IP-Interface-Status.png` | Router interface verification |
| 8 | `Router0-IP-Interface-Status-After-ARP.png` | Router interface status after ARP activity |
| 9 | `Router0-Routing-Table.png` | Router routing-table verification |
| 10 | `Switch0-ARP-Request-Forwarding.png` | Switch0 forwarding ARP Request |
| 11 | `Router0-ARP-Request-and-Reply.png` | Router0 ARP Request and Reply analysis |
| 12 | `Switch0-ARP-Reply-Forwarding.png` | Switch0 forwarding ARP Reply |
| 13 | `PC0-ARP-Request-PDU-Details.png` | PC0 ARP Request PDU details |
| 14 | `PC0-ARP-Reply-Reception.png` | PC0 receiving ARP Reply |
| 15 | `PC0-ARP-Cache-Verification.png` | PC0 ARP cache |
| 16 | `PC1-ARP-Cache-Verification.png` | PC1 ARP cache |
| 17 | `Laptop0-ARP-Cache-Before-Communication.png` | Laptop0 ARP cache before communication |
| 18 | `Laptop0-ARP-Resolution-Verification.png` | Laptop0 ARP cache after communication |
| 19 | `Router0-ARP-Table.png` | Router ARP table |
| 20 | `Switch1-MAC-Address-Table-After-Laptop0-Traffic.png` | Switch1 MAC learning after Laptop0 traffic |

## 16. How to Reproduce the Lab

1. Open Cisco Packet Tracer.
2. Open `Mini-Lab-06.pkt`.
3. Inspect the topology and physical connections.
4. Verify Router0's interface configuration.
5. Inspect the routing table using `show ip route`.
6. Verify the IPv4 configuration of PC0, PC1, and Laptop0.
7. Confirm that Laptop0 is associated with Access Point0.
8. Generate traffic using ping.
9. Inspect switch MAC address tables using `show mac address-table`.
10. Inspect ARP caches using `arp -a`.
11. Inspect Router0's ARP table using `show arp`.
12. Use Simulation Mode to observe ARP Request and ARP Reply forwarding.

## 17. Conclusion

This practical lab demonstrated how multiple networking devices work together to provide wired and wireless connectivity across separate IPv4 networks.

Router0 successfully connected the `192.168.60.0/24` and `192.168.70.0/24` networks. Switch0 and Switch1 dynamically learned device MAC addresses, while Access Point0 provided wireless connectivity to Laptop0.

ARP packet analysis demonstrated how a host discovers its default gateway's MAC address and how switches forward ARP broadcast and unicast frames.

The successful ping tests confirmed communication between the tested wired and wireless endpoints, including communication across the two routed LANs.

Overall, this lab strengthened practical understanding of network devices, Ethernet switching, IPv4 routing, wireless access, MAC address learning, ARP resolution, and ICMP connectivity verification.

---

**Project:** CCNA 200-301  
**Topic:** Network Devices and Components  
**Practical Lab:** Mini-Lab-06  
**Simulation Tool:** Cisco Packet Tracer  
**Project File:** `Mini-Lab-06.pkt`  
**Evidence:** 20 PNG screenshots
