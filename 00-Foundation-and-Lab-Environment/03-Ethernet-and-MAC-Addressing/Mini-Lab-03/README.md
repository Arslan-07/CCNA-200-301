# Mini-Lab-03: Ethernet and MAC Address Learning

## 1. Lab Overview

This mini-lab demonstrates Ethernet communication and MAC address learning in a Local Area Network (LAN) using Cisco Packet Tracer.

In this practical exercise, three PCs were connected to a Cisco Catalyst 2960 Layer 2 switch. Each PC was configured with an IPv4 address and connected to a dedicated switch port.

After configuring the network, connectivity between all three PCs was tested using the `ping` command. We also examined the switch's MAC address table to understand how a Layer 2 switch learns MAC addresses and associates them with incoming switch ports.

The lab focuses on understanding the relationship between IP addressing, MAC addressing, Ethernet communication, and Layer 2 switching through practical observation.

### Lab Objectives

By completing this lab, we learned how to:

- Understand Ethernet communication in a LAN.
- Identify IPv4 and MAC addresses of network devices.
- Use `ipconfig /all` to inspect network adapter information.
- Understand the difference between IP addresses and MAC addresses.
- Configure multiple PCs within the same IPv4 subnet.
- Verify connectivity using ICMP ping.
- Understand how a Layer 2 switch learns MAC addresses.
- Examine the switch MAC address table using Cisco IOS commands.
- Observe dynamic MAC address learning through practical experiments.
- Understand how a switch associates MAC addresses with switch ports.
- Differentiate between an ARP cache and a switch MAC address table.

---

## 2. Lab Environment

The lab was created and tested using Cisco Packet Tracer.

### Hardware and Software Components

| Component | Details |
|---|---|
| Simulation Software | Cisco Packet Tracer |
| Switch | Cisco Catalyst 2960 |
| Switch Model | WS-C2960-24TT-L |
| IOS Version | 15.0(2)SE4 |
| End Devices | 3 PCs |
| Network Type | Ethernet LAN |
| Cable Type | Copper Straight-Through |
| VLAN | VLAN 1 |
| IP Version | IPv4 |
| Subnet | 192.168.30.0/24 |

### Network Topology

The network consists of three PCs connected to a single Cisco 2960 Layer 2 switch.

![Mini-Lab-03 Network Topology](./Network-Topology.png)

### Physical Connections

| Source Device | Interface | Destination Device | Switch Port |
|---|---|---|---|
| PC-A | FastEthernet0 | Switch | Fa0/1 |
| PC-B | FastEthernet0 | Switch | Fa0/2 |
| PC-C | FastEthernet0 | Switch | Fa0/3 |

All three PCs are connected using copper straight-through Ethernet cables.

Each PC communicates through the switch, which performs Layer 2 frame forwarding.

---

## 3. IP Address and MAC Address Configuration

Before testing connectivity, we inspected the network configuration of all three PCs using the Windows Command Prompt.

### Command Used

```cmd
ipconfig /all
```

The `ipconfig /all` command displays detailed network adapter information, including:

- IPv4 Address
- Subnet Mask
- Default Gateway
- Physical Address (MAC Address)
- Other network configuration details

### Understanding Physical Address (MAC Address)

One important detail in the `ipconfig /all` output is the field named **Physical Address**.

Physical Address is another name for the MAC address of a network interface.

A standard Ethernet MAC address is 48 bits (6 bytes) long and is represented in hexadecimal notation.

For example:

```text
Physical Address: 0007.EC3C.0684
```

This is the MAC address of PC-A's FastEthernet0 network adapter.

**Important:** A PC can have multiple network adapters, such as FastEthernet and Bluetooth. For this lab, we only use the Physical Address of the FastEthernet0 adapter because it is the interface connected to the switch.

### IP and MAC Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway | Physical Address (MAC) |
|---|---|---|---|---|
| PC-A | 192.168.30.10 | 255.255.255.0 | Not configured | `0007.EC3C.0684` |
| PC-B | 192.168.30.20 | 255.255.255.0 | Not configured | `0060.2F7B.CDE7` |
| PC-C | 192.168.30.39 | 255.255.255.0 | Not configured | `0050.0F72.B818` |

