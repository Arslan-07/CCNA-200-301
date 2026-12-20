# Mini-Lab-03: Ethernet and MAC Address Learning

## 1. Lab Overview

This mini-lab demonstrates how Ethernet communication works inside a Local Area Network (LAN) and how a Cisco Layer 2 switch learns and maintains MAC address entries.

Using Cisco Packet Tracer, three PCs were connected to a Cisco 2960 switch. Each PC was assigned an IPv4 address within the same subnet.

The lab focuses on Ethernet connectivity, MAC addressing, frame forwarding, and dynamic MAC address learning through practical experiments.

### Lab Objectives

By completing this lab, we learned how to:

- Configure IPv4 addresses on end devices.
- Identify the MAC addresses of network interfaces.
- Understand the relationship between IP addresses and MAC addresses.
- Verify communication between devices using ICMP ping.
- Understand how a Layer 2 switch learns MAC addresses.
- Examine the switch MAC address table.
- Observe how MAC address entries are associated with switch ports.
- Compare the switch MAC address table before and after a device generates network traffic.
- Understand the difference between a PC's ARP cache and a switch's MAC address table.

---

## 2. Lab Environment

| Component | Details |
|---|---|
| Simulation Software | Cisco Packet Tracer |
| Switch | Cisco Catalyst 2960 |
| Switch Model | WS-C2960-24TT-L |
| IOS Version | 15.0(2)SE4 |
| End Devices | 3 PCs |
| Cable Type | Copper Straight-Through |
| Network Type | Ethernet LAN |
| VLAN | VLAN 1 |
| IP Addressing | IPv4 |
| Subnet Mask | 255.255.255.0 (/24) |

### Network Topology

The lab consists of three PCs connected to a single Cisco 2960 Layer 2 switch.

![Mini-Lab-03 Network Topology](./Network-Topology.png)

### Physical Connections

| Device | Interface | Connected Device | Switch Port |
|---|---|---|---|
| PC-A | FastEthernet0 | Switch | Fa0/1 |
| PC-B | FastEthernet0 | Switch | Fa0/2 |
| PC-C | FastEthernet0 | Switch | Fa0/3 |

All devices are connected using copper straight-through Ethernet cables.

---

## 3. IP Address Configuration

All three PCs were configured within the same IPv4 subnet.

### IP Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-A | 192.168.30.10 | 255.255.255.0 | Not configured |
| PC-B | 192.168.30.20 | 255.255.255.0 | Not configured |
| PC-C | 192.168.30.39 | 255.255.255.0 | Not configured |

### PC-A Configuration

![PC-A IP Configuration](./IP-Configuration-PC-A.png)

### PC-B Configuration

![PC-B IP Configuration](./IP-Configuration-PC-B.png)

### PC-C Configuration

![PC-C IP Configuration](./IP-Configuration-PC-C.png)

### Subnet Information

The network uses:

- Network Address: `192.168.30.0`
- Subnet Mask: `255.255.255.0`
- CIDR Notation: `/24`
- Broadcast Address: `192.168.30.255`
- Usable Host Range: `192.168.30.1 – 192.168.30.254`

All three PCs belong to the same subnet. Therefore, they can communicate through the Layer 2 switch without requiring a router or default gateway.

---

## 4. Understanding MAC Addresses

A Media Access Control (MAC) address is a Layer 2 address used to identify a network interface in an Ethernet network.

A standard Ethernet MAC address is 48 bits (6 bytes) long and is normally represented in hexadecimal notation.

### MAC Address Information

The following MAC addresses were identified using the `ipconfig /all` command on each PC.

| Device | MAC Address | Switch Port |
|---|---|---|
| PC-A | `0007.EC3C.0684` | Fa0/1 |
| PC-B | `0060.2F7B.CDE7` | Fa0/2 |
| PC-C | `0050.0F72.B818` | Fa0/3 |

**Important:** These are the FastEthernet0 MAC addresses. The Bluetooth adapter addresses displayed in the PC configuration outputs are not used in this lab.

### MAC Address vs IP Address

| Feature | MAC Address | IP Address |
|---|---|---|
| OSI Layer | Layer 2 | Layer 3 |
| Purpose | Identifies network interface at Layer 2 | Provides logical network addressing |
| Address Type | Physical interface address | Logical address |
| Format | 48-bit hexadecimal | 32-bit IPv4 in this lab |
| Example | `0007.EC3C.0684` | `192.168.30.10` |

Both addresses play different roles in network communication.

---

## 5. Testing Network Connectivity

After configuring the IP addresses, connectivity was tested between every pair of PCs using the Windows `ping` command.

Ping uses ICMP Echo Request and Echo Reply messages to test IP connectivity.

### Ping Test Results

All six directed communication tests were successful.

| Source | Destination | Packets Sent | Packets Received | Packet Loss |
|---|---|---:|---:|---:|
| PC-A | PC-B | 4 | 4 | 0% |
| PC-A | PC-C | 4 | 4 | 0% |
| PC-B | PC-A | 4 | 4 | 0% |
| PC-B | PC-C | 4 | 4 | 0% |
| PC-C | PC-A | 4 | 4 | 0% |
| PC-C | PC-B | 4 | 4 | 0% |

