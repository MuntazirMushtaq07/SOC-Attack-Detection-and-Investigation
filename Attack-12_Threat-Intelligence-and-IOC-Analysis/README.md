# Attack 12 – Threat Intelligence and IOC Analysis

## Overview

In this project, I explored how SOC analysts use threat intelligence platforms to investigate Indicators of Compromise (IOCs).

I used VirusTotal, AbuseIPDB and URLhaus to understand how security analysts check the reputation of domains, IP addresses and URLs.

The goal was to understand IOC enrichment, interpret threat intelligence results and learn why reputation findings must be validated before declaring an incident.

## Objectives

- Understand threat intelligence and Indicators of Compromise (IOCs).
- Learn about IP addresses, domains, URLs and file hashes as IOCs.
- Explore VirusTotal, AbuseIPDB and URLhaus.
- Interpret detection results, reputation scores and report categories.
- Understand false positives and limitations of threat intelligence.
- Learn how to correlate external intelligence with internal security logs.

## Tools Used

| Tool | Purpose |
|---|---|
| VirusTotal | Check the reputation of IPs, domains, URLs and file hashes. |
| AbuseIPDB | Review IP reputation and abuse reports. |
| URLhaus | Search for URLs associated with malware distribution. |

## Practical Investigation

### 1. VirusTotal – Domain Lookup

![VirusTotal Domain Analysis](Evidence/E01_VirusTotal_Example-Domain-Analysis.png)
I searched for `example.com` on VirusTotal.

**Observed results:**
- Detection result: 0/92 in the displayed analysis.
- No malicious detections were reported in that result.
- The domain was identified as a reserved domain.
- The report showed a recent analysis date.

**Learning:** VirusTotal helps analysts review reputation information from multiple security vendors. A clean result does not guarantee that every domain or file is safe.

### 2. AbuseIPDB – IP Lookup

![AbuseIPDB IP Lookup](Evidence/E02_AbuseIPDB_Reserved-IP-Lookup.png)
I searched for `192.0.2.1` on AbuseIPDB.

This IP belongs to a reserved documentation range.

**Observed results:**
- The website identified the address as reserved.
- A warning about its reserved/non-public nature was displayed.
- Abuse reports and categories were also displayed.

**Learning:** Analysts must validate an IP address before interpreting its reputation. Reports associated with a reserved test IP must not be treated as proof of a real-world malicious IP.

### 3. URLhaus – URL Search

![URLhaus Search Results](Evidence/E03_URLhaus_Search-Results.png)
I searched for `example.com` on URLhaus.

The search displayed matching URL records with different statuses and tags.

**Observed information included:**
- URL records and associated dates.
- Online and offline statuses.
- Malware-related tags and categories.

**Important limitation:** These were search results containing the search term. They do not establish that `example.com` itself is a malicious URL. I did not visit or execute any listed malware URLs.

## Understanding IOC Types

| IOC Type | Example | Purpose |
|---|---|---|
| IP Address | `185.220.101.5` | Identifies a network address |
| Domain | `suspicious-domain.example` | Identifies a domain |
| URL | A suspicious web address | Identifies a specific web resource |
| File Hash | SHA-256 hash | Identifies a file |

## SOC Investigation Workflow

A SOC analyst can follow these steps when investigating an IOC:

1. Collect the IOC from an alert, endpoint or network log.
2. Identify its type: IP, domain, URL or file hash.
3. Enrich the IOC using relevant threat intelligence platforms.
4. Review reputation, detection results, reports and context.
5. Check internal DNS, firewall, proxy and endpoint logs.
6. Identify the affected device, user, process and connection time.
7. Correlate available evidence before deciding whether to escalate.
8. Document findings and follow organizational procedures.

## Important Investigation Lessons

- A threat intelligence detection does not automatically prove compromise.
- A clean reputation result does not guarantee safety.
- A reputation score should be interpreted in context.
- False positives and outdated intelligence are possible.
- External IOC information should be correlated with internal logs.
- Analysts should document evidence and avoid making conclusions based on a single indicator.

## Project Scope and Limitations

This was a threat intelligence learning and practical lookup exercise.

I performed public IOC lookups using test/search examples on VirusTotal, AbuseIPDB and URLhaus.

This project did not involve:
- A confirmed malware infection.
- A real organizational security incident.
- A live malware execution or analysis.
- A confirmed data breach or compromise.
- A validated Splunk detection.

The screenshots document the lookup results observed during the exercise.

## Key Takeaway

This exercise helped me understand that threat intelligence is not just about checking whether an IP, domain or file is malicious.

A SOC analyst must validate the indicator, understand the context and correlate external intelligence with internal security telemetry before making an investigation decision.

**Project focus:** Threat Intelligence, IOC Enrichment and SOC Investigation.
