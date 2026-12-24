# Mini-Lab-05: Network Performance

## 1. Overview

This mini-lab explores fundamental network performance concepts through theoretical study and practical network testing using Cisco Packet Tracer.

The practical implementation uses four PCs connected to a Cisco 2960 switch. Each PC is configured with a static IPv4 address in the same subnet. Connectivity is tested using ICMP Ping, while Packet Tracer Simulation Mode is used to observe ICMP communication and Ethernet frame forwarding.

This documentation separates concepts studied theoretically from measurements and activities actually performed in the practical lab.

## 2. Learning Objectives

- Understand bandwidth, throughput, and goodput.
- Understand latency, Round Trip Time (RTT), jitter, and packet loss.
- Learn the different components of network delay.
- Understand network congestion and its impact on performance.
- Understand Quality of Service (QoS) fundamentals.
- Learn traffic classification, marking, queuing, scheduling, policing, and shaping.
- Use network troubleshooting tools to investigate connectivity.
- Configure IPv4 addresses on multiple PCs.
- Perform connectivity testing between all four PCs.
- Analyze RTT and packet loss from Ping results.
- Observe ICMP Echo Request and Echo Reply packets.
- Examine how a Layer 2 switch forwards Ethernet frames.

## 3. Theoretical Concepts

### 3.1 Bandwidth

Bandwidth represents the maximum theoretical data-carrying capacity of a network link.

It is commonly measured in bits per second (bps).

Examples:

- 100 Mbps
- 1 Gbps
- 10 Gbps

Bandwidth describes the capacity of a connection, not the actual amount of data being transferred.

### 3.2 Throughput

Throughput is the actual rate at which data is successfully transferred across a network.

Throughput is generally lower than or equal to the available bandwidth because of network overhead, congestion, retransmissions, and other factors.

### 3.3 Goodput

Goodput represents the rate of useful application data delivered successfully.

It excludes protocol overhead and retransmitted data.

The relationship is:

**Goodput ≤ Throughput ≤ Available Bandwidth**

### 3.4 Latency

Latency is the time required for data to travel from its source to its destination.

It is generally discussed as one-way delay.

Lower latency is generally desirable for applications such as voice calls, video conferencing, and online gaming.

### 3.5 Round Trip Time (RTT)

Round Trip Time is the time required for a packet to travel to a destination and for the corresponding response to return to the source.

The `ping` command measures RTT.

A simplified relationship is:

RTT = Request Travel Time + Reply Travel Time

RTT is not necessarily exactly twice the one-way latency because forward and return paths may have different delays.

### 3.6 Jitter

Jitter is the variation in packet delay or arrival timing.

For example, packets may arrive with delays of:

- 10 ms
- 12 ms
- 18 ms
- 11 ms

The variation between packet delays represents jitter.

Jitter is particularly important for real-time applications such as VoIP and video conferencing.

### 3.7 Packet Loss

Packet loss occurs when packets fail to reach their intended destination.

It can be caused by congestion, faulty links, hardware problems, or filtering.

The packet loss formula is:

Packet Loss (%) = (Lost Packets / Sent Packets) × 100

For example:

If 100 packets are sent and 5 are lost:

Packet Loss = (5 / 100) × 100 = 5%

A missing Ping response does not always prove that the original packet was dropped; the destination may also be unavailable or configured to filter ICMP.

### 3.8 Network Performance Factors

Network performance is affected by several types of delay.

**Processing Delay**

Time required by a network device to examine and process a packet.

**Queuing Delay**

Time a packet spends waiting in a queue before transmission.

**Transmission Delay**

Time required to place all packet bits onto a transmission link.

Formula:

Transmission Delay = Packet Size in Bits / Link Bit Rate

**Propagation Delay**

Time required for a signal to travel across the physical transmission medium.

It depends on the distance and propagation speed of the signal.

### 3.9 Network Congestion

Network congestion occurs when the amount of traffic attempting to use network resources exceeds their available capacity.

Possible effects include:

- Increased queuing delay.
- Packet drops.
- Increased latency.
- Reduced throughput.
- Unstable application performance.

### 3.10 Quality of Service (QoS)

Quality of Service refers to techniques used to manage network traffic and provide appropriate treatment to different traffic types.

QoS does not create additional bandwidth. It helps manage available network resources.

Important QoS functions include:

**Classification:** Identifies traffic based on defined criteria.

