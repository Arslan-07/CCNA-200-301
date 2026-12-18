# Mini-Lab 01: Basic LAN Communication Using a Switch

## 1. Lab Overview

In this mini-lab, we will build a basic Local Area Network (LAN) using a Cisco 2960 Layer 2 switch and two end devices (PCs) in Cisco Packet Tracer.

The purpose of this lab is to understand how two computers communicate within the same network, how IP addressing works, and how a Layer 2 switch forwards Ethernet frames.

We will also use Packet Tracer Simulation Mode to observe ARP and ICMP communication between the two computers.

### Objectives

By completing this lab, we will learn how to:

- Build a basic LAN using a Layer 2 switch.
- Connect end devices to a switch.
- Configure IPv4 addresses and subnet masks.
- Verify IP configuration using the `ipconfig` command.
- Test connectivity using the `ping` command.
- Understand how ARP resolves IPv4 addresses into MAC addresses.
- Observe ICMP Echo Request and Echo Reply messages.
- Understand the basic role of a Layer 2 switch in network communication.

---

## 2. Lab Environment and Requirements

### Software

- Cisco Packet Tracer

### Network Devices

| Device | Quantity |
|---|---:|
| Cisco 2960 Layer 2 Switch | 1 |
| PCs | 2 |
| Copper Straight-Through Cables | 2 |

### Network Topology

The topology consists of two PCs connected to a single Layer 2 switch.

![Basic LAN Network Topology](./Network-Topology.png)

### Physical Connections

- PC-A is connected to the switch.
- PC-B is connected to the same switch.
- Both connections use Copper Straight-Through cables.

Both PCs belong to the same IP subnet and communicate through the Layer 2 switch.

---

## 3. IP Addressing Scheme

Before testing communication, we need to assign IP addresses to both computers.

### IP Addressing Table

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-A | 192.168.10.10 | 255.255.255.0 | Not Configured |
| PC-B | 192.168.10.20 | 255.255.255.0 | Not Configured |

### Understanding the Network

Both PCs use the subnet mask `255.255.255.0`, also written as `/24`.

This means:

- Network Address: `192.168.10.0`
- Broadcast Address: `192.168.10.255`
- Usable Host Range: `192.168.10.1 – 192.168.10.254`

Both PCs belong to the same network:

`192.168.10.0/24`

Therefore, they can communicate directly through the Layer 2 switch without requiring a router.

**Important:** A default gateway is not required for communication between these two PCs because both devices are in the same IP subnet. A default gateway would be needed when a PC needs to communicate with destinations outside its local subnet.

---

## 4. Lab Configuration: Step by Step

### Step 1: Build the Network Topology

1. Open Cisco Packet Tracer.
2. Add one Cisco 2960 switch.
3. Add two PCs.
4. Select Copper Straight-Through cables.
5. Connect PC-A to the switch.
6. Connect PC-B to the same switch.
7. Wait for the connection indicators to become active.

### Step 2: Configure PC-A

1. Click PC-A.
2. Open the Desktop tab.
3. Select IP Configuration.
4. Configure the following values:

| Setting | Value |
|---|---|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Leave Blank |

### Step 3: Configure PC-B

1. Click PC-B.
2. Open the Desktop tab.
3. Select IP Configuration.
4. Configure the following values:

| Setting | Value |
|---|---|
| IP Address | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Leave Blank |

### Step 4: Verify IP Configuration Using Command Prompt

After configuring both PCs, we need to verify that the correct IP addresses and subnet masks have been assigned.

There are two ways to check IP configuration in Cisco Packet Tracer:

**Method 1: Desktop GUI**

- Open the PC.
- Go to the Desktop tab.
- Select IP Configuration.
- Review the assigned IP address and subnet mask.

**Method 2: Command Prompt (CLI)**

- Open the PC.
- Go to the Desktop tab.
- Select Command Prompt.
- Execute:

```bash
ipconfig
```

### Practical Verification in This Lab

In this lab, we verified the IP configuration of both computers using the Command Prompt and the `ipconfig` command.

The following values were confirmed:

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC-A | 192.168.10.10 | 255.255.255.0 |
| PC-B | 192.168.10.20 | 255.255.255.0 |

