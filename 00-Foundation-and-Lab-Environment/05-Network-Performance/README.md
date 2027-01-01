# Network Performance

**CCNA 200-301 | Foundation and Lab Environment**

## 1. Introduction

Network performance describes how effectively a network transfers data between devices and supports applications.

Understanding network performance is essential for designing, monitoring, troubleshooting, and maintaining reliable networks.

Important performance metrics include:

- Bandwidth
- Throughput
- Goodput
- Latency
- Round Trip Time (RTT)
- Jitter
- Packet Loss

Network performance is also influenced by congestion, network delay, link capacity, and Quality of Service (QoS).

This topic introduces these concepts and demonstrates basic connectivity and performance observations through Cisco Packet Tracer.

## 2. Learning Objectives

After completing this topic, you should be able to:

- Explain bandwidth, throughput, and goodput.
- Differentiate between latency and Round Trip Time.
- Understand jitter and packet loss.
- Identify the major components of network delay.
- Explain network congestion and its effects.
- Understand the purpose of Quality of Service.
- Describe traffic classification and marking.
- Understand DSCP and Expedited Forwarding.
- Differentiate between QoS policing and shaping.
- Use network troubleshooting commands.
- Interpret Ping results and RTT measurements.
- Understand basic Ethernet frame forwarding.
- Analyze ICMP Echo Request and Echo Reply communication.

## 3. Network Performance Fundamentals

### 3.1 Bandwidth

Bandwidth represents the maximum theoretical data-carrying capacity of a network link.

It is commonly measured in bits per second (bps).

Common examples:

- 100 Mbps
- 1 Gbps
- 10 Gbps

Bandwidth describes the capacity of a connection, not the actual amount of data being transferred.

For example, a 1 Gbps link provides a theoretical capacity of one billion bits per second.

Actual application performance depends on several additional factors, including congestion, protocol overhead, latency, and packet loss.

### 3.2 Throughput

Throughput is the actual rate at which data is successfully transferred across a network.

It is generally lower than or equal to the available link capacity because of:

- Protocol overhead
- Network congestion
- Retransmissions
- Device processing limitations
- Other traffic sharing the link

Throughput provides a more practical indication of network data-transfer performance than bandwidth alone.

### 3.3 Goodput

Goodput represents the rate at which useful application data is successfully delivered to its destination.

Unlike throughput, goodput excludes protocol overhead and retransmitted data.

The general relationship is:

**Goodput ≤ Throughput ≤ Available Bandwidth**

Example:

A network link may have 100 Mbps of available bandwidth, while actual throughput is 80 Mbps and useful application goodput is 70 Mbps.

This demonstrates why bandwidth, throughput, and goodput are different measurements.

### 3.4 Latency

Latency is the time required for data to travel from its source to its destination.

It is generally measured as one-way delay and expressed in milliseconds (ms).

Lower latency is important for delay-sensitive applications such as:

- Voice over IP (VoIP)
- Video conferencing
- Online gaming
- Interactive applications

Latency can be affected by physical distance, transmission media, network devices, congestion, and routing paths.

### 3.5 Round Trip Time (RTT)

Round Trip Time is the total time required for a packet to travel from the source to the destination and for the corresponding response to return.

The Ping command measures RTT.

A simplified relationship is:

**RTT = Request Travel Time + Reply Travel Time**

RTT is not necessarily exactly twice the one-way latency because the forward and return paths may have different delays.

Ping results commonly display minimum, maximum, and average response times.

### 3.6 Jitter

Jitter is the variation in packet delay or arrival timing.

For example, consider these packet delay measurements:

- 10 ms
- 12 ms
- 18 ms
- 11 ms

The variation between packet delays represents jitter.

High jitter can negatively affect real-time applications because packets may arrive at inconsistent intervals.

Jitter is particularly important for:

- VoIP
- Video conferencing
- Live audio and video streaming

A basic Ping test can show variations in RTT, but a dedicated jitter measurement requires more appropriate traffic measurements.

### 3.7 Packet Loss

Packet loss occurs when packets fail to reach their intended destination.