### PC-A Connectivity Tests

![PC-A Ping Tests](./Ping-Test-PC-A-to-PC-B-and-PC-A-to-PC-C.png)

### PC-B Connectivity Tests

![PC-B Ping Tests](./Ping-Test-PC-B-to-PC-A-and-PC-B-to-PC-C.png)

### PC-C Connectivity Tests

![PC-C Ping Tests](./Ping-Test-PC-C-to-PC-A-and-PC-C-to-PC-B.png)

### Observations

- All six directed ping tests completed successfully.
- Every test received four replies out of four packets sent.
- Packet loss was 0% in every test.
- All three PCs successfully communicated with each other.
- No router or default gateway was required for this same-subnet communication.

**Conclusion:** The successful tests confirm that the three PCs can communicate through the Layer 2 switch within the same VLAN and IPv4 subnet.

---

## 6. Understanding the Switch MAC Address Table

A Layer 2 switch maintains a MAC address table, also called a CAM table.

This table allows the switch to associate learned MAC addresses with their corresponding switch ports and VLANs.

### How Does a Switch Learn MAC Addresses?

When an Ethernet frame arrives at a switch port:

1. The switch receives the Ethernet frame.
2. It examines the frame's Source MAC Address.
3. It associates the source MAC address with the incoming switch port and VLAN.
4. It records or updates the MAC address table.
5. It examines the Destination MAC Address to determine where the frame should be forwarded.

**Important:** A switch learns MAC addresses from the source MAC address of incoming frames, not from the destination MAC address.

### Cisco IOS Commands Used

The following commands were used to examine the switch MAC address table:

```cisco
show mac address-table
```

Displays the MAC address table.

```cisco
show mac address-table dynamic
```

Displays dynamic MAC address entries.

---

## 7. Practical Experiment: MAC Address Learning

This experiment demonstrates how a switch learns MAC addresses from devices that transmit Ethernet frames.

### Experiment 1: Initial MAC Address Table

The following output was observed during the experiment:

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0007.ec3c.0684    DYNAMIC     Fa0/1
   1    0060.2f7b.cde7    DYNAMIC     Fa0/2
```

At this observation:

- PC-A was associated with Fa0/1.
- PC-B was associated with Fa0/2.
- PC-C's MAC address was not present in the displayed table.

### Screenshot: Before PC-C Traffic

![MAC Address Table Before PC-C Traffic](./Switch-MAC-Address-Table-Before-PC-C-Traffic.png)

### Experiment 2: PC-C Generates Network Traffic

PC-C was instructed to send a ping to PC-A.

When PC-C transmitted Ethernet frames, the switch received frames on Fa0/3 and learned PC-C's source MAC address.

The MAC address table was checked again.

### Observed Output

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0007.ec3c.0684    DYNAMIC     Fa0/1
   1    0050.0f72.b818    DYNAMIC     Fa0/3
   1    0060.2f7b.cde7    DYNAMIC     Fa0/2
```

Now all three PCs were represented in the switch MAC address table.

### Screenshot: After PC-C Traffic

![MAC Address Table After PC-C Traffic](./Switch-MAC-Address-Table-After-PC-C-Traffic.png)

### Experiment Observations

The comparison demonstrates:

- PC-A's MAC address was learned on Fa0/1.
- PC-B's MAC address was learned on Fa0/2.
- PC-C's MAC address was learned on Fa0/3 after it generated traffic.
- The switch dynamically associated each source MAC address with its incoming port.
- The resulting table contained all three learned MAC addresses.

This is practical evidence of dynamic MAC address learning.

### Initial MAC Table Evidence

An additional screenshot shows the MAC address table containing all three devices:

![Switch MAC Address Table](./Switch-MAC-Address-Table.png)

---

## 8. Difference Between ARP Cache and Switch MAC Address Table

During this lab, two different types of address tables were observed.

Although both contain MAC addresses, they serve different purposes.

### ARP Cache

A PC maintains an ARP cache to map IPv4 addresses to MAC addresses.

For example, PC-A's ARP cache contained:

| IPv4 Address | MAC Address |
|---|---|
| 192.168.30.20 | 0060.2f7b.cde7 |
| 192.168.30.39 | 0050.0f72.b818 |

The `arp -a` command displays the ARP cache on a PC.

### Switch MAC Address Table

A Layer 2 switch maintains a MAC address table to associate MAC addresses with switch ports and VLANs.

For example:

| MAC Address | VLAN | Switch Port |
|---|---|---|
| 0007.ec3c.0684 | 1 | Fa0/1 |
| 0060.2f7b.cde7 | 1 | Fa0/2 |
| 0050.0f72.b818 | 1 | Fa0/3 |