**PC-A IP Configuration**

![PC-A IP Configuration](./IP-Configuration-PC-A.png)

**PC-B IP Configuration**

![PC-B IP Configuration](./IP-Configuration-PC-B.png)

Both PCs have the correct IP addresses and subnet masks.

---

## 5. Connectivity Testing Using ICMP

After configuring the IP addresses, we need to test whether both computers can communicate with each other.

For this purpose, we use the `ping` command.

The ping command uses ICMP (Internet Control Message Protocol) Echo Request and Echo Reply messages to test IP connectivity.

### Step 1: Test PC-A to PC-B

1. Open PC-A.
2. Select Desktop.
3. Open Command Prompt.
4. Execute:

```bash
ping 192.168.10.20
```

This sends ICMP Echo Request messages from PC-A to PC-B.

**Result:**

- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%

![PC-A to PC-B Ping Test](./Ping-Test-PC-A%E2%86%92PC-B.png)

### Step 2: Test PC-B to PC-A

1. Open PC-B.
2. Select Desktop.
3. Open Command Prompt.
4. Execute:

```bash
ping 192.168.10.10
```

This sends ICMP Echo Request messages from PC-B to PC-A.

**Result:**

- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%

![PC-B to PC-A Ping Test](./Ping-Test-PC-B%E2%86%92PC-A.png)

### Understanding the Results

Both computers successfully exchanged ICMP messages.

A successful ping confirms that IP connectivity between the two PCs was working at the time of testing.

---

## 6. Understanding ARP and ICMP Through Simulation

After verifying connectivity, we used Simulation Mode in Cisco Packet Tracer to observe how communication takes place between PC-A and PC-B.

The simulation helps us understand two important protocols:

- ARP (Address Resolution Protocol)
- ICMP (Internet Control Message Protocol)

![ARP and ICMP Simulation](./ARP-and-ICMP-Simulation.png)

### 6.1 What Is ARP?

ARP stands for Address Resolution Protocol.

It is used to discover the MAC address associated with an IPv4 address on the local network.

A computer needs the destination MAC address to deliver an Ethernet frame over a local Ethernet network.

For example, when PC-A wants to communicate with PC-B:

- PC-A knows PC-B's IPv4 address: `192.168.10.20`.
- PC-A checks its ARP cache for the corresponding MAC address.
- If the mapping is not available, PC-A sends an ARP Request.
- The ARP Request is broadcast across the local network.
- PC-B recognizes its own IP address and sends an ARP Reply containing its MAC address.
- PC-A can then use that MAC address to send Ethernet frames to PC-B.

**Important ARP Details:**

| ARP Message | Purpose |
|---|---|
| ARP Request | Asks which device owns a particular IPv4 address |
| ARP Reply | Provides the MAC address associated with that IPv4 address |

The Ethernet destination address of an ARP Request is the broadcast MAC address:

`FF:FF:FF:FF:FF:FF`

An ARP Reply is typically sent as a unicast frame to the requesting device.

### 6.2 What Is ICMP?

ICMP stands for Internet Control Message Protocol.

It is used for network diagnostic and error-reporting purposes.

The `ping` command uses two ICMP message types:

| ICMP Message | Type | Code |
|---|---:|---:|
| Echo Request | 8 | 0 |
| Echo Reply | 0 | 0 |

When PC-A sends:

```bash
ping 192.168.10.20
```

The communication works as follows:

1. PC-A prepares an ICMP Echo Request.
2. The ICMP message is carried inside an IP packet.
3. The IP packet is encapsulated inside an Ethernet frame.
4. The switch forwards the frame toward PC-B using its MAC address table.
5. PC-B receives the request and generates an ICMP Echo Reply.
6. PC-A receives the reply.

### 6.3 Role of the Layer 2 Switch

A Layer 2 switch forwards Ethernet frames using destination MAC addresses.

It learns MAC addresses by examining the source MAC address of incoming frames and associating them with the ports on which they were received.

For example:

- PC-A sends a frame to the switch.
- The switch learns PC-A's source MAC address.
- PC-B sends a frame to the switch.
- The switch learns PC-B's source MAC address.
- The switch uses its MAC address table to forward frames through the appropriate port.