Possible causes include:

- Network congestion
- Faulty physical links
- Hardware problems
- Interface errors
- Filtering or security policies
- Network configuration problems

Packet loss percentage can be calculated using:

**Packet Loss (%) = (Lost Packets / Sent Packets) × 100**

Example:

If 100 packets are sent and 5 are lost:

**Packet Loss = (5 / 100) × 100 = 5%**

Packet loss can reduce application performance and may cause retransmissions, delays, or interrupted communication.

A missing Ping response does not always prove that the original packet was dropped. The destination may also be unavailable or configured to filter ICMP traffic.

## 4. Components of Network Delay

Network communication involves several types of delay.

### 4.1 Processing Delay

Processing delay is the time required by a network device to examine and process a packet.

For example, a router may need to inspect packet headers and determine the appropriate forwarding decision.

### 4.2 Queuing Delay

Queuing delay is the time a packet spends waiting in a queue before transmission.

It can increase when network devices receive traffic faster than they can transmit it.

High queuing delay is commonly associated with congestion.

### 4.3 Transmission Delay

Transmission delay is the time required to place all packet bits onto a transmission link.

Formula:

**Transmission Delay = Packet Size in Bits / Link Bit Rate**

For example, transmitting a 12,000-bit packet over a 1 Mbps link requires:

12,000 / 1,000,000 = 0.012 seconds

Therefore, the transmission delay is 12 milliseconds.

### 4.4 Propagation Delay

Propagation delay is the time required for a signal to travel from one end of a physical transmission medium to the other.

It depends mainly on:

- Physical distance
- Signal propagation speed
- Transmission medium

Longer distances generally result in greater propagation delay.

### 4.5 Overall Network Delay

The major components of network delay are:

- Processing Delay
- Queuing Delay
- Transmission Delay
- Propagation Delay

These components contribute to the total time required for network communication.

## 5. Network Congestion

Network congestion occurs when the amount of traffic attempting to use network resources exceeds their available capacity.

For example, congestion may occur when multiple devices send large amounts of traffic through a link that cannot handle the combined demand.

### Effects of Congestion

- Increased queuing delay
- Packet drops
- Higher latency
- Reduced throughput
- Unstable application performance

Network administrators use traffic management, capacity planning, and QoS techniques to help manage congestion.

## 6. Quality of Service (QoS)

Quality of Service refers to techniques used to manage network traffic and provide appropriate treatment to different traffic types.

Different applications have different network requirements.

For example:

- Voice traffic is sensitive to latency, jitter, and packet loss.
- Video conferencing benefits from consistent delivery.
- File transfers generally prioritize reliable data delivery and throughput.

QoS helps manage available network resources according to traffic requirements.

**Important:** QoS does not create additional bandwidth. It helps control how available network resources are used.

### 6.1 Traffic Classification

Classification identifies network traffic based on defined criteria.

Traffic can be classified using information such as:

- Source and destination IP addresses
- Protocol numbers
- TCP or UDP port numbers
- Existing traffic markings

Classification helps network devices identify traffic that requires particular treatment.

### 6.2 Traffic Marking

Marking assigns priority information to network traffic.

One commonly used marking mechanism is Differentiated Services Code Point (DSCP).

Network devices can use these markings to apply appropriate QoS policies.

### 6.3 Queuing

Queuing places packets into different queues according to configured traffic classifications or policies.

This allows different traffic types to receive different treatment during congestion.

### 6.4 Scheduling

Scheduling determines which queues are served and when packets are transmitted.

It controls how available transmission capacity is distributed among queued traffic.

### 6.5 Policing

Policing monitors traffic rates against configured limits.

When traffic exceeds the configured rate, a policing policy can:

- Drop excess packets.
- Remark packets with a different priority.

Policing generally enforces a rate limit without buffering excess traffic for later transmission.

### 6.6 Shaping

Shaping controls the rate at which traffic is transmitted.

It typically buffers excess traffic and releases it later according to the configured rate.

**Key Difference:**

