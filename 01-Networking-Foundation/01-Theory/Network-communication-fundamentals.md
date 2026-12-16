# Lesson 01 — Network Communication Fundamentals

**Document Type:** Theory Notes  

---

## 1. Introduction to Network Communication

Network communication is the process of exchanging data between two or more devices through a network using communication protocols.

### Why Network Communication Is Important

Network communication allows devices to:

- Share files and information.
- Access the Internet.
- Share printers and other resources.
- Send emails and messages.
- Access servers and applications.
- Make voice and video calls.

## 2. Basic Components of Network Communication

The main components are:

| Component | Description |
|---|---|
| Sender | Device that sends the data. |
| Receiver | Device that receives the data. |
| Message | Information being transmitted. |
| Transmission Medium | Path through which data travels. |
| Protocol | Rules that control communication between devices. |

### Basic Communication Process

1. Sender creates data.
2. Sender prepares the data for transmission.
3. Data travels through the network.
4. Receiver receives the data.
5. Receiver processes the data.

## 3. Communication Direction Types

Communication direction describes how devices send and receive information.

### 3.1 Simplex

Simplex communication allows data to travel in only one direction.

**Example:** Traditional television broadcasting.

### 3.2 Half-Duplex

Half-duplex allows communication in both directions, but only one direction at a time.

**Example:** Walkie-talkie.

### 3.3 Full-Duplex

Full-duplex allows devices to send and receive data simultaneously.

**Example:** Telephone conversation.

| Type | Communication | Example |
|---|---|---|
| Simplex | One-way | Traditional TV broadcast |
| Half-Duplex | Both directions, one at a time | Walkie-talkie |
| Full-Duplex | Both directions simultaneously | Telephone |

## 4. Characteristics of Effective Communication

These are important characteristics used to understand network communication quality.

| Characteristic | Description |
|---|---|
| Delivery | Data should reach the correct destination. |
| Accuracy | Data should arrive without errors. |
| Timeliness | Data should arrive when required. |
| Jitter | Variation in packet arrival time. |

**Important:** These characteristics describe desirable communication quality. They do not mean every network protocol guarantees all four.

## 5. Network Communication Protocols

A protocol is a set of rules that controls how devices communicate and exchange data.

Some important network protocols include:

| Protocol | Purpose |
|---|---|
| HTTP | Web communication. |
| HTTPS | Secure web communication. |
| TCP | Reliable, connection-oriented data transport. |
| UDP | Connectionless data transport. |
| IP | Logical addressing and routing. |
| DNS | Converts domain names into IP addresses. |
| DHCP | Automatically provides IP configuration to devices. |

**Important:** These protocols operate at different layers of the TCP/IP model and OSI model.

## 6. Data Communication Methods

Data can be sent to one device, all devices in a broadcast domain, or a selected group.

### 6.1 Unicast

Unicast is one-to-one communication.

One sender sends data to one specific receiver.

**Example:** PC1 sends data to PC2.

```text
PC1 ───────────► PC2
      Unicast
```

### 6.2 Broadcast

Broadcast is one-to-all communication within a particular broadcast domain.

One sender sends data to all devices in that broadcast domain.

**Example:** An ARP Request is normally sent as a broadcast on an Ethernet LAN.

```text
             ┌──► PC1
             │
Sender ──────┼──► PC2
             │
             └──► PC3
                  Broadcast
```

### 6.3 Multicast

Multicast is one-to-group communication.

One sender sends data to a specific group of interested receivers.

**Example:** A live video stream delivered to a group of subscribed users.

```text
             ┌──► PC1 (Group Member)
             │
Sender ──────┼──► PC2 (Not a Member)
             │
             └──► PC3 (Group Member)
                  Multicast
```

### Comparison

| Type | Communication | Destination |
|---|---|---|
| Unicast | One-to-One | One specific device |
| Broadcast | One-to-All | All devices in a broadcast domain |
| Multicast | One-to-Group | Selected group of devices |

## 7. Network Communication Models

Two common communication models are Client-Server and Peer-to-Peer.

### 7.1 Client-Server Model

In this model, a client requests a service or resource, and a server provides it.

**Example:** A web browser requests a webpage from a web server.

```text
       Request
Client ──────────► Server

       Response
Client ◄────────── Server
```

- Client: Requests services.
- Server: Provides services or resources.

### 7.2 Peer-to-Peer (P2P) Model