### PC-A Configuration

![PC-A IP and MAC Configuration](./IP-Configuration-PC-A.png)

### PC-B Configuration

![PC-B IP and MAC Configuration](./IP-Configuration-PC-B.png)

### PC-C Configuration

![PC-C IP and MAC Configuration](./IP-Configuration-PC-C.png)

### Subnet Information

All three PCs belong to the same IPv4 subnet.

| Network Property | Value |
|---|---|
| Network Address | 192.168.30.0 |
| Subnet Mask | 255.255.255.0 |
| CIDR Notation | /24 |
| Broadcast Address | 192.168.30.255 |
| Usable Host Range | 192.168.30.1 – 192.168.30.254 |

Since all three PCs belong to the same subnet, they can communicate through the Layer 2 switch without requiring a router or default gateway.

### Important Learning

IP addresses and MAC addresses perform different functions:

- **IP Address:** Provides logical addressing at Layer 3.
- **MAC Address:** Identifies a network interface at Layer 2 for Ethernet communication.

Both are important for communication in an Ethernet LAN.

---

## 4. Ethernet Fundamentals

Ethernet is a widely used networking technology for wired Local Area Networks.

It primarily operates at the Data Link Layer (Layer 2) of the OSI model, while its physical transmission functions operate at Layer 1.

Ethernet provides the rules and mechanisms required for devices to communicate over a wired network.

### Main Functions of Ethernet

- Uses MAC addresses for Layer 2 addressing.
- Encapsulates network-layer packets into Ethernet frames.
- Provides frame delivery between devices on a local network.
- Uses the Frame Check Sequence (FCS) for error detection.
- Works with switches to forward frames within a LAN.

### Ethernet Frame Structure

An Ethernet II frame contains the following main fields:

| Field | Size | Purpose |
|---|---:|---|
| Destination MAC Address | 6 bytes | Identifies the destination interface |
| Source MAC Address | 6 bytes | Identifies the sending interface |
| EtherType | 2 bytes | Identifies the encapsulated protocol |
| Data and Padding | 46–1500 bytes | Carries the payload |
| Frame Check Sequence (FCS) | 4 bytes | Detects transmission errors |

Before the Ethernet frame, the physical transmission also uses:

- Preamble: 7 bytes
- Start Frame Delimiter (SFD): 1 byte

The standard Ethernet frame size is 64–1518 bytes, excluding the preamble and SFD. An Ethernet frame with a VLAN tag can have a maximum size of 1522 bytes.

### Common EtherType Values

| EtherType | Protocol |
|---|---|
| `0x0800` | IPv4 |
| `0x0806` | ARP |
| `0x86DD` | IPv6 |

### Frame Check Sequence (FCS)

The FCS field is used for error detection.

The receiving device can use the frame's FCS to detect whether the frame was corrupted during transmission.

FCS detects errors; it does not repair corrupted frames.

---

## 5. MAC Addressing

A MAC (Media Access Control) address is a Layer 2 address associated with a network interface.

A standard Ethernet MAC address consists of 48 bits, divided into six bytes.

Example:

```text
00:07:EC:3C:06:84
```

MAC addresses are commonly represented in hexadecimal notation.

### MAC Address Structure

A traditional MAC address allocation is divided into two parts:

| Part | Size | Purpose |
|---|---:|---|
| OUI (Organizationally Unique Identifier) | First 24 bits | Identifies the assigned organizational address block |
| Device-Specific Portion | Last 24 bits | Identifies an interface within that block |

The IEEE manages MAC address allocation.

### Types of MAC Addresses

Ethernet communication uses three important destination MAC address types.

**1. Unicast MAC Address**

A unicast MAC address identifies an individual network interface.

Example:

```text
00:07:EC:3C:06:84
```

**2. Broadcast MAC Address**

The Ethernet broadcast MAC address is:

