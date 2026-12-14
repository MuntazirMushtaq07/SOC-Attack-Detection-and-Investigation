# Attack 13 – Threat Hunting

## Overview

Threat hunting is the proactive process of searching for suspicious activity across systems and networks before security alerts identify it.

Unlike traditional alert-based monitoring, threat hunting starts with a hypothesis and uses available security data to investigate whether suspicious activity is present.

## Objectives

- Understand proactive threat hunting.
- Learn how to create a threat hypothesis.
- Identify useful Windows security logs.
- Investigate suspicious authentication activity.
- Understand how to correlate events and identify possible threats.

## What Is Threat Hunting?

Traditional SOC monitoring usually begins when a security alert is generated.

Threat hunting is different. An analyst actively searches for suspicious activity, even when no alert has been generated.

A threat hunter uses available logs, endpoint telemetry and network data to test a hypothesis.

## Key Threat Hunting Terms

| Term | Meaning |
|---|---|
| Threat hypothesis | An idea about suspicious activity that needs investigation |
| Data source | Logs or telemetry used during the investigation |
| Finding | Information discovered during the investigation |

A hypothesis is not proof. Findings must be supported by evidence.

## Threat Hunting Example

**Hypothesis:** An attacker may be using a compromised account to access multiple Windows computers.

The analyst can investigate:

- Successful and failed authentication attempts.
- Account names and source IP addresses.
- Destination computers.
- Login times and logon types.
- Activity following successful authentication.

## Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Logon using explicit credentials |
| 4688 | Process creation |
| 4672 | Special privileges assigned to a new logon |

These events provide investigation leads. No single event automatically confirms an attack.

## Scenario-Based Investigation

The following is an illustrative scenario:

| Event ID | Account | Source IP | Result |
|---|---|---|---|
| 4625 | john | 192.168.1.20 | Failed |
| 4625 | john | 192.168.1.20 | Failed |
| 4624 | john | 192.168.1.20 | Successful |
| 4624 | john | 192.168.1.20 | Successful on another computer |

### Investigation approach

1. Review the authentication timeline.
2. Identify the source and destination computers.
3. Check the logon types.
4. Determine whether the account normally accesses those systems.
5. Review activity after successful authentication.
6. Correlate other events before deciding whether the activity is malicious.

The scenario demonstrates investigation reasoning; it is not evidence of a confirmed compromise.

## Threat Hunting Workflow

1. Develop a hypothesis.
2. Identify relevant data sources.
3. Search for suspicious activity.
4. Correlate related events.
5. Validate findings.
6. Document and escalate confirmed concerns according to organizational procedures.

## Tools and Data Sources

- Windows Event Viewer
- Windows Security logs
- Sysmon
- SIEM platforms such as Splunk
- Endpoint Detection and Response (EDR)
- Network traffic analysis tools such as Wireshark

## MITRE ATT&CK References

- T1078 – Valid Accounts
- T1110 – Brute Force
- T1021 – Remote Services

These techniques can help guide threat-hunting hypotheses.

## Project Scope and Limitations

This project documents threat-hunting concepts and a scenario-based authentication investigation.

It does not claim a live threat-hunting operation, confirmed attacker activity, or validated Splunk searches.

The focus is on understanding how SOC analysts proactively investigate suspicious activity using security logs and evidence correlation.

## Key Learning

Threat hunting is not about randomly searching logs or assuming every unusual event is malicious.

It is about developing a hypothesis, investigating relevant evidence, correlating activity and making evidence-based decisions.