In a Peer-to-Peer network, devices can communicate directly and share resources. A device can act as both a client and a server.

**Example:** Two computers sharing files with each other.

```text
PC1 ◄────────► PC2
    File Sharing
```

### Comparison

| Client-Server | Peer-to-Peer |
|---|---|
| Uses a server to provide services. | Devices can share resources directly. |
| Client requests services. | Devices can act as clients and servers. |
| Common example: Web applications. | Common example: Direct file sharing. |

## 8. Network Interface Card (NIC)

NIC stands for **Network Interface Card**.

A NIC is a hardware component that allows a device to connect to a network and send or receive data.

### Functions of NIC

1. Provides network connectivity.
2. Sends and receives network data.
3. Has a MAC address.
4. Supports wired or wireless network connectivity.

### Types of NIC

**Ethernet NIC:** Provides a wired network connection.

**Wireless NIC:** Provides a wireless network connection, such as Wi-Fi.

## 9. MAC Address

MAC stands for **Media Access Control**.

A MAC address is a hardware address associated with a network interface. It is used for communication at the Data Link Layer.

### Example

```text
00:1A:2B:3C:4D:5E
```

### Important Characteristics

- Standard Ethernet MAC addresses are 48 bits (6 bytes).
- Written in hexadecimal format.
- Used at OSI Layer 2.
- Network interfaces have their own MAC addresses.

## 10. IP Address

IP stands for **Internet Protocol**.

An IP address is a logical address assigned to a network interface to enable communication across IP networks.

### Example

```text
PC1

IP Address: 192.168.1.10
MAC Address: 00:1A:2B:3C:4D:5E
```

### MAC Address vs IP Address

| MAC Address | IP Address |
|---|---|
| Hardware address | Logical address |
| Associated with OSI Layer 2 | Associated with OSI Layer 3 |
| Standard Ethernet MAC is 48 bits | IPv4 is 32 bits |
| Example: `00:1A:2B:3C:4D:5E` | Example: `192.168.1.10` |

## 11. Transmission Media

Transmission media is the path through which data travels from one device to another.

There are two main categories.

### 11.1 Guided Media (Wired)

Data travels through a physical cable.

Types:

- Twisted Pair Cable
- Coaxial Cable
- Fiber Optic Cable

### 11.2 Unguided Media (Wireless)

Data travels through the air using electromagnetic waves.

Examples:

- Wi-Fi
- Radio Waves
- Microwave
- Satellite Communication

### Fiber Optic Cable

Fiber optic cable transmits data using light signals.

Important characteristics:

- Uses light instead of electrical signals.
- Supports high data transmission speeds.
- Suitable for long-distance communication.
- Less affected by electromagnetic interference (EMI).

## 12. Data Flow in Network Communication

When one device sends data to another, the data passes through different stages.

### Basic Process

1. Sender creates data.
2. Sender performs encapsulation.
3. Data travels through the transmission medium.
4. Receiver performs decapsulation.
5. Receiver processes the original data.

### Encapsulation

Encapsulation is the process of adding protocol information, such as headers and sometimes trailers, to data as it moves down the protocol layers on the sender side.

### Decapsulation

Decapsulation is the process of processing and removing the relevant protocol headers and trailers as data moves up the layers on the receiver side.

## 13. Protocol Data Unit (PDU)

PDU stands for **Protocol Data Unit**.

A PDU is the name given to data at a particular layer of the OSI model.

### PDU Names

| OSI Layer | PDU Name |
|---|---|
| Layer 7 — Application | Data |
| Layer 6 — Presentation | Data |
| Layer 5 — Session | Data |
| Layer 4 — Transport | Segment (TCP) / Datagram (UDP) |
| Layer 3 — Network | Packet |
| Layer 2 — Data Link | Frame |
| Layer 1 — Physical | Bits |

### Encapsulation Sequence

```text
Application / Presentation / Session
                 DATA
                  |
                  ▼
              Transport
        SEGMENT / DATAGRAM
                  |
                  ▼
               Network
                PACKET
                  |
                  ▼
              Data Link
                FRAME
                  |
                  ▼
               Physical
                 BITS
```

**Remember:**

Data → Segment/Datagram → Packet → Frame → Bits.

---
## 14. Data Encapsulation — Headers and Trailers

### 14.1 What is Data Encapsulation?

Data Encapsulation is the process of adding protocol-related information to data as it moves from higher network layers to lower layers before transmission.

