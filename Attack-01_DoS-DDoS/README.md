# Attack 01: DoS and DDoS Traffic Analysis

## Project Overview

In this lab, I explored Denial of Service (DoS) and Distributed Denial of Service (DDoS) attacks from a SOC analyst's perspective.

I used Wireshark to capture and inspect network traffic, focusing on ICMP packets, TCP connections, SYN requests, endpoint information, and conversation statistics. I also studied how SYN flood activity can affect a server's availability.

## Lab Environment

| Component | Purpose |
|---|---|
| Windows | Main system and Wireshark |
| Kali Linux | Security testing environment |
| Ubuntu Linux | Splunk Enterprise |
| Wireshark | Network traffic analysis |
| Splunk | SIEM investigation |

## 1. Understanding DoS and DDoS

A Denial of Service attack attempts to make a service unavailable by overwhelming its resources.

- **DoS:** Traffic or requests originate from a single attacking source.
- **DDoS:** Traffic comes from multiple distributed sources targeting the same service.

Common targets include network bandwidth, connection tables, and application resources.

## 2. Wireshark Traffic Analysis

I used Wireshark to inspect network traffic and understand how normal communication appears at packet level.

The analysis included:

- Network interface selection
- ICMP ping traffic
- ICMP packet details
- TCP traffic
- TCP SYN and SYN/ACK packets
- TCP conversation statistics
- Endpoint information
- Packet and byte distribution

## 3. TCP SYN Flood Analysis

A TCP connection normally starts with a three-way handshake:

1. SYN
2. SYN/ACK
3. ACK

In a SYN flood, an attacker sends a large number of SYN requests, potentially leaving the server with many incomplete connections.

During analysis, I focused on SYN packet frequency, connection patterns, source and destination addresses, and the relationship between SYN requests and completed handshakes.

A single SYN packet is normal TCP behaviour. The overall traffic pattern and its frequency are important when investigating suspicious activity.

## 4. Indicators a SOC Analyst Should Investigate

- Sudden increase in incoming traffic
- Repeated SYN requests
- Many different source IPs targeting one service
- Large numbers of incomplete TCP handshakes
- Unusual packet frequency
- Service slowdowns or availability issues

## 5. Evidence and Wireshark Screenshots

The following screenshots were collected during the practical Wireshark analysis. They show the network interface, ICMP traffic, TCP packets, SYN requests, endpoint information, and TCP conversation statistics.

### E01 – Wireshark Interface
![Wireshark Interface](Evidence/E01_Wireshark_Interface.png)

### E02 – Normal Ping from CMD
![Normal Ping](Evidence/E02_Normal_Ping_CMD.png)

### E03 – ICMP Packets
![ICMP Packets](Evidence/E03_ICMP_Packets.png)

### E04 – ICMP Packet Details
![ICMP Packet Details](Evidence/E04_ICMP_Packet_Details.png)

### E05 – TCP Traffic
![TCP Traffic](Evidence/E05_TCP_Traffic.png)

### E06 – TCP SYN Packets
![TCP SYN Packets](Evidence/E06_TCP_SYN_Packets.png)

### E07 – TCP Conversations
![TCP Conversations](Evidence/E07_TCP_Conversations.png)

### E08 – IPv4 Endpoints
![IPv4 Endpoints](Evidence/E08_IPv4_Endpoints.png)

### E09 – TCP Conversations Analysis
![TCP Conversations Analysis](Evidence/E09_TCP_Conversations_Analysis.png)

### E10 – SYN Flood Traffic Comparison
![SYN Flood Traffic](Evidence/Wireshark%20Traffic.png)

## 6. SOC Investigation Approach

If a possible DoS or DDoS alert occurs, I would:

1. Identify the targeted destination IP and port.
2. Check the source IP addresses.
3. Examine packet frequency and traffic volume.
4. Inspect TCP flags and connection behaviour.
5. Compare the traffic with normal baseline activity.
6. Correlate network telemetry with firewall and server logs.
7. Escalate the incident according to the response procedure.

## 7. MITRE ATT&CK

- **T1498 – Network Denial of Service**
- **T1499 – Endpoint Denial of Service**
- **TA0040 – Impact**

## 8. Key Learnings

This lab helped me understand TCP communication at packet level and how Wireshark can be used to investigate suspicious network activity.

I learned that identifying a possible flood attack requires looking at the complete traffic pattern rather than relying on a single packet or source IP.

## 9. Conclusion

This project strengthened my understanding of DoS and DDoS attacks, TCP communication, Wireshark packet inspection, and the network indicators a SOC analyst should investigate.