- **Policing:** Can drop or remark traffic that exceeds a configured rate.
- **Shaping:** Buffers and delays excess traffic to control the transmission rate.

## 7. DSCP and Expedited Forwarding

### 7.1 Differentiated Services Code Point (DSCP)

DSCP is a 6-bit field in the IPv4 and IPv6 traffic-class marking structure used for differentiated traffic treatment.

DSCP values range from:

**0 to 63**

Network devices can examine DSCP markings and apply configured QoS behavior.

DSCP marking itself does not guarantee a specific level of service. Actual treatment depends on the network's QoS configuration.

### 7.2 Expedited Forwarding (EF)

Expedited Forwarding is a standardized Differentiated Services Per-Hop Behavior.

Its commonly used DSCP decimal value is:

**46**

EF is associated with low-delay, low-jitter, and low-loss forwarding treatment when appropriately provisioned and configured.

It is commonly used for delay-sensitive traffic such as voice.

## 8. Network Performance Troubleshooting Tools

Network administrators use different commands to investigate connectivity and performance issues.

| Command | Purpose |
|---|---|
| `ping <IP>` | Tests connectivity and measures RTT |
| `tracert <IP>` | Identifies the path toward a destination |
| `pathping <IP>` | Combines route tracing with per-hop statistics |
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Displays detailed network configuration |
| `arp -a` | Displays the ARP cache |
| `nslookup <domain>` | Queries DNS information |

### 8.1 Ping

Ping sends ICMP Echo Requests and waits for Echo Replies.

It helps identify:

- Basic IP reachability
- Response time
- Packet loss

Example:

```cmd
ping 192.168.50.20
```

### 8.2 Tracert

Tracert identifies the path packets take toward a destination by using probes with increasing TTL values.

Intermediate routers may return ICMP Time Exceeded messages.

Example:

```cmd
tracert 8.8.8.8
```

### 8.3 Pathping

Pathping combines route tracing with additional per-hop statistics to help investigate packet loss and network-path behavior.

Example:

```cmd
pathping 8.8.8.8
```

The availability and exact behavior of these commands depend on the operating system and network environment.

## 9. Practical Implementation — Mini-Lab-05

The concepts in this topic were supported by a practical Cisco Packet Tracer implementation.

**Lab:** Mini-Lab-05 — Network Performance

### 9.1 Lab Environment

Software: Cisco Packet Tracer

Network devices:

- 1 × Cisco 2960 Layer 2 Switch
- 4 × PCs

Communication technologies and protocols:

- IPv4
- Ethernet
- ARP
- ICMP

Addressing method: Static IPv4 configuration.

### 9.2 Network Topology

The topology contains four PCs connected to one Cisco 2960 Layer 2 switch.

All PCs belong to the same IPv4 subnet, allowing direct communication without a router for local network traffic.

### 9.3 IP Addressing and MAC Addressing

The following information was collected using `ipconfig /all` on each PC.

| Device | IPv4 Address | Subnet Mask | FastEthernet0 MAC Address |
|---|---|---|---|
| PC0 | `192.168.50.10` | `255.255.255.0` | `0090.2B5D.44D5` |
| PC1 | `192.168.50.20` | `255.255.255.0` | `00E0.8F98.0D28` |
| PC2 | `192.168.50.30` | `255.255.255.0` | `0090.0CB9.2A84` |
| PC3 | `192.168.50.40` | `255.255.255.0` | `0060.2F4C.15AA` |

Subnet:

`192.168.50.0/24`

Network Address: `192.168.50.0`

Broadcast Address: `192.168.50.255`

Usable Host Range: `192.168.50.1 – 192.168.50.254`

No default gateway was configured because the lab focused on communication within the same subnet.

### 9.4 Connectivity Testing

The Ping command was used to test connectivity between every pair of PCs.

Each directional test sent four ICMP Echo Requests.

A total of 12 directional tests were performed:

- PC0 → PC1, PC2, PC3
- PC1 → PC0, PC2, PC3
- PC2 → PC0, PC1, PC3
- PC3 → PC0, PC1, PC2

All 12 tests completed successfully with four replies received and zero packet loss.