This information helps network devices understand, deliver, and process the data.

### 14.2 Header

A Header is control information added before the actual data (payload).

It may contain:
- Source Address
- Destination Address
- Protocol Information
- Sequence Numbers
- Other control information

### 14.3 Payload

Payload is the actual data being carried by a protocol.

For example:
- An Ethernet frame can carry an IP packet as its payload.
- An IP packet can carry a TCP segment as its payload.

### 14.4 Trailer

A Trailer is control information added after the payload when a protocol uses one.

In Ethernet, the Frame Check Sequence (FCS) is included in the trailer.

### 14.5 Basic Structure

```text
+----------+----------+----------+
|  Header  | Payload  |  Trailer |
+----------+----------+----------+
```

### 14.6 Ethernet Example

An Ethernet frame contains:
- Ethernet Header
- Payload
- FCS Trailer

### 14.7 Important Points

- Header comes before payload.
- Payload carries the actual data.
- Trailer comes after payload when the protocol uses one.
- Ethernet uses an FCS field for error detection.
- Not every protocol uses a trailer.

---

## 15. Ethernet Frame Structure

### 15.1 What is an Ethernet Frame?

An Ethernet Frame is a Layer 2 Protocol Data Unit (PDU) used to carry data across an Ethernet network.

It contains addressing and control information that helps devices communicate over a local network.

### 15.2 Ethernet Frame Fields

```text
+-------------------------+
| Destination MAC         | 6 Bytes
+-------------------------+
| Source MAC              | 6 Bytes
+-------------------------+
| Type / Length           | 2 Bytes
+-------------------------+
| Payload                 | Variable
+-------------------------+
| FCS                     | 4 Bytes
+-------------------------+
```

### 15.3 Destination MAC Address

Identifies the intended receiving network interface on the local Ethernet link.

### 15.4 Source MAC Address

Identifies the network interface that transmitted the frame on the local Ethernet link.

### 15.5 Type / Length Field

This field identifies the upper-layer protocol or indicates the payload length, depending on the Ethernet format.

For example, EtherType IPv4 is `0x0800`.

### 15.6 Payload

Carries the data received from the upper layer, commonly an IP packet.

### 15.7 Frame Check Sequence (FCS)

FCS is used for error detection.

- Uses a Cyclic Redundancy Check (CRC).
- Helps the receiver detect corruption in the received frame.
- A frame with an invalid FCS is normally discarded.
- FCS detects errors; it does not correct them.

### 15.8 Preamble and Start Frame Delimiter (SFD)

Preamble and SFD help synchronize the receiver before the Ethernet frame arrives.

They are transmitted before the frame and are not counted as part of the Ethernet frame itself.

### 15.9 Important CCNA Points

- Ethernet operates at OSI Layer 2.
- Ethernet frame contains Destination MAC and Source MAC.
- Destination MAC appears before Source MAC.
- FCS is used for error detection.
- Standard Ethernet MAC addresses are 48 bits long.

---

## 16. Source MAC vs Destination MAC

### 16.1 Source MAC Address

Source MAC Address identifies the network interface that transmitted the Ethernet frame on the local network segment.

Example:

`AA:AA:AA:AA:AA:AA`

### 16.2 Destination MAC Address

Destination MAC Address identifies the intended receiving network interface on the local network segment.

Example:

`BB:BB:BB:BB:BB:BB`

### 16.3 Difference Between Source and Destination MAC

| Feature | Source MAC | Destination MAC |
|---|---|---|
| Purpose | Identifies sender | Identifies intended receiver |
| Position | Second MAC field | First MAC field |
| Length | 48 bits | 48 bits |
| Example | AA:AA:AA:AA:AA:AA | BB:BB:BB:BB:BB:BB |

### 16.4 MAC Address Position in Ethernet Frame

```text
+-------------------------+
| Destination MAC         |
+-------------------------+
| Source MAC              |
+-------------------------+
| Type / Length           |
+-------------------------+
| Payload                 |
+-------------------------+
| FCS                     |
+-------------------------+
```

### 16.5 Same Network Example

PC1 sends data to PC2 on the same local network.

- Source MAC: PC1's MAC address.
- Destination MAC: PC2's MAC address.

The switch uses the Destination MAC address to forward the frame toward the correct port.

### 16.6 Different Network Example

PC1 wants to communicate with a device on another network.

- Source MAC: PC1's MAC address.
- Destination MAC: Default Gateway's local-interface MAC address.