```text
FF:FF:FF:FF:FF:FF
```

A broadcast frame is intended for all devices within the relevant Layer 2 broadcast domain.

**3. Multicast MAC Address**

A multicast MAC address identifies a group of network interfaces.

Multicast communication allows a frame to be delivered to devices that belong to a particular multicast group.

---

## 6. Testing Network Connectivity

After configuring all three PCs, we tested connectivity using the Windows `ping` command.

Ping uses ICMP Echo Request and Echo Reply messages to test IP connectivity.

### Commands Used

From PC-A:

```cmd
ping 192.168.30.20
ping 192.168.30.39
```

From PC-B:

```cmd
ping 192.168.30.10
ping 192.168.30.39
```

From PC-C:

```cmd
ping 192.168.30.10
ping 192.168.30.20
```

### Ping Test Results

All six directed connectivity tests were successful.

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

- PC-A successfully communicated with PC-B and PC-C.
- PC-B successfully communicated with PC-A and PC-C.
- PC-C successfully communicated with PC-A and PC-B.
- Each test received four replies out of four packets sent.
- All six tests reported 0% packet loss.
- All devices communicated within the same subnet through the switch.

**Conclusion:** Successful bidirectional connectivity was verified between all three PCs without using a router or default gateway.

---

## 7. Understanding the Switch MAC Address Table

A Layer 2 switch maintains a MAC address table, also known as a CAM table.

The table stores learned MAC addresses along with their associated VLANs and switch ports.

This information helps the switch make forwarding decisions when Ethernet frames arrive.

### How Does a Switch Learn MAC Addresses?

When an Ethernet frame arrives at a switch:

1. The switch receives the frame on an incoming port.
2. It examines the Source MAC Address in the Ethernet frame.
3. It learns the source MAC address.
4. It associates that MAC address with the incoming port and VLAN.
5. It examines the Destination MAC Address to determine how to forward the frame.

**Important:** A Layer 2 switch learns MAC addresses from the Source MAC Address of incoming frames, not from the Destination MAC Address.

### Cisco IOS Commands Used

The following commands were used to examine the switch MAC address table.

**Display the complete MAC address table:**

```cisco
show mac address-table
```

**Display dynamic MAC address entries:**

```cisco
show mac address-table dynamic
```

Both commands are useful for examining the MAC addresses learned by the switch.

---

## 8. Practical Experiment: Dynamic MAC Address Learning

This experiment demonstrates how a switch learns MAC addresses when connected devices generate Ethernet traffic.

### Experiment 1: MAC Address Table Before PC-C Traffic

During the experiment, the following MAC address table was observed:

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0007.ec3c.0684    DYNAMIC     Fa0/1
   1    0060.2f7b.cde7    DYNAMIC     Fa0/2
```

At this observation:

| Device | MAC Address | Switch Port | Table Status |
|---|---|---|---|
| PC-A | 0007.ec3c.0684 | Fa0/1 | Present |
| PC-B | 0060.2f7b.cde7 | Fa0/2 | Present |
| PC-C | 0050.0f72.b818 | Fa0/3 | Not present |

PC-C's MAC address was not present in the displayed MAC address table at this observation.

### Screenshot: Before PC-C Traffic

![MAC Address Table Before PC-C Traffic](./Switch-MAC-Address-Table-Before-PC-C-Traffic.png)

### Experiment 2: PC-C Generates Traffic

Next, PC-C was instructed to ping PC-A.

Command executed on PC-C:

```cmd
ping 192.168.30.10
```

PC-C generated Ethernet frames that entered the switch through Fa0/3.

The switch examined the Source MAC Address of the incoming frames and learned PC-C's MAC address.

After this communication, we checked the MAC address table again.

### MAC Address Table After PC-C Traffic

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0007.ec3c.0684    DYNAMIC     Fa0/1
   1    0050.0f72.b818    DYNAMIC     Fa0/3
   1    0060.2f7b.cde7    DYNAMIC     Fa0/2
```

The MAC address of PC-C now appeared in the table.

### Screenshot: After PC-C Traffic