### 9.5 Ping Results and RTT Analysis

The following table records the observed results.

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

Important observations:

- All 12 tests received four replies.
- Every test reported 0% packet loss.
- Most tests showed a maximum RTT of 1 ms.
- PC1 → PC3 showed an average RTT of 1 ms.
- PC3 → PC1 recorded a maximum RTT of 40 ms and an average RTT of 10 ms.

During the PC3 → PC1 test, the individual response times were:

- 40 ms
- 1 ms
- Less than 1 ms
- Less than 1 ms

This represents one observed RTT spike. It is not sufficient evidence to conclude that congestion or a device fault occurred.

Packet Tracer displays some response-time averages as 0 ms because of rounding. This does not mean communication literally took zero time.

### 9.6 Repeat Connectivity Verification

A later repeat test was performed from PC3 to PC1:

```cmd
ping 192.168.50.20
```

Recorded results:

| Metric | Result |
|---|---:|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum RTT | 0 ms |
| Maximum RTT | 1 ms |
| Average RTT | 0 ms |
| TTL | 128 |

The repeat test was successful and showed no packet loss.

This result is recorded separately from the earlier PC3 → PC1 test that showed the 40 ms RTT spike.

### 9.7 Simulation Mode and Ethernet Frame Forwarding

Packet Tracer Simulation Mode was used to observe communication between PC3 and PC0.

Source PC3:

`192.168.50.40`

Destination PC0:

`192.168.50.10`

The observed switch PDU details showed:

**Inbound Frame**

- Source Device: PC3
- Source MAC: `0060.2F4C.15AA`
- Destination MAC: `0090.2B5D.44D5`
- Incoming Interface: FastEthernet0/4

**Outbound Frame**

- Source MAC: `0060.2F4C.15AA`
- Destination MAC: `0090.2B5D.44D5`
- Outgoing Interface: FastEthernet0/1

This confirms that the frame entered the switch through PC3's connected interface and was forwarded toward PC0's connected interface.

### 9.8 ICMP Echo Request and Echo Reply Analysis

The ICMP PDU details were inspected during communication between PC3 and PC0.

**Inbound ICMP Echo Request at PC0**

- Source IP: `192.168.50.40`
- Destination IP: `192.168.50.10`
- ICMP Type: `8` — Echo Request
- Source MAC: `0060.2F4C.15AA`
- Destination MAC: `0090.2B5D.44D5`

**Outbound ICMP Echo Reply from PC0**

- Source IP: `192.168.50.10`
- Destination IP: `192.168.50.40`
- ICMP Type: `0` — Echo Reply
- Source MAC: `0090.2B5D.44D5`
- Destination MAC: `0060.2F4C.15AA`

The corresponding ICMP Echo Reply was also observed arriving at PC3.

These observations demonstrate successful ICMP request and reply communication between the two PCs.

### 9.9 Practical Observations

The practical implementation confirmed:

- All four PCs were configured in the same IPv4 subnet.
- All 12 directional Ping tests completed successfully.
- Every directional test reported 0% packet loss.
- RTT values varied slightly between tests.
- One PC3 → PC1 test recorded a maximum RTT of 40 ms.
- A later repeat of PC3 → PC1 showed a maximum RTT of 1 ms.
- Simulation Mode displayed ARP and ICMP communication events.
- The switch forwarded the observed Ethernet frame from FastEthernet0/4 to FastEthernet0/1.
- PC0 received an ICMP Echo Request and generated an Echo Reply.
- PC3 successfully received the Echo Reply.

## 10. Theoretical vs Practical Coverage

Not every concept studied theoretically was implemented or measured in this mini-lab.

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

### 10.1 Concepts Not Practically Tested

**Bandwidth, Throughput and Goodput**

The lab focused on basic LAN connectivity and ICMP testing. No dedicated traffic-generation or throughput benchmarking experiment was performed.

**Jitter**

Ping RTT observations were collected, but a dedicated jitter measurement was not performed. Variation in a few Ping responses alone is not a complete jitter benchmark.

**Network Delay Components**