The router receives the frame and forwards the IP packet using a new Layer 2 frame.

### 16.7 Important CCNA Points

- Destination MAC comes before Source MAC in an Ethernet header.
- Both standard Ethernet MAC addresses are 48 bits.
- Switches use Destination MAC addresses for frame forwarding.
- MAC addresses normally change at each routed Ethernet hop.

---

## 17. Ethernet Communication — Same Network vs Different Network

### 17.1 Communication Within the Same Network

When two devices belong to the same IP subnet, they can communicate directly through the local network.

Example:

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 |
| PC2 | 192.168.1.20 | 255.255.255.0 |

Both devices belong to `192.168.1.0/24`.

Communication process:

1. PC1 checks whether PC2 is in the same subnet.
2. PC1 determines that PC2 is local.
3. PC1 uses ARP to learn PC2's MAC address if it is not already in its ARP cache.
4. PC1 creates an Ethernet frame.
5. The frame is sent through the switch to PC2.

Frame addressing:

- Source MAC: PC1's MAC.
- Destination MAC: PC2's MAC.

### 17.2 Communication Between Different Networks

When two devices belong to different IP networks, communication requires a router or another Layer 3 forwarding device.

Example:

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 |
| Router Gateway | 192.168.1.1 | 255.255.255.0 |
| PC2 | 192.168.2.20 | 255.255.255.0 |

PC1 and PC2 belong to different networks.

Communication process:

1. PC1 checks the destination IP address.
2. PC1 determines that the destination is on another network.
3. PC1 identifies its default gateway.
4. PC1 uses ARP to learn the gateway's local-interface MAC address if necessary.
5. PC1 sends an Ethernet frame to the router.
6. The router examines the destination IP address and its routing table.
7. The router forwards the packet using a new Layer 2 frame on the outgoing network.

### 17.3 MAC Address Changes During Routing

At each routed Ethernet hop, the router creates a new Ethernet frame.

Example:

| Field | First Link | Next Link |
|---|---|---|
| Source MAC | PC1's MAC | Router's outgoing-interface MAC |
| Destination MAC | Router's local-interface MAC | Next-hop device's MAC |

In ordinary routing:
- Source IP normally remains unchanged.
- Destination IP normally remains unchanged.
- Source and Destination MAC addresses change at each Layer 2 hop.

NAT and other network functions can modify IP addresses.

### 17.4 Important CCNA Points

- Same subnet communication normally uses the destination device's MAC address.
- Different subnet communication uses the default gateway's local-interface MAC address for the first hop.
- Switches forward Ethernet frames.
- Routers forward IP packets between networks.
- Routers create new Layer 2 frames for outgoing links.

---

## 18. Default Gateway

### 18.1 What is a Default Gateway?

A Default Gateway is the IP address of a router interface (or another Layer 3 forwarding device) that a host uses to send traffic outside its local IP subnet.

In most basic LAN environments, the default gateway is the router interface connected to the local network.

### 18.2 Example

| Device | IP Address |
|---|---|
| PC1 | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |

Here, `192.168.1.1` is the default gateway.

### 18.3 How Does It Work?

When PC1 communicates:

- With a device in its own subnet: it sends the frame directly to that device's MAC address.
- With a device in another subnet: it sends the frame to the default gateway's MAC address.

### 18.4 Communication Diagram

```text
PC1                    Router                    Remote Network
192.168.1.10           192.168.1.1               192.168.2.0/24
   |                       |
   +-------- Switch -------+
                           |
                           +----------------------> Remote Network
```

### 18.5 Important Points

- A default gateway allows communication outside the local subnet.
- It is normally configured with an IP address in the same subnet as the host.
- A wrong default gateway can prevent access to remote networks.
- A default gateway is not needed for communication between devices on the same subnet.

---

## 19. ARP (Address Resolution Protocol)

### 19.1 What is ARP?

Address Resolution Protocol (ARP) is used in IPv4 networks to discover the MAC address associated with a known IPv4 address on the local network link.

A device needs the destination MAC address before it can send an Ethernet frame to that local next hop.

### 19.2 Why is ARP Needed?

IP addresses are used for Layer 3 communication, while Ethernet uses MAC addresses at Layer 2.

ARP helps a device discover the MAC address required to deliver an Ethernet frame.

### 19.3 How ARP Works

Suppose PC1 wants to communicate with PC2 on the same LAN.