**Marking:** Assigns priority information to traffic, such as DSCP values.

**Queuing:** Places packets into appropriate queues.

**Scheduling:** Determines which queued packets are transmitted and when.

**Policing:** Monitors traffic rates and can drop or remark traffic exceeding configured limits.

**Shaping:** Controls traffic transmission rates by buffering and delaying excess traffic.

### 3.11 DSCP and Expedited Forwarding

Differentiated Services Code Point (DSCP) is a 6-bit field in the IP header used for traffic classification and QoS treatment.

DSCP values range from 0 to 63.

Expedited Forwarding (EF) uses DSCP decimal value **46** and is commonly associated with low-delay, low-loss traffic treatment.

### 3.12 Network Troubleshooting Tools

The following commands were studied theoretically:

| Command | Purpose |
|---|---|
| `ping` | Tests connectivity and measures RTT |
| `tracert` | Identifies the path toward a destination |
| `pathping` | Combines route tracing with per-hop statistics |
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Displays detailed network configuration |
| `arp -a` | Displays the ARP cache |
| `nslookup` | Tests DNS name resolution |

These tools help network administrators identify and investigate connectivity and performance problems.

---

## 4. Practical Implementation

### 4.1 Lab Environment

**Software:** Cisco Packet Tracer

**Network Devices:**

- 1 × Cisco 2960 Switch
- 4 × PCs

**Communication Protocol:** IPv4, ARP and ICMP

**Addressing Method:** Static IPv4 configuration

### 4.2 Network Topology

The lab consists of four PCs connected to one Cisco 2960 Layer 2 switch.

All four PCs belong to the same IPv4 subnet, allowing them to communicate directly without requiring a router for this local communication.

![Mini-Lab-05 Network Topology](Network-Topology.png)

### 4.3 IP Addressing and MAC Addressing Table

The following information was collected using `ipconfig /all` on each PC.

| Device | IPv4 Address | Subnet Mask | FastEthernet0 MAC Address |
|---|---|---|---|
| PC0 | 192.168.50.10 | 255.255.255.0 | 0090.2B5D.44D5 |
| PC1 | 192.168.50.20 | 255.255.255.0 | 00E0.8F98.0D28 |
| PC2 | 192.168.50.30 | 255.255.255.0 | 0090.0CB9.2A84 |
| PC3 | 192.168.50.40 | 255.255.255.0 | 0060.2F4C.15AA |

All four PCs use the subnet:

**192.168.50.0/24**

- Network Address: 192.168.50.0
- Broadcast Address: 192.168.50.255
- Usable Host Range: 192.168.50.1 – 192.168.50.254

No default gateway was configured on the PCs.

#### PC0 Configuration

![PC0 IP Configuration](IP-Config-PC0.png)

#### PC1 Configuration

![PC1 IP Configuration](IP-Config-PC1.png)

#### PC2 Configuration

![PC2 IP Configuration](IP-Config-PC2.png)

#### PC3 Configuration

![PC3 IP Configuration](IP-Config-PC3.png)

### 4.4 Connectivity Testing

The `ping` command was used to test connectivity between every pair of PCs.

Each directional test sent four ICMP Echo Requests.

All 12 directional tests completed successfully with four replies received and zero packet loss.

#### PC0 Connectivity Tests

![PC0 Ping Tests](Ping-Test-PC0-to-PC1-PC2-PC3.png)

#### PC1 Connectivity Tests

![PC1 Ping Tests](Ping-Test-PC1-to-PC0-PC2-PC3.png)

#### PC2 Connectivity Tests

![PC2 Ping Tests](Ping-Test-PC2-to-PC0-PC1-PC3.png)

#### PC3 Connectivity Tests

![PC3 Ping Tests](Ping-Test-PC3-to-PC0-PC1-PC2.png)

### 4.5 Ping Results and RTT Analysis

The following table records the results of the 12 directional Ping tests.