### Key Differences

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Maintained By | End device | Layer 2 switch |
| Mapping | IPv4 → MAC | MAC → Switch Port |
| Purpose | Resolve local IPv4 addresses to MAC addresses | Forward Ethernet frames |
| Cisco/PC Command | `arp -a` | `show mac address-table` |

**Key takeaway:** ARP helps a device discover the MAC address associated with a local IPv4 address, while a switch MAC address table helps the switch forward Ethernet frames to the correct port.

---

## 9. How Does a Switch Forward Ethernet Frames?

A Layer 2 switch makes forwarding decisions using the destination MAC address.

There are three important forwarding situations:

### 1. Known Unicast

When the destination MAC address exists in the MAC address table, the switch forwards the frame through the associated port.

### 2. Unknown Unicast

When the destination MAC address is not present in the table, the switch floods the frame through eligible ports in the same VLAN, excluding the incoming port.

### 3. Broadcast

Broadcast frames are flooded through eligible ports within the same VLAN, excluding the incoming port.

### Important Concept

The switch learns from the Source MAC Address but forwards based on the Destination MAC Address.

This distinction is fundamental to understanding Ethernet switching.

---

## 10. Dynamic MAC Address Aging

Switches maintain dynamic MAC address entries for devices that communicate through their ports.

If a dynamic entry is not refreshed by relevant traffic for a configured aging period, the switch can remove that entry from its MAC address table.

This process is called **MAC Address Aging**.

Many Cisco switches commonly use a default aging time of 300 seconds, although the actual setting depends on the platform and configuration.

### Important Lab Note

During this lab, MAC table entries were observed changing between different observations.

However, we did not independently measure the aging timer or verify the exact expiration period.

Therefore, MAC aging is included here as a theoretical switching concept rather than a completed practical timing experiment.

---

## 11. Important Commands Practiced

### On Windows PCs

| Command | Purpose |
|---|---|
| `ipconfig` | Displays basic IP configuration |
| `ipconfig /all` | Displays detailed network adapter configuration, including MAC address |
| `ping 192.168.30.20` | Tests connectivity with PC-B |
| `ping 192.168.30.39` | Tests connectivity with PC-C |
| `arp -a` | Displays the PC's ARP cache |

### On Cisco Switch

| Command | Purpose |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `show version` | Displays switch model and IOS information |
| `show mac address-table` | Displays the MAC address table |
| `show mac address-table dynamic` | Displays dynamic MAC address entries |

---

## 12. Key Learning Outcomes

After completing this mini-lab, we demonstrated the following concepts:

1. Ethernet uses MAC addresses for Layer 2 communication.
2. A MAC address is normally 48 bits long.
3. A switch learns source MAC addresses from incoming Ethernet frames.
4. A switch associates learned MAC addresses with VLANs and switch ports.
5. A switch forwards known unicast frames using the destination MAC address.
6. Unknown unicast and broadcast frames are flooded within the relevant VLAN.
7. The ARP cache maps IPv4 addresses to MAC addresses.
8. The switch MAC address table maps MAC addresses to switch ports.
9. Devices in the same subnet can communicate through a Layer 2 switch without a router.
10. Dynamic MAC address entries can age out after their configured inactivity period.

---

## 13. Lab Files

This folder contains the Packet Tracer project and screenshots documenting the practical exercises.

| File | Description |
|---|---|
| `Mini-Lab-03.pkt` | Complete Cisco Packet Tracer project |
| `Network-Topology.png` | Three-PC network topology |
| `IP-Configuration-PC-A.png` | PC-A IP configuration |
| `IP-Configuration-PC-B.png` | PC-B IP configuration |
| `IP-Configuration-PC-C.png` | PC-C IP configuration |
| `Ping-Test-PC-A-to-PC-B-and-PC-A-to-PC-C.png` | PC-A connectivity tests |
| `Ping-Test-PC-B-to-PC-A-and-PC-B-to-PC-C.png` | PC-B connectivity tests |
| `Ping-Test-PC-C-to-PC-A-and-PC-C-to-PC-B.png` | PC-C connectivity tests |
| `Switch-MAC-Address-Table.png` | Switch MAC address table |
| `Switch-MAC-Address-Table-Before-PC-C-Traffic.png` | MAC table before PC-C traffic |
| `Switch-MAC-Address-Table-After-PC-C-Traffic.png` | MAC table after PC-C traffic |

---

## 14. Final Conclusion

This mini-lab provided practical experience with Ethernet communication and Layer 2 switching.

By connecting three PCs to a Cisco 2960 switch, configuring their IPv4 addresses, and testing connectivity, we verified that devices within the same subnet can communicate through a switch without requiring a router.

The MAC address table experiment demonstrated how a switch dynamically learns source MAC addresses and associates them with the correct switch ports.

The comparison between the ARP cache and the switch MAC address table also clarified the difference between Layer 2 MAC-to-port mapping and IPv4-to-MAC resolution.

**Mini-Lab-03 successfully demonstrates Ethernet connectivity, MAC addressing, and dynamic MAC address learning using Cisco Packet Tracer.**