PC1 knows:
- PC2 IP Address: `192.168.1.20`
- PC2 MAC Address: Unknown

ARP process:

1. PC1 checks its ARP cache.
2. If no valid entry exists, PC1 sends an ARP Request.
3. The ARP Request is broadcast on the local network.
4. Devices receive the request.
5. The device with the requested IPv4 address sends an ARP Reply.
6. The reply normally contains the requested MAC address and is sent directly to the requester.
7. PC1 stores the mapping in its ARP cache.

### 19.4 ARP Request

An ARP Request asks:

"Who has IP address 192.168.1.20? Tell 192.168.1.10."

The request is normally sent as an Ethernet broadcast.

### 19.5 ARP Reply

The device owning `192.168.1.20` responds with its MAC address.

The ARP Reply is normally unicast to the requesting device.

### 19.6 ARP Cache

An ARP cache stores recently learned IPv4-to-MAC address mappings.

This reduces the need to send ARP requests repeatedly.

Windows command:

```cmd
arp -a
```

This displays the current ARP cache entries.

### 19.7 ARP Communication Example

```text
PC1                         PC2
192.168.1.10                192.168.1.20
    |                           |
    |------ ARP Request ------->| 
    |<------ ARP Reply ---------|
    |                           |
    +------ Ethernet Data ----->+
```

### 19.8 Important CCNA Points

- ARP resolves IPv4 addresses to MAC addresses on the local link.
- ARP Request is normally broadcast.
- ARP Reply is normally unicast.
- ARP cache stores learned mappings.
- ARP is used with IPv4; IPv6 uses Neighbor Discovery Protocol (NDP) instead.

---

## 20. What Happens When ARP Fails?

### 20.1 ARP Failure

ARP failure occurs when a device cannot obtain the MAC address associated with the required local IPv4 address.

Without the required MAC address, the device cannot build the Ethernet frame for that next hop.

### 20.2 Example

PC1 wants to communicate outside its local network.

Its default gateway is:

`192.168.1.1`

PC1 sends an ARP Request to discover the gateway's MAC address, but no valid ARP Reply arrives.

As a result, PC1 cannot deliver the Ethernet frame to the gateway.

### 20.3 Possible Causes of ARP Failure

1. Router interface is down.
2. Incorrect IP address configuration.
3. Incorrect subnet mask.
4. Wrong default gateway.
5. Faulty network cable.
6. Switch port is down.
7. Incorrect VLAN assignment.
8. Network device is powered off.
9. Layer 2 connectivity problem.

### 20.4 Symptoms

- Cannot communicate with the local next hop.
- Cannot reach remote networks through the gateway.
- ARP cache may show an incomplete or unresolved entry.
- Ping to the gateway may fail.

### 20.5 Troubleshooting Commands

Windows:

```cmd
ipconfig /all
arp -a
ping 192.168.1.1
```

Cisco IOS:

```text
show ip interface brief
show interfaces
show vlan brief
```

### 20.6 Troubleshooting Approach

1. Check the device's IP address.
2. Verify subnet mask and default gateway.
3. Check physical connectivity.
4. Verify switch port status and VLAN.
5. Check router interface status.
6. Check ARP entries again.

### 20.7 Important CCNA Points

- ARP failure prevents MAC address resolution for the required IPv4 next hop.
- A host cannot send an Ethernet frame to a next hop without a usable destination MAC address.
- ARP failure can prevent communication with the default gateway.
- Troubleshooting should begin with IP configuration and Layer 2 connectivity.

---

## 21. ICMP (Internet Control Message Protocol)

### 21.1 What is ICMP?

Internet Control Message Protocol (ICMP) is a network-layer supporting protocol used for error reporting and network diagnostics.

It helps network devices communicate information about IP packet delivery problems and reachability.

### 21.2 Common Uses of ICMP

- Reporting certain IP delivery errors.
- Testing network reachability.
- Diagnosing network paths.
- Reporting TTL expiration.

### 21.3 Ping Command

The `ping` command uses ICMP Echo Request and Echo Reply messages to test IP reachability.

Example:

```cmd
ping 192.168.1.1
```

If the destination responds, the device sends an ICMP Echo Reply.

### 21.4 Ping Process

```text
PC1                         PC2
  |                           |
  |---- Echo Request -------->|
  |<--- Echo Reply ------------|
  |                           |
```

### 21.5 Traceroute / Tracert

Traceroute tools help identify the Layer 3 hops along a network path.