![MAC Address Table After PC-C Traffic](./Switch-MAC-Address-Table-After-PC-C-Traffic.png)

### Experiment Analysis

Comparing both observations:

| Device | Before PC-C Traffic | After PC-C Traffic |
|---|---|---|
| PC-A | Fa0/1 | Fa0/1 |
| PC-B | Fa0/2 | Fa0/2 |
| PC-C | Not present | Fa0/3 |

The experiment demonstrates that:

- PC-A's MAC address is associated with Fa0/1.
- PC-B's MAC address is associated with Fa0/2.
- PC-C's MAC address appeared on Fa0/3 after PC-C generated traffic.
- The switch learned PC-C's source MAC address from an incoming Ethernet frame.

**Practical Result:** We verified dynamic MAC address learning by comparing the switch MAC address table before and after PC-C generated network traffic.

### Additional MAC Address Table Observation

Another screenshot documents an observation in which all three MAC addresses were present in the switch table.

![Switch MAC Address Table](./Switch-MAC-Address-Table.png)

---

## 9. ARP Cache vs Switch MAC Address Table

During this lab, we also examined the ARP cache on PC-A using:

```cmd
arp -a
```

The observed ARP cache contained the following entries:

| IPv4 Address | MAC Address | Type |
|---|---|---|
| 192.168.30.20 | 0060.2f7b.cde7 | Dynamic |
| 192.168.30.39 | 0050.0f72.b818 | Dynamic |

These entries show that PC-A had learned the MAC addresses associated with PC-B and PC-C.

### What Is an ARP Cache?

ARP stands for Address Resolution Protocol.

In an IPv4 Ethernet network, ARP is used to resolve a local IPv4 address into the corresponding MAC address.

For example:

```text
192.168.30.20 → 0060.2f7b.cde7
```

This mapping helps PC-A determine the destination MAC address required for local Ethernet communication with PC-B.

### What Is a Switch MAC Address Table?

A Layer 2 switch maintains its own MAC address table.

Unlike an ARP cache, the switch associates MAC addresses with switch ports and VLANs.

For example:

```text
0007.ec3c.0684 → Fa0/1
0060.2f7b.cde7 → Fa0/2
0050.0f72.b818 → Fa0/3
```

### Key Differences

| Feature | ARP Cache | Switch MAC Address Table |
|---|---|---|
| Maintained By | End device | Layer 2 switch |
| Mapping | IPv4 Address → MAC Address | MAC Address → Switch Port |
| Main Purpose | Resolve IPv4 addresses into MAC addresses | Forward Ethernet frames |
| Command | `arp -a` | `show mac address-table` |

**Important Learning:** ARP helps an IPv4 device discover the destination MAC address, while the switch MAC address table helps the switch determine the appropriate outgoing port.

These are two different tables maintained by different network devices.

---

## 10. Ethernet Frame Forwarding

A Layer 2 switch makes forwarding decisions based on the Destination MAC Address of an Ethernet frame.

There are three important forwarding situations.

### 1. Known Unicast

When the destination MAC address is already present in the switch MAC address table, the switch forwards the frame through the associated switch port.

### 2. Unknown Unicast

When the destination MAC address is not present in the MAC address table, the switch floods the frame through eligible ports in the same VLAN, excluding the incoming port.

### 3. Broadcast

When the destination MAC address is the broadcast address:

```text
FF:FF:FF:FF:FF:FF
```

The switch floods the frame through eligible ports within the same VLAN, excluding the incoming port.

### Important Concept

A switch:

- Learns using the Source MAC Address.
- Forwards using the Destination MAC Address.

This is one of the most important concepts in Layer 2 Ethernet switching.

---

## 11. Dynamic MAC Address Aging

Switches maintain dynamic MAC address entries for devices that communicate through their ports.

If a dynamic MAC address entry is not refreshed by relevant traffic within its configured aging period, the switch can remove that entry from its MAC address table.

This process is called **Dynamic MAC Address Aging**.