**Remember:** ARP resolves IPv4 addresses to MAC addresses. A switch learns MAC addresses and uses them to forward Ethernet frames.

### 6.4 Why Can the First Ping Sometimes Fail?

Sometimes, the first ping attempt may time out while subsequent attempts succeed.

One possible reason is that the sender needs to resolve the destination's MAC address through ARP before sending the actual IP traffic.

However, an initial ping timeout does not always mean ARP is the cause. Other connectivity issues can also cause a timeout.

Once a valid ARP cache entry exists, another ARP Request may not be necessary for every subsequent ping.

---

## 7. Important Networking Concepts Learned

This lab helped us understand the following networking concepts:

### 1. LAN (Local Area Network)

A LAN connects devices within a limited geographical area, such as an office, home, or laboratory.

### 2. IPv4 Address

An IPv4 address identifies a device at the network layer.

Example:

`192.168.10.10`

### 3. Subnet Mask

A subnet mask identifies the network and host portions of an IPv4 address.

Example:

`255.255.255.0`

### 4. MAC Address

A MAC address is used for communication over a local Ethernet network.

### 5. ARP

ARP discovers the MAC address associated with an IPv4 address on the local network.

### 6. ICMP

ICMP supports diagnostic and error-reporting functions. The ping command uses ICMP Echo Request and Echo Reply messages.

### 7. Layer 2 Switch

A Layer 2 switch forwards Ethernet frames based on MAC addresses.

### 8. Default Gateway

A default gateway provides a path to destinations outside the local subnet. It is not required for communication between devices in the same subnet.

### 9. Same-Subnet Communication

Devices in the same IP subnet can communicate directly at Layer 2 when the network provides the necessary connectivity.

---

## 8. Basic Troubleshooting

If the PCs cannot communicate, check the following:

| Problem | What to Check |
|---|---|
| Ping fails | Verify the destination IP address |
| Incorrect IP address | Run `ipconfig` |
| Incorrect subnet mask | Confirm both PCs use `255.255.255.0` |
| Cable connection issue | Check physical connections and link indicators |
| ARP resolution issue | Check whether the devices can resolve each other's MAC addresses |
| Persistent connectivity failure | Review the topology, addressing, and simulation events |

**Troubleshooting Tip:** Always verify the physical connection and IP configuration before investigating more advanced network issues.

---

## 9. Lab Results

The lab was completed successfully.

| Test | Result |
|---|---|
| Network topology created | Successful |
| PC-A IP configuration | Verified |
| PC-B IP configuration | Verified |
| PC-A to PC-B ping | Successful |
| PC-B to PC-A ping | Successful |
| Packet loss in both tests | 0% |
| ARP and ICMP simulation | Observed |

Both PCs successfully communicated through the Cisco 2960 Layer 2 switch.

---

## 10. Lab Files

| File | Description |
|---|---|
| `Lab-01-Basic-LAN.pkt` | Cisco Packet Tracer project file |
| `Network-Topology.png` | Basic LAN network topology |
| `IP-Configuration-PC-A.png` | PC-A IP configuration verification |
| `IP-Configuration-PC-B.png` | PC-B IP configuration verification |
| `Ping-Test-PC-A→PC-B.png` | Ping test from PC-A to PC-B |
| `Ping-Test-PC-B→PC-A.png` | Ping test from PC-B to PC-A |
| `ARP-and-ICMP-Simulation.png` | Simulation showing ARP and ICMP events |

---

## 11. Key Takeaways

After completing this mini-lab, we understand that:

- Two computers can communicate within the same subnet through a Layer 2 switch without a router.
- Each computer needs a valid IP address and subnet mask.
- ARP resolves an IPv4 address into a MAC address on the local network.
- ICMP is used by the ping command to test IP connectivity.
- A Layer 2 switch learns MAC addresses and forwards Ethernet frames.
- A default gateway is required for communication with destinations outside the local subnet, not for this basic same-subnet communication.

**Next Step:** Build on this foundation by studying Ethernet frames, MAC address tables, and the OSI and TCP/IP models, then practise these concepts in the next mini-lab.