Windows:

```cmd
tracert 8.8.8.8
```

Cisco IOS:

```text
traceroute 8.8.8.8
```

These tools commonly use TTL-limited probes and ICMP responses to identify hops.

### 21.6 Common ICMP Messages

| ICMP Message | Purpose |
|---|---|
| Echo Request | Tests reachability |
| Echo Reply | Responds to an Echo Request |
| Destination Unreachable | Reports that delivery is not possible |
| Time Exceeded | Reports that a packet's TTL expired |

### 21.7 Important CCNA Points

- ICMP supports IP communication and troubleshooting.
- Ping uses ICMP Echo Request and Echo Reply.
- Traceroute helps identify network hops.
- Routers normally send ICMP Time Exceeded when an IPv4 packet's TTL expires.
- ICMP does not provide reliable data delivery like TCP.

---

## 22. TTL (Time to Live)

### 22.1 What is TTL?

Time to Live (TTL) is an IPv4 header field that limits how many router hops a packet can pass through.

Each router decreases the TTL value by at least one before forwarding the packet.

### 22.2 Why is TTL Important?

TTL prevents IP packets from circulating indefinitely in the network, especially during routing loops.

### 22.3 How TTL Works

Suppose a packet starts with TTL 64.

```text
Source          Router 1        Router 2        Router 3
TTL 64    --->  TTL 63   --->   TTL 62   --->   TTL 61
```

Each router decreases the TTL.

When TTL reaches zero, the router discards the packet and normally sends an ICMP Time Exceeded message to the source.

### 22.4 TTL Example

Initial TTL = 64

Number of routers crossed = 5

Remaining TTL = 64 - 5 = 59

### 22.5 TTL and Traceroute

Traceroute uses probes with increasing TTL values to discover routers along a network path.

For example:
- TTL 1 reveals the first hop.
- TTL 2 reveals the second hop.
- TTL 3 reveals the third hop.

### 22.6 Important CCNA Points

- TTL is part of the IPv4 header.
- Routers decrease TTL during forwarding.
- TTL prevents packets from circulating indefinitely.
- When TTL reaches zero, the packet is discarded.
- ICMP Time Exceeded is normally generated when TTL expires.

---

## 23. Packet Loss

### 23.1 What is Packet Loss?

Packet Loss occurs when packets transmitted across a network fail to reach their intended destination.

It is normally expressed as a percentage.

### 23.2 Common Causes

1. Network congestion.
2. Faulty cables.
3. Damaged network interfaces.
4. Wireless interference.
5. Router or switch problems.
6. Incorrect network configuration.
7. Overloaded network devices.

### 23.3 Packet Loss Example

Suppose a computer sends 10 packets.

- Sent: 10
- Received: 8
- Lost: 2

Packet Loss Percentage:

```text
Packet Loss = (Lost Packets / Total Sent Packets) × 100

Packet Loss = (2 / 10) × 100

Packet Loss = 20%
```

### 23.4 Ping Example