Processing, queuing, transmission, and propagation delays were studied theoretically. They were not individually isolated or measured.

**Network Congestion**

No controlled congestion experiment was performed. The isolated 40 ms RTT observation is not sufficient to establish congestion.

**QoS and DSCP**

No QoS policies or DSCP traffic markings were configured on the devices.

**Queuing and Scheduling**

The lab did not include a practical experiment involving different traffic queues or scheduling policies.

**Policing and Shaping**

No traffic-policing or traffic-shaping policies were configured.

**Tracert and Pathping**

These commands were studied as troubleshooting tools but were not used in the recorded practical tests.

These concepts remain important theoretical knowledge and can be explored through advanced practical labs in the future.

## 11. Lab Limitations

The practical environment was a small local LAN consisting of four PCs and one Layer 2 switch.

The following limitations applied:

- No router or remote network was included.
- No real-world Internet performance testing was performed.
- Bandwidth, throughput, and goodput were not benchmarked.
- Jitter was not independently measured.
- Individual delay components were not measured.
- No controlled network congestion was generated.
- QoS configuration and traffic-management policies were not implemented.
- RTT values represent the Packet Tracer simulation environment and should not be treated as real-world network performance benchmarks.

## 12. Important CCNA Concepts

Remember these key points for the CCNA 200-301 exam:

1. Bandwidth describes link capacity.
2. Throughput describes the actual data-transfer rate.
3. Goodput measures useful application data delivered successfully.
4. Latency represents one-way travel delay.
5. RTT measures the complete request-and-response time.
6. Jitter represents variation in packet delay.
7. Packet loss occurs when packets fail to reach their destination.
8. Queuing delay can increase during congestion.
9. Transmission delay depends on packet size and link bit rate.
10. Propagation delay depends on distance and signal propagation speed.
11. QoS manages available network resources; it does not create bandwidth.
12. Classification identifies traffic.
13. Marking assigns traffic priority information.
14. Scheduling controls which queues transmit and when.
15. Policing can drop or remark excess traffic.
16. Shaping buffers and delays excess traffic.
17. DSCP is a 6-bit field with values from 0 to 63.
18. Expedited Forwarding uses DSCP decimal value 46.
19. Ping uses ICMP Echo Request and Echo Reply messages.
20. A successful Ping test does not guarantee that every application service is available.

## 13. Learning Outcomes

After completing this topic and Mini-Lab-05, the learner should be able to explain fundamental network performance metrics, understand the major sources of network delay, and describe how congestion and QoS influence network behavior.

The practical work provides experience with IPv4 configuration, Ping testing, RTT interpretation, packet-loss verification, Ethernet frame forwarding, and ICMP packet analysis.

The distinction between theoretical concepts and actual practical measurements also helps develop accurate network troubleshooting and documentation skills.

## 14. Conclusion

Network performance is an essential part of reliable network communication.

Understanding bandwidth, throughput, goodput, latency, RTT, jitter, and packet loss helps network engineers evaluate how effectively a network supports its users and applications.

Network congestion and QoS further explain how traffic is managed when network resources become limited.

Mini-Lab-05 provided practical experience with connectivity testing and packet-level communication analysis. All four PCs successfully communicated within the same IPv4 subnet, and all 12 directional Ping tests completed with 0% packet loss.

Packet Tracer Simulation Mode provided additional insight into Ethernet frame forwarding and ICMP Echo Request and Echo Reply communication.

Together, theoretical study and practical verification establish a foundation for more advanced CCNA topics involving network monitoring, troubleshooting, and QoS configuration.

## 15. Project Files

The practical project and supporting evidence are available in the Mini-Lab-05 directory:

- `Mini-Lab-05/README.md` — Detailed practical documentation.
- `Mini-Lab-05/Mini-Lab-05.pkt` — Cisco Packet Tracer project.
- PNG screenshots — Configuration, connectivity tests, RTT results, frame forwarding, and ICMP analysis.

For the complete practical implementation, refer to:

[Mini-Lab-05 — Network Performance](Mini-Lab-05/README.md)
