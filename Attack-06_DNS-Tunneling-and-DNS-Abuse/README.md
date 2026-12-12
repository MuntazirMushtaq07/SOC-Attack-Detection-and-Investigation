# Attack 06 – DNS Tunneling and DNS Abuse

## Overview

DNS (Domain Name System) is used to translate domain names into IP addresses.

DNS tunneling is a technique in which DNS queries and responses are abused to carry data or establish communication between a compromised system and an external server.

Attackers may use this technique for command-and-control communication or data exfiltration.

## Lab Objective

The objective of this exercise was to understand normal DNS traffic, generate controlled DNS queries with suspicious-looking patterns, and inspect the differences using Wireshark.

## Tools Used

- Wireshark
- Windows Command Prompt
- NSLookup

## Lab Activities

### 1. Normal DNS Traffic

I captured normal DNS traffic generated from my Windows computer using NSLookup.

Commands used:

```cmd
nslookup google.com
nslookup youtube.com
nslookup microsoft.com
```

I inspected the DNS queries and responses in Wireshark.

### 2. Simulated Suspicious-Looking DNS Queries

I generated repeated DNS lookups using random-looking subdomains under the reserved `example.com` domain.

Command used:

```cmd
for /L %i in (1,1,20) do nslookup %RANDOM%%RANDOM%.lab.example.com
```

This generated repeated DNS queries with random-looking subdomain labels.

### 3. Wireshark Investigation

I used the following display filters:

**All DNS traffic:**

```text
dns
```

**DNS queries only:**

```text
dns.flags.response == 0
```

**DNS responses only:**

```text
dns.flags.response == 1
```

I inspected:

- DNS query names
- Query types
- Destination DNS resolver
- Repeated query patterns
- DNS responses, including possible NXDOMAIN responses

## Evidence Collected

The Evidence folder contains screenshots of:

## Evidence and Wireshark Screenshots

## Evidence and Wireshark Screenshots

## Evidence and Wireshark Screenshots

### 1. Wireshark Interface
![Wireshark Interface](Evidence/E01_Wireshark_Interface.png.png)

### 2. Normal DNS Traffic
![Normal DNS Traffic](Evidence/E02_Normal_DNS_Traffic.png.png)

### 3. Normal DNS Packet Details
![Normal DNS Packet Details](Evidence/E03_Normal_DNS_Packet_Details.png.png)

### 4. Simulated Suspicious DNS Queries
![Simulated Suspicious DNS](Evidence/E04_Simulated_Suspicious_DNS.png.png)

### 5. Suspicious DNS Packet Details
![Suspicious DNS Packet Details](Evidence/E05_Suspicious_DNS_Packet_Details.png.png)

### 6. DNS Response Analysis
![DNS Response Analysis](Evidence/E07_DNS_Response_Analysis.png.png)
## Indicators Worth Investigating

During a real DNS tunneling investigation, a SOC analyst should look for:

- Unusually long or random-looking DNS query names
- Repeated queries to the same domain
- Unusual DNS query volume
- Unusual TXT or other DNS record queries
- Unexpected or unauthorized DNS destinations
- Suspicious processes generating DNS traffic
- Unusual DNS response patterns

These indicators are not proof of DNS tunneling by themselves. They need to be correlated with endpoint activity, network behaviour and other available evidence.

## SOC Investigation Approach

1. Identify the affected endpoint.
2. Review DNS query volume and frequency.
3. Inspect suspicious domain names and query types.
4. Identify the DNS resolver and destination domain.
5. Examine DNS responses and communication patterns.
6. Identify the process generating the DNS traffic.
7. Correlate the findings with endpoint and network logs.
8. Determine whether the activity is legitimate or potentially malicious.

## MITRE ATT&CK

- **T1071.004 – DNS:** Application Layer Protocol: DNS
- **T1048 – Exfiltration Over Alternative Protocol:** Relevant when data is transferred through an alternative protocol.

## Project Scope and Limitations

This exercise included capturing normal DNS traffic and generating controlled, random-looking DNS queries for comparison.

The generated queries were a suspicious-pattern simulation, not an actual DNS tunnel. No real data exfiltration or command-and-control communication was performed.

The purpose was to learn how to inspect DNS traffic in Wireshark and understand indicators that may help a SOC analyst investigate suspected DNS tunneling.

## Key Learning

I learned that unusual DNS query patterns can be useful investigation leads, but long queries, unfamiliar domains or frequent requests alone do not confirm DNS tunneling.

A proper investigation requires examining the query contents, destination, response patterns and the process responsible for generating the traffic.