```text
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

This indicates that one out of four test packets did not receive a reply.

### 23.5 Effects of Packet Loss

- Slow downloads.
- Interrupted video calls.
- Audio and video distortion.
- Poor online gaming experience.
- Retransmissions with protocols such as TCP.

### 23.6 Troubleshooting Commands

```cmd
ping 8.8.8.8
tracert 8.8.8.8
```

### 23.7 Important CCNA Points

- Packet loss means packets fail to reach their destination.
- It is measured as a percentage.
- Congestion and physical problems are common causes.
- Packet loss can affect application performance.
- Successful ping tests do not guarantee that every network service is working correctly.

---

## 24. Latency (Network Delay)

### 24.1 What is Latency?

Latency is the time taken for data to travel from a source to a destination.

It is commonly measured in milliseconds (ms).

### 24.2 Latency Example

Suppose PC1 sends a ping to a server.

The response time is:

`25 ms`

This represents the measured round-trip time (RTT) for that ping, not just one-way delay.

### 24.3 Factors Affecting Latency

1. Physical distance.
2. Network congestion.
3. Router and switch processing.
4. Transmission medium.
5. Number of network hops.
6. Propagation delay.

### 24.4 Latency and Ping

Example:

```text
Reply from 8.8.8.8: time=25ms
```

The `time=25ms` value represents the measured round-trip time.

### 24.5 High vs Low Latency

- Low latency: Data receives a response quickly.
- High latency: Data takes longer to travel and receive a response.

### 24.6 Important CCNA Points

- Latency is measured in milliseconds.
- High latency can affect real-time applications.
- Physical distance and congestion can increase latency.
- Ping commonly reports round-trip time.

---

## 25. Bandwidth

### 25.1 What is Bandwidth?

Bandwidth is the maximum theoretical data-carrying capacity of a network connection.

It describes how much data a connection can carry per unit of time.

### 25.2 Bandwidth Units

Common units:

- Kbps — Kilobits per second.
- Mbps — Megabits per second.
- Gbps — Gigabits per second.

### 25.3 Bandwidth Example

Suppose a network connection has:

`100 Mbps Bandwidth`

This means the connection has a theoretical capacity of 100 megabits per second under the specified conditions.

### 25.4 Bandwidth Analogy

Think of a road:

- Narrow road = Lower capacity.
- Wide road = Higher capacity.

Similarly, a higher-bandwidth connection can carry more data per second.

### 25.5 Factors Affecting Actual Performance

Actual data transfer can be lower than the available bandwidth because of:

- Network congestion.
- Packet loss.
- Latency.
- Protocol overhead.
- Server limitations.
- Device performance.

### 25.6 Important CCNA Points

- Bandwidth describes network capacity.
- Common units are Kbps, Mbps and Gbps.
- Bandwidth is not the same as actual throughput.
- Higher bandwidth does not automatically guarantee lower latency.

---

## 26. Throughput

### 26.1 What is Throughput?

Throughput is the actual amount of data successfully transferred across a network per unit of time.

It represents the achieved data transfer rate.

### 26.2 Throughput Example

Suppose a connection has:

- Bandwidth: 100 Mbps
- Actual Throughput: 60 Mbps

This means the connection has a theoretical capacity of 100 Mbps, but the measured successful transfer rate is 60 Mbps.

### 26.3 Bandwidth vs Throughput

| Feature | Bandwidth | Throughput |
|---|---|---|
| Meaning | Maximum theoretical capacity | Actual achieved transfer rate |
| Nature | Capacity | Performance |
| Example | 100 Mbps | 60 Mbps |
| Affected by congestion | Actual available capacity may be constrained | Yes |

### 26.4 Factors Affecting Throughput

- Network congestion.
- Packet loss.
- Latency.
- Protocol overhead.
- Hardware limitations.
- Server performance.
- Available bandwidth.

### 26.5 Important CCNA Points

- Throughput represents actual achieved data transfer.
- It is commonly measured in bps, Kbps, Mbps or Gbps.
- Throughput is usually lower than or equal to the available bottleneck capacity.
- High bandwidth does not guarantee equally high throughput.

---

## 27. Goodput

### 27.1 What is Goodput?

Goodput is the amount of useful application data successfully delivered to the destination per unit of time.

It excludes protocol overhead and data that does not contribute to useful application delivery, such as retransmitted data.

### 27.2 Goodput Example

Suppose a network connection transfers data at:

- Throughput: 80 Mbps
- Protocol overhead and retransmission impact: 10 Mbps

Useful application data delivered:

`Goodput = 70 Mbps`

This is a simplified example to demonstrate the difference.

### 27.3 Bandwidth vs Throughput vs Goodput

| Feature | Bandwidth | Throughput | Goodput |
|---|---|---|---|
| Meaning | Maximum theoretical capacity | Actual data transfer rate | Useful application data rate |
| Includes protocol overhead | Capacity, not actual traffic | Yes | No |
| Includes retransmitted data | Not applicable | Can include it | No |
| Example | 100 Mbps | 80 Mbps | 70 Mbps |

### 27.4 Simple Explanation

- Bandwidth: How much capacity is available.
- Throughput: How much data is actually transferred.
- Goodput: How much useful application data reaches the destination.

### 27.5 Important CCNA Points

- Goodput measures useful application-level data delivery.
- Goodput excludes protocol overhead.
- Goodput excludes retransmitted data.
- Goodput is generally less than or equal to throughput.
- Efficient network communication aims to improve useful data delivery.

---

## Lesson Progress Status

**In Progress — Not Final**

This document contains the topics covered so far in the current Network Communication Fundamentals learning session.

The lesson is still continuing. Additional theory, knowledge checks, practical activities, verification and troubleshooting will be added as learning progresses.

**Next Step:** Continue with the next topic in the CCNA learning sequence.