| Test | Packet Loss | Min RTT | Max RTT | Avg RTT |
|---|---:|---:|---:|---:|
| PC0 → PC1 | 0% | 0 ms | 1 ms | 0 ms |
| PC0 → PC2 | 0% | 0 ms | 1 ms | 0 ms |
| PC0 → PC3 | 0% | 0 ms | 1 ms | 0 ms |
| PC1 → PC0 | 0% | 0 ms | 1 ms | 0 ms |
| PC1 → PC2 | 0% | 0 ms | 1 ms | 0 ms |
| PC1 → PC3 | 0% | 0 ms | 1 ms | 1 ms |
| PC2 → PC0 | 0% | 0 ms | 1 ms | 0 ms |
| PC2 → PC1 | 0% | 0 ms | 1 ms | 0 ms |
| PC2 → PC3 | 0% | 0 ms | 1 ms | 0 ms |
| PC3 → PC0 | 0% | 0 ms | 1 ms | 0 ms |
| PC3 → PC1 | 0% | 0 ms | 40 ms | 10 ms |
| PC3 → PC2 | 0% | 0 ms | 1 ms | 0 ms |

**Important RTT observations:**

- All 12 tests received four replies.
- Every test reported 0% packet loss.
- Most tests showed a maximum RTT of 1 ms.
- PC1 → PC3 showed an average RTT of 1 ms.
- PC3 → PC1 showed a maximum RTT of 40 ms and an average RTT of 10 ms.

During the PC3 → PC1 test, the individual reply times were:

- 40 ms
- 1 ms
- Less than 1 ms
- Less than 1 ms

This was a single observed RTT spike. It is not sufficient evidence to conclude that network congestion or a device fault occurred.

The displayed 0 ms averages are Packet Tracer's rounded millisecond results; they do not mean that communication took literally zero time.

### 4.6 Additional PC3 to PC1 Connectivity Verification

A later repeat test was performed from PC3 to PC1:

```cmd
ping 192.168.50.20
```

Actual output:

- Packets Sent: 4
- Packets Received: 4
- Packets Lost: 0
- Packet Loss: 0%
- Minimum RTT: 0 ms
- Maximum RTT: 1 ms
- Average RTT: 0 ms
- TTL: 128

The repeat test was successful and showed no packet loss.

This result is recorded separately from the earlier PC3 → PC1 test that showed the 40 ms RTT spike.

### 4.7 Simulation Mode and Switch Frame Forwarding

Packet Tracer Simulation Mode was used to observe communication between PC3 and PC0.

The test involved:

- Source PC3: 192.168.50.40
- Destination PC0: 192.168.50.10

At Switch0, the observed PDU details showed:

**Inbound:**

- Source Device: PC3
- Source MAC: 0060.2F4C.15AA
- Destination MAC: 0090.2B5D.44D5
- Incoming Interface: FastEthernet0/4

**Outbound:**

- Source MAC: 0060.2F4C.15AA
- Destination MAC: 0090.2B5D.44D5
- Outgoing Interface: FastEthernet0/1

This confirms that the frame entered the switch through PC3's connected interface and was forwarded toward PC0's connected interface.

![PC3 to PC0 Ping and Switch Frame Forwarding](PC3-to-PC0-Ping-and-Switch-Frame-Forwarding.png)

### 4.8 ICMP Echo Request and Echo Reply Analysis

The ICMP PDU details at PC0 were inspected.

**Inbound ICMP Echo Request at PC0:**

- Source IP: 192.168.50.40
- Destination IP: 192.168.50.10
- ICMP Type: 8 (Echo Request)
- Source MAC: 0060.2F4C.15AA
- Destination MAC: 0090.2B5D.44D5

**Outbound ICMP Echo Reply from PC0:**

- Source IP: 192.168.50.10
- Destination IP: 192.168.50.40
- ICMP Type: 0 (Echo Reply)
- Source MAC: 0090.2B5D.44D5
- Destination MAC: 0060.2F4C.15AA

![PC0 ICMP Echo Request and Echo Reply](PC0-ICMP-Echo-Request-and-Echo-Reply.png)

The corresponding ICMP Echo Reply was also observed arriving at PC3.

**Inbound ICMP Echo Reply at PC3:**

- Source IP: 192.168.50.10
- Destination IP: 192.168.50.40
- ICMP Type: 0 (Echo Reply)
- Source MAC: 0090.2B5D.44D5
- Destination MAC: 0060.2F4C.15AA

![PC3 ICMP Echo Reply Received](PC3-ICMP-Echo-Reply-Received.png)

These observations demonstrate successful ICMP request and reply communication between the two PCs.

### 4.9 Practical Observations

