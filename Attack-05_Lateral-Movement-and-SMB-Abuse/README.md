# Attack 05 – Lateral Movement and SMB Abuse

## Overview

Lateral movement is a technique attackers use to move from one compromised computer to another within an organization's network.

After gaining access to an initial system, an attacker may use stolen credentials or valid accounts to access other computers. The goal may be to reach important systems, access sensitive information, or expand control across the network.

## How Lateral Movement Happens

A typical attack scenario:

1. An attacker compromises an employee's computer.
2. The attacker obtains or abuses account credentials.
3. The compromised system starts communicating with other computers on the internal network.
4. The attacker attempts to authenticate to other systems.
5. If access succeeds, the attacker may access shared folders, execute remote processes, or target more valuable systems.

## Understanding SMB

SMB (Server Message Block) is a network protocol commonly used by Windows systems for file and printer sharing.

- Protocol: SMB
- Default port: TCP 445
- Common use: Accessing shared folders and network resources.

Attackers may abuse SMB and Windows administrative shares to access other systems.

**Important:** SMB traffic on port 445 is common in Windows networks. A connection to this port alone does not prove malicious activity.

## Common Lateral Movement Methods

- **SMB and Windows Admin Shares:** Using network shares to access remote systems.
- **Valid Accounts:** Using stolen or compromised credentials.
- **Remote Services:** Abusing services to perform actions on another computer.
- **Remote Process Execution:** Running processes on remote systems.

## Windows Event IDs to Monitor

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credentials used |
| 5140 | Network share accessed |
| 5145 | Detailed share access check |
| 4688 | Process creation |
| 4697 | Service installed |
| 7045 | New service installed |

### Important Logon Type

**Logon Type 3 – Network Logon**

This indicates that an account logged on to a computer over the network. It can be relevant during lateral movement investigations, but it does not automatically indicate an attack.

## SOC Investigation Approach

When investigating suspected lateral movement:

1. Identify the initially compromised computer.
2. Identify the account involved and its source IP address.
3. Review connections to other internal systems, especially TCP port 445.
4. Examine successful and failed authentication events.
5. Investigate SMB share access and the resources accessed.
6. Look for suspicious process creation or remote service installation.
7. Build a timeline and identify whether additional systems may be compromised.

The aim is to determine whether activity moved from one computer to another and whether that activity was authorized.

## Example Splunk Detection Queries

The following searches are example detection logic. They have not been validated in a running Splunk environment.

### 1. Find successful network logons

```spl
index=windows EventCode=4624 Logon_Type=3
| stats count by Account_Name, Workstation_Name, Source_Network_Address
| sort - count
```

### 2. Find network share access

```spl
index=windows EventCode=5140
| stats count by SubjectUserName, ShareName, IpAddress
| sort - count
```

### 3. Find failed logons

```spl
index=windows EventCode=4625
| stats count by TargetUserName, IpAddress
| sort - count
```

These searches are starting points. Field names may need adjustment depending on the Windows event data and Splunk configuration.

## MITRE ATT&CK Mapping

- **T1021.002** – SMB/Windows Admin Shares
- **T1078** – Valid Accounts
- **T1570** – Lateral Tool Transfer

## Key Investigation Lessons

- SMB traffic is not automatically malicious.
- A successful network logon does not prove lateral movement.
- Password spraying may be associated with an attack, but it is not required for lateral movement.
- Attackers can use stolen or valid credentials to access other systems without guessing passwords.
- Correlating authentication, network, share access and process activity gives a stronger investigation.

## Project Scope and Limitations

This project documents my study of lateral movement, SMB abuse, Windows security events, SOC investigation methods and example Splunk detection logic.

The Splunk searches are illustrative and have not been validated in a running environment. No live lateral movement simulation or confirmed detection is claimed.

The focus is on understanding how a SOC analyst can identify and investigate suspicious movement between Windows systems.