Many Cisco switches commonly use a default dynamic MAC aging time of 300 seconds, although the actual setting depends on the switch platform and configuration.

### Important Lab Observation

During our practical experiment, the MAC address table was observed at different times, and its displayed entries changed between observations.

However, we did not independently measure the aging timer or verify the exact expiration period.

Therefore, MAC address aging is documented here as a theoretical concept, not as a completed practical timing experiment.

---

## 12. Important Commands Practiced

### Windows PC Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays basic IP configuration |
| `ipconfig /all` | Displays detailed network adapter information, including Physical Address (MAC) |
| `ping 192.168.30.20` | Tests connectivity with PC-B |
| `ping 192.168.30.39` | Tests connectivity with PC-C |
| `arp -a` | Displays the PC's ARP cache |

### Cisco Switch Commands

| Command | Purpose |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `show version` | Displays switch model and IOS information |
| `show mac address-table` | Displays the MAC address table |
| `show mac address-table dynamic` | Displays dynamic MAC address entries |

---

## 13. Key Learning Outcomes

After completing this mini-lab, we learned and practically demonstrated the following concepts:

1. Ethernet is a fundamental technology used in wired LANs.
2. Ethernet uses MAC addresses for Layer 2 communication.
3. A standard Ethernet MAC address is 48 bits long.
4. The `ipconfig /all` command displays both IP configuration and Physical Address (MAC).
5. A switch learns source MAC addresses from incoming Ethernet frames.
6. A switch associates learned MAC addresses with VLANs and switch ports.
7. A switch forwards known unicast frames using the destination MAC address.
8. Unknown unicast and broadcast frames are flooded within the relevant VLAN.
9. ARP maps IPv4 addresses to MAC addresses.
10. A switch MAC address table maps MAC addresses to switch ports.
11. Devices in the same subnet can communicate through a Layer 2 switch without requiring a router.
12. Dynamic MAC address entries can age out after their configured inactivity period.

---

## 14. Lab Files

The following files are included in this mini-lab directory.

| File | Description |
|---|---|
| `Mini-Lab-03.pkt` | Complete Cisco Packet Tracer project |
| `Network-Topology.png` | Three-PC network topology |
| `IP-Configuration-PC-A.png` | PC-A IP and MAC configuration |
| `IP-Configuration-PC-B.png` | PC-B IP and MAC configuration |
| `IP-Configuration-PC-C.png` | PC-C IP and MAC configuration |
| `Ping-Test-PC-A-to-PC-B-and-PC-A-to-PC-C.png` | PC-A connectivity tests |
| `Ping-Test-PC-B-to-PC-A-and-PC-B-to-PC-C.png` | PC-B connectivity tests |
| `Ping-Test-PC-C-to-PC-A-and-PC-C-to-PC-B.png` | PC-C connectivity tests |
| `Switch-MAC-Address-Table.png` | Switch MAC address table observation |
| `Switch-MAC-Address-Table-Before-PC-C-Traffic.png` | MAC table before PC-C traffic |
| `Switch-MAC-Address-Table-After-PC-C-Traffic.png` | MAC table after PC-C traffic |

---

## 15. Final Conclusion

This mini-lab provided practical experience with Ethernet communication, MAC addressing, and Layer 2 switching.

By connecting three PCs to a Cisco Catalyst 2960 switch, configuring their IPv4 addresses, and performing connectivity tests, we verified that all three devices could communicate successfully within the same subnet.

We also examined the Physical Address displayed by `ipconfig /all` and identified the MAC addresses of all three FastEthernet interfaces.

The MAC address learning experiment demonstrated how a switch learns source MAC addresses and associates them with the corresponding switch ports.

By comparing the MAC address table before and after PC-C generated traffic, we observed PC-C's MAC address being learned on Fa0/3.

Finally, we understood the difference between the ARP cache maintained by an end device and the MAC address table maintained by a Layer 2 switch.

**Mini-Lab-03 successfully demonstrates Ethernet fundamentals, MAC addressing, network connectivity, and dynamic MAC address learning using Cisco Packet Tracer.**