1. All four PCs were configured in the same IPv4 subnet.
2. All 12 directional Ping tests completed successfully.
3. Every directional test reported 0% packet loss.
4. RTT values varied slightly between tests.
5. One PC3 → PC1 test recorded a maximum RTT of 40 ms.
6. A later repeat of PC3 → PC1 showed a maximum RTT of 1 ms.
7. Simulation Mode displayed ARP and ICMP communication events.
8. The switch forwarded the observed Ethernet frame from FastEthernet0/4 to FastEthernet0/1.
9. PC0 received an ICMP Echo Request and generated an Echo Reply.
10. PC3 successfully received the Echo Reply.

---

## 5. Theoretical vs Practical Coverage

Not every concept studied theoretically was implemented or measured in this mini-lab.

The following table distinguishes theoretical learning from actual practical testing.

| Concept | Studied Theoretically | Tested Practically |
|---|---|---|
| Bandwidth | Yes | No |
| Throughput | Yes | No |
| Goodput | Yes | No |
| Latency | Yes | RTT observations only |
| Round Trip Time | Yes | Yes |
| Jitter | Yes | Not directly measured |
| Packet Loss | Yes | Yes |
| Processing Delay | Yes | No |
| Queuing Delay | Yes | No |
| Transmission Delay | Yes | No |
| Propagation Delay | Yes | No |
| Network Congestion | Yes | No |
| QoS Fundamentals | Yes | No |
| Traffic Classification | Yes | No |
| Traffic Marking | Yes | No |
| DSCP and EF | Yes | No |
| Queuing and Scheduling | Yes | No |
| Policing | Yes | No |
| Shaping | Yes | No |
| Ping | Yes | Yes |
| Tracert | Yes | No |
| Pathping | Yes | No |
| IP Configuration | Yes | Yes |
| ARP and ICMP | Yes | Yes |

### 5.1 Why Some Concepts Were Not Practically Tested

**Bandwidth, Throughput and Goodput**

The lab focused on basic LAN connectivity and ICMP testing. No dedicated traffic-generation or throughput benchmarking experiment was performed.

**Jitter**

Ping RTT observations were collected, but a dedicated jitter measurement was not performed. A variation in a few Ping responses alone is not a complete jitter benchmark.

**Processing, Queuing, Transmission and Propagation Delays**

These delay components were studied theoretically. They were not individually isolated or measured in this practical topology.

**Network Congestion**

No controlled congestion experiment was performed. The isolated 40 ms RTT observation is not sufficient to establish congestion.

**QoS, Classification, Marking, DSCP and EF**

No QoS policies or DSCP traffic markings were configured on the devices.

**Queuing and Scheduling**

The lab did not include a practical experiment involving different traffic queues or scheduling policies.

**Policing and Shaping**

No rate-limiting, traffic-policing or traffic-shaping policies were configured.

**Tracert and Pathping**

These commands were studied as troubleshooting tools but were not used as part of the recorded practical tests.

These concepts remain important theoretical knowledge and can be explored through more advanced practical labs in the future.

---

## 6. Limitations of This Lab

- The practical environment was a small local LAN consisting of four PCs and one Layer 2 switch.
- No router or remote network was included.
- No real-world Internet performance testing was performed.
- Bandwidth, throughput and goodput were not benchmarked.
- Jitter was not independently measured.
- Individual delay components were not measured.
- No controlled network congestion was generated.
- QoS configuration and traffic-management policies were not implemented.
- RTT values represent the Packet Tracer simulation environment and should not be treated as real-world network performance benchmarks.

## 7. Conclusion

This mini-lab provided practical experience with basic network performance testing and packet-level communication analysis.

All four PCs successfully communicated within the same IPv4 subnet. Twelve directional Ping tests were completed with four replies each and 0% packet loss.

RTT observations demonstrated that response times can vary between tests, including one recorded 40 ms response during PC3 → PC1 communication. A later repeat test showed normal low RTT values.

Packet Tracer Simulation Mode provided additional insight into Ethernet frame forwarding and ICMP Echo Request and Echo Reply communication.

Theoretical study covered broader performance concepts, including bandwidth, throughput, goodput, jitter, network delay, congestion and QoS. These subjects were clearly distinguished from the practical experiments actually performed.

The lab therefore established a foundation for understanding network performance and preparing for more advanced network monitoring, troubleshooting and QoS configuration exercises.

## 8. Project Files

The complete Packet Tracer project is available here:

[Mini-Lab-05.pkt](Mini-Lab-05.pkt)

All screenshots and practical evidence are included in this directory.

